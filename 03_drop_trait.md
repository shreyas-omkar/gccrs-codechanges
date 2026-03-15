# Code Change: Drop Trait Detection and Drop Elaboration Pass
**Files:**
- `gcc/rust/typecheck/rust-tyty.h` — add `drop_fn_id` to ADTType
- `gcc/rust/typecheck/rust-hir-type-check-item.cc` — detect `impl Drop`
- `gcc/rust/backend/rust-compile-context.h/.cc` — `lookup_drop_fn` map
- `gcc/rust/checks/errors/rust-drop-check.cc` — NEW FILE (drop elaboration pass)
- `gcc/rust/checks/errors/rust-drop-check.h` — NEW FILE (header)
- `gcc/rust/Make-lang.in` — add new files to build

**Phase:** Drop trait project (also required by Phase 3 drop_in_place)

---

## Step 1: TyTy::ADTType — add drop_fn_id field

```cpp
// In: gcc/rust/typecheck/rust-tyty.h
// Find class ADTType and add:

class ADTType : public SubstitutionRef, public BaseType
{
public:
  // ... existing code ...

  // [NEW] If this type has an impl Drop, stores the NodeId of the drop fn
  tl::optional<HirId> drop_fn_hir_id;

  bool has_drop () const { return drop_fn_hir_id.has_value (); }
  HirId get_drop_fn_id () const { return drop_fn_hir_id.value (); }
  void set_drop_fn (HirId id) { drop_fn_hir_id = id; }
};
```

---

## Step 2: TypeCheckItem — detect impl Drop

```cpp
// In: gcc/rust/typecheck/rust-hir-type-check-item.cc
// Modify TypeCheckItem::visit(HIR::ImplBlock &impl)
// The existing method handles impl blocks. Add a check after the trait
// is resolved:

void
TypeCheckItem::visit (HIR::ImplBlock &impl)
{
  // ... existing trait resolution code ...

  // [NEW] Check if this impl is for the Drop trait
  if (impl.has_trait_ref ())
    {
      TraitReference *trait_ref = resolve_trait_path (impl.get_trait_ref ());
      if (trait_ref != nullptr)
        {
          auto drop_item = mappings.lookup_lang_item (LangItem::Kind::DROP);
          if (drop_item.has_value ()
              && trait_ref->get_mappings ().get_defid ()
                     == drop_item.value ())
            {
              // This is impl Drop for SelfType
              // Find the fn drop(&mut self) method
              for (auto &impl_item : impl.get_impl_items ())
                {
                  if (impl_item->get_impl_item_type ()
                      == HIR::ImplItem::FUNCTION)
                    {
                      auto *fn
                        = static_cast<HIR::Function *> (impl_item.get ());
                      if (fn->get_function_name ().as_string () == "drop")
                        {
                          // Register: self_type → drop fn
                          auto self_type = impl.get_self_type_mappings ();
                          TyTy::BaseType *self_tyty = nullptr;
                          if (context->lookup_type (self_type.get_hirid (),
                                                    &self_tyty))
                            {
                              if (self_tyty->get_kind ()
                                  == TyTy::TypeKind::ADT)
                                {
                                  auto *adt
                                    = static_cast<TyTy::ADTType *> (
                                        self_tyty);
                                  adt->set_drop_fn (
                                      fn->get_mappings ().get_hirid ());
                                }
                            }
                        }
                    }
                }
            }
        }
    }

  // ... rest of existing impl block handling ...
}
```

---

## Step 3: Drop Elaboration Pass — new file rust-drop-check.h

```cpp
// NEW FILE: gcc/rust/checks/errors/rust-drop-check.h

#ifndef RUST_DROP_CHECK_H
#define RUST_DROP_CHECK_H

#include "rust-hir-visitor.h"
#include "rust-hir-map.h"
#include "rust-compile-context.h"

namespace Rust {
namespace Checks {

// DropElaborationPass: visits every Block in the HIR and inserts
// drop_in_place calls at scope exit for variables whose types have a Drop impl.
// Runs after type-checking, before backend codegen.
//
// This implements the Rust drop order rule:
//   "Local variables are dropped in reverse order of declaration."
//   (Rust Reference §10.9 Destructors)
class DropElaborationPass : public HIR::HIRVisitor
{
public:
  static void run (HIR::Crate &crate, Compile::Context *ctx);

  void visit (HIR::BlockExpr &block) override;
  void visit (HIR::LetStmt   &stmt)  override;
  // ... other visitors ...

private:
  DropElaborationPass (Compile::Context *ctx) : ctx (ctx) {}

  // Insert a drop_in_place call for `var` at `locus`
  void emit_drop (HirId var_id, location_t locus);

  // Stack of in-scope variables per block (HirIds)
  // Innermost block is back of the vector
  std::vector<std::vector<HirId>> scope_stack;

  Compile::Context *ctx;
};

} // namespace Checks
} // namespace Rust

#endif // RUST_DROP_CHECK_H
```

---

## Step 4: Drop Elaboration Pass — rust-drop-check.cc

```cpp
// NEW FILE: gcc/rust/checks/errors/rust-drop-check.cc

#include "rust-drop-check.h"
#include "rust-hir-full.h"
#include "rust-compile-intrinsic.h"
#include "rust-intrinsic-values.h"

namespace Rust {
namespace Checks {

void
DropElaborationPass::run (HIR::Crate &crate, Compile::Context *ctx)
{
  DropElaborationPass pass (ctx);
  pass.visit (crate);
}

void
DropElaborationPass::visit (HIR::BlockExpr &block)
{
  // Enter a new scope
  scope_stack.push_back ({});

  // Visit all statements — this will call visit(LetStmt) for each binding
  for (auto &stmt : block.get_statements ())
    stmt->accept_vis (*this);

  // At scope exit: drop in REVERSE order of declaration
  auto &current_scope = scope_stack.back ();
  for (auto it = current_scope.rbegin (); it != current_scope.rend (); ++it)
    {
      HirId var_id = *it;
      emit_drop (var_id, block.get_locus ());
    }

  scope_stack.pop_back ();
}

void
DropElaborationPass::visit (HIR::LetStmt &stmt)
{
  if (stmt.has_init_expr ())
    {
      // Record this variable in current scope if its type needs drop
      HirId var_id = stmt.get_mappings ().get_hirid ();
      TyTy::BaseType *var_type = nullptr;
      if (ctx->get_typecheck_context ()->lookup_type (var_id, &var_type))
        {
          // Check if the type has a drop impl
          bool type_needs_drop = false;
          if (var_type->get_kind () == TyTy::TypeKind::ADT)
            {
              auto *adt = static_cast<TyTy::ADTType *> (var_type);
              type_needs_drop = adt->has_drop ();
            }

          if (type_needs_drop && !scope_stack.empty ())
            scope_stack.back ().push_back (var_id);
        }
    }
}

void
DropElaborationPass::emit_drop (HirId var_id, location_t locus)
{
  // Look up the variable's address and type
  TyTy::BaseType *var_type = nullptr;
  if (!ctx->get_typecheck_context ()->lookup_type (var_id, &var_type))
    return;

  // Only drop ADTs that have a registered drop fn
  if (var_type->get_kind () != TyTy::TypeKind::ADT)
    return;
  auto *adt = static_cast<TyTy::ADTType *> (var_type);
  if (!adt->has_drop ())
    return;

  // Find the compiled variable tree
  tree var_tree = NULL_TREE;
  Bvariable *bvar = nullptr;
  if (!ctx->lookup_var_decl (var_id, &bvar))
    return;
  var_tree = bvar->get_tree (locus);

  // Get the drop function for this type
  tree drop_fn = NULL_TREE;
  if (!ctx->lookup_drop_fn (adt->get_drop_fn_id (), &drop_fn))
    return;

  // Emit: T::drop(&mut var)
  tree addr_of_var = build1 (ADDR_EXPR,
                              build_pointer_type (TREE_TYPE (var_tree)),
                              var_tree);
  tree drop_call   = build_call_expr (drop_fn, 1, addr_of_var);
  ctx->add_statement (drop_call);
}

} // namespace Checks
} // namespace Rust
```

---

## Step 5: Register in Make-lang.in

```makefile
# In: gcc/rust/Make-lang.in
# Add to the RUST_OBJS list (the checks/errors section):

GCC_RUST_CHECKS_OBJS = \
  rust/checks/errors/rust-ast-validation.o \
  rust/checks/errors/rust-const-checker.o \
  rust/checks/errors/rust-drop-check.o \     # <-- ADD THIS
  rust/checks/errors/rust-hir-pattern-analysis.o \
  ...

# And add to the cross-folder includes section:
rust/checks/errors/rust-drop-check.o: \
  rust/checks/errors/rust-drop-check.cc \
  rust/checks/errors/rust-drop-check.h \
  rust/typecheck/rust-tyty.h \
  rust/backend/rust-compile-context.h
```

---

## Test file for Drop

```rust
// gcc/testsuite/rust/execute/drop_basic.rs
// { dg-do run }
#![feature(no_core, lang_items)]
#![no_core]

#[lang = "sized"] pub trait Sized {}

// A global counter to verify drop was called
static mut DROP_COUNT: i32 = 0;

extern "C" { fn printf(fmt: *const i8, ...) -> i32; }

struct MyResource {
    value: i32,
}

impl Drop for MyResource {
    fn drop(&mut self) {
        unsafe { DROP_COUNT += 1; }
    }
}

fn use_resource() {
    let r = MyResource { value: 42 };
    // r should be dropped here when this function returns
}

fn main() -> i32 {
    use_resource();
    // DROP_COUNT should be 1 now
    unsafe { DROP_COUNT - 1 }  // 0 = success
}
```

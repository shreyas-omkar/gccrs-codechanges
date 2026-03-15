# Code Change: New Intrinsic Handlers
**Files:** 
- `gcc/rust/backend/rust-intrinsic-handlers.cc` (add ~150 lines)
- `gcc/rust/util/rust-intrinsic-values.h` (add 5 string constants)
- `gcc/rust/backend/rust-compile-intrinsic.cc` (add 5 map entries)

**Phase:** 3

---

## Step 1: Add string constants to rust-intrinsic-values.h

```cpp
// In: gcc/rust/util/rust-intrinsic-values.h
// Add to the Values::Intrinsics struct (alongside existing constants):

  static constexpr auto &PTR_OFFSET_FROM          = "ptr_offset_from";
  static constexpr auto &PTR_OFFSET_FROM_UNSIGNED  = "ptr_offset_from_unsigned";
  static constexpr auto &VOLATILE_LOAD             = "volatile_load";
  static constexpr auto &VOLATILE_STORE            = "volatile_store";
  static constexpr auto &DROP_IN_PLACE             = "drop_in_place";
  // NEEDS_DROP already has 1 hit — confirm and ensure it's wired
  static constexpr auto &NEEDS_DROP                = "needs_drop";
```

---

## Step 2: Register in the dispatch map — rust-compile-intrinsic.cc

```cpp
// In: gcc/rust/backend/rust-compile-intrinsic.cc
// Add to the static generic_intrinsics map initializer (lines 32-68):

     {IValue::PTR_OFFSET_FROM,         handlers::ptr_offset_from (false)},
     {IValue::PTR_OFFSET_FROM_UNSIGNED, handlers::ptr_offset_from (true)},
     {IValue::VOLATILE_LOAD,            handlers::volatile_load},
     {IValue::VOLATILE_STORE,           handlers::volatile_store},
     {IValue::DROP_IN_PLACE,            handlers::drop_in_place},
     {IValue::NEEDS_DROP,               handlers::needs_drop},
```

---

## Step 3: Handler declarations — rust-intrinsic-handlers.h

```cpp
// In: gcc/rust/backend/rust-intrinsic-handlers.h
// Add to the handlers namespace:

HandlerBuilder ptr_offset_from (bool is_unsigned);
tree volatile_load  (Context *ctx, TyTy::FnType *fntype);
tree volatile_store (Context *ctx, TyTy::FnType *fntype);
tree drop_in_place  (Context *ctx, TyTy::FnType *fntype);
tree needs_drop     (Context *ctx, TyTy::FnType *fntype);
```

---

## Step 4: Handler implementations — rust-intrinsic-handlers.cc

```cpp
// ─────────────────────────────────────────────────────────────────────────
// ptr_offset_from<T>(ptr: *const T, base: *const T) -> isize
// ptr_offset_from_unsigned<T>(ptr: *const T, base: *const T) -> usize
//
// Algorithm:
//   (ptr as isize - base as isize) / sizeof::<T>()
//
// GCC tree pattern: EXACT_DIV_EXPR of POINTER_DIFF_EXPR
// ─────────────────────────────────────────────────────────────────────────
HandlerBuilder
handlers::ptr_offset_from (bool is_unsigned)
{
  return [is_unsigned] (Context *ctx, TyTy::FnType *fntype) -> tree {
    tree fndecl = compile_intrinsic_function (ctx, fntype);
    if (check_for_cached_intrinsic (ctx, fntype, &fndecl))
      return fndecl;

    enter_intrinsic_block (ctx, fndecl);

    // Fetch the two pointer parameters
    // ptr_offset_from<T>(ptr: *const T, base: *const T)
    rust_assert (fntype->get_params ().size () == 2);
    auto &ptr_param  = fntype->get_params ()[0];
    auto &base_param = fntype->get_params ()[1];

    // Get the element type T from *const T
    auto *ptr_tyty = ptr_param.get_type ();
    rust_assert (ptr_tyty->get_kind () == TyTy::TypeKind::POINTER);
    auto *elem_tyty
      = static_cast<TyTy::PointerType *> (ptr_tyty)->get_base ();
    tree elem_type = TyTyResolveCompile::compile (ctx, elem_tyty);

    // Compile parameters as tree variables
    std::vector<Bvariable *> params;
    std::vector<tree> param_types_v;
    compile_fn_params (ctx, fntype, fndecl, &params, &param_types_v);

    tree ptr_tree  = params[0]->get_tree (UNKNOWN_LOCATION);
    tree base_tree = params[1]->get_tree (UNKNOWN_LOCATION);

    // Compute byte difference: ptr - base (as ptrdiff_t)
    tree result_type = is_unsigned ? size_type_node : ptrdiff_type_node;
    tree byte_diff
      = fold_build2 (POINTER_DIFF_EXPR, ptrdiff_type_node,
                     ptr_tree, base_tree);

    // Divide by element size: diff / sizeof::<T>()
    tree elem_size = TYPE_SIZE_UNIT (elem_type);
    tree elem_diff = fold_build2 (EXACT_DIV_EXPR, ptrdiff_type_node,
                                  byte_diff,
                                  fold_convert (ptrdiff_type_node,
                                                elem_size));

    tree result = fold_convert (result_type, elem_diff);

    finalize_intrinsic_block (ctx, fndecl, result);
    return fndecl;
  };
}

// ─────────────────────────────────────────────────────────────────────────
// volatile_load<T>(src: *const T) -> T
//
// GCC pattern: INDIRECT_REF with TREE_THIS_VOLATILE = 1
// ─────────────────────────────────────────────────────────────────────────
tree
handlers::volatile_load (Context *ctx, TyTy::FnType *fntype)
{
  tree fndecl = compile_intrinsic_function (ctx, fntype);
  if (check_for_cached_intrinsic (ctx, fntype, &fndecl))
    return fndecl;

  enter_intrinsic_block (ctx, fndecl);

  // Get element type T from *const T
  auto *ptr_tyty
    = static_cast<TyTy::PointerType *> (fntype->get_params ()[0].get_type ());
  tree elem_type = TyTyResolveCompile::compile (ctx, ptr_tyty->get_base ());

  std::vector<Bvariable *> params;
  compile_fn_params (ctx, fntype, fndecl, &params);
  tree src_ptr = params[0]->get_tree (UNKNOWN_LOCATION);

  // Build: *src  (INDIRECT_REF)
  tree deref = build1 (INDIRECT_REF, elem_type, src_ptr);
  // Mark as volatile — forces actual memory read, no hoisting
  TREE_THIS_VOLATILE (deref) = 1;
  TREE_SIDE_EFFECTS (deref)  = 1;

  finalize_intrinsic_block (ctx, fndecl, deref);
  return fndecl;
}

// ─────────────────────────────────────────────────────────────────────────
// volatile_store<T>(dst: *mut T, val: T)
//
// GCC pattern: MODIFY_EXPR with volatile INDIRECT_REF on lhs
// ─────────────────────────────────────────────────────────────────────────
tree
handlers::volatile_store (Context *ctx, TyTy::FnType *fntype)
{
  tree fndecl = compile_intrinsic_function (ctx, fntype);
  if (check_for_cached_intrinsic (ctx, fntype, &fndecl))
    return fndecl;

  enter_intrinsic_block (ctx, fndecl);

  auto *ptr_tyty
    = static_cast<TyTy::PointerType *> (fntype->get_params ()[0].get_type ());
  tree elem_type = TyTyResolveCompile::compile (ctx, ptr_tyty->get_base ());

  std::vector<Bvariable *> params;
  compile_fn_params (ctx, fntype, fndecl, &params);
  tree dst_ptr = params[0]->get_tree (UNKNOWN_LOCATION);
  tree val     = params[1]->get_tree (UNKNOWN_LOCATION);

  // *dst = val (volatile)
  tree lhs = build1 (INDIRECT_REF, elem_type, dst_ptr);
  TREE_THIS_VOLATILE (lhs) = 1;
  TREE_SIDE_EFFECTS (lhs)  = 1;

  tree store = build2 (MODIFY_EXPR, elem_type, lhs, val);
  TREE_SIDE_EFFECTS (store) = 1;

  finalize_intrinsic_block (ctx, fndecl, store);
  return fndecl;
}

// ─────────────────────────────────────────────────────────────────────────
// needs_drop<T>() -> bool
//
// Returns true iff type T requires drop glue.
// Conservative Phase 3 implementation: true unless T is Copy.
// Refined in Phase 4 when Drop trait is implemented.
// ─────────────────────────────────────────────────────────────────────────
tree
handlers::needs_drop (Context *ctx, TyTy::FnType *fntype)
{
  tree fndecl = compile_intrinsic_function (ctx, fntype);
  if (check_for_cached_intrinsic (ctx, fntype, &fndecl))
    return fndecl;

  enter_intrinsic_block (ctx, fndecl);

  // Extract T from the generic parameter
  rust_assert (fntype->get_num_substitutions () == 1);
  auto &subst = fntype->get_substs ()[0];
  TyTy::BaseType *t_tyty
    = subst.get_param_ty ()->resolve ();

  // Conservative: if T is Copy, it doesn't need drop
  bool has_copy_bound = ctx->get_typecheck_context ()
                            ->type_implements_trait (
                                t_tyty,
                                LangItem::Kind::COPY);

  // TODO Phase 4: also check if T has an impl Drop block registered
  bool result = !has_copy_bound;

  finalize_intrinsic_block (ctx, fndecl,
                             build_int_cst (boolean_type_node,
                                            result ? 1 : 0));
  return fndecl;
}

// ─────────────────────────────────────────────────────────────────────────
// drop_in_place<T>(ptr: *mut T)
//
// Phase 3 implementation: dispatch to T::drop() if impl Drop exists,
// no-op otherwise.
// Phase 4 will add: recursive field drops in reverse order.
// ─────────────────────────────────────────────────────────────────────────
tree
handlers::drop_in_place (Context *ctx, TyTy::FnType *fntype)
{
  tree fndecl = compile_intrinsic_function (ctx, fntype);
  if (check_for_cached_intrinsic (ctx, fntype, &fndecl))
    return fndecl;

  enter_intrinsic_block (ctx, fndecl);

  // Extract T
  auto *ptr_tyty
    = static_cast<TyTy::PointerType *> (fntype->get_params ()[0].get_type ());
  TyTy::BaseType *t_tyty = ptr_tyty->get_base ();

  std::vector<Bvariable *> params;
  compile_fn_params (ctx, fntype, fndecl, &params);
  tree ptr_val = params[0]->get_tree (UNKNOWN_LOCATION);

  tree result = void_node;  // default: no-op

  // Look up if T has a Drop impl registered in the context
  // (populated by TypeCheckItem in Phase 4)
  tree drop_fn = NULL_TREE;
  if (ctx->lookup_drop_fn (t_tyty->get_ref (), &drop_fn))
    {
      // Call T::drop(&mut *ptr)
      tree deref_ptr = build1 (INDIRECT_REF,
                                TyTyResolveCompile::compile (ctx, t_tyty),
                                ptr_val);
      tree addr_of   = build1 (ADDR_EXPR,
                                build_pointer_type (TREE_TYPE (deref_ptr)),
                                deref_ptr);
      result = build_call_expr (drop_fn, 1, addr_of);
    }

  finalize_intrinsic_block (ctx, fndecl, result);
  return fndecl;
}
```

---

## Test files to add

```rust
// gcc/testsuite/rust/execute/intrinsic_ptr_offset_from.rs
// { dg-do run }
#![feature(no_core, lang_items)]
#![no_core]

#[lang = "sized"] pub trait Sized {}
#[lang = "copy"]  pub trait Copy {}
impl Copy for i32 {}
impl Copy for usize {}

mod core { pub mod intrinsics {
    extern "rust-intrinsic" {
        pub fn ptr_offset_from<T>(ptr: *const T, base: *const T) -> isize;
    }
}}

fn main() -> i32 {
    let arr: [i32; 5] = [10, 20, 30, 40, 50];
    let p0: *const i32 = &arr[0];
    let p3: *const i32 = &arr[3];
    let diff: isize = unsafe { core::intrinsics::ptr_offset_from(p3, p0) };
    (diff - 3) as i32  // 0 = success
}
```

```rust
// gcc/testsuite/rust/execute/intrinsic_volatile.rs
// { dg-do run }
// Tests volatile_load and volatile_store
#![feature(no_core, lang_items)]
#![no_core]
// ... (similar minimal setup) ...
// volatile_store writes, volatile_load reads — verify same value
```

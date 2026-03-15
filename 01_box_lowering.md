# Code Change: BoxExpr Backend Lowering
**File:** `gcc/rust/backend/rust-compile-expr.cc`  
**Phase:** 1  
**Lines to modify:** After the existing `visit(HIR::RangeExpr)` handler (~line 2760)  
**Nature:** Pure addition (~65 lines)

---

## Context: Where This Goes

`rust-compile-expr.cc` is a 2761-line visitor class `CompileExpr` that handles
every expression type in the HIR. Every method has the same shape:
`void CompileExpr::visit(HIR::SomeExpr &expr)` and sets `this->translated`
to the resulting `tree`.

`BoxExpr` is already in the HIR (lowered from AST at
`hir/rust-ast-lower-expr.cc:193`) but the backend visitor has no handler
for it — it will fall through to the default `rust_unreachable()`.

---

## Step 1: Add to rust-compile-expr.h

```cpp
// In: gcc/rust/backend/rust-compile-expr.h
// Add to the visitor override list (alphabetical order near other expr visitors):

void visit (HIR::BoxExpr &expr) override;
```

---

## Step 2: Add to rust-compile-compile-context.h — cache allocator decls

```cpp
// In: gcc/rust/backend/rust-compile-context.h
// Add to the private section of class Context:

  tree rust_alloc_fn;    // cached decl for __rust_alloc
  tree rust_dealloc_fn;  // cached decl for __rust_dealloc
```

---

## Step 3: Add to rust-compile-context.cc — build allocator extern decls

```cpp
// In: gcc/rust/backend/rust-compile-context.cc
// New helper method — add after Context::Context() constructor

tree
Context::get_rust_alloc_fn ()
{
  if (rust_alloc_fn != NULL_TREE)
    return rust_alloc_fn;

  // fn __rust_alloc(size: usize, align: usize) -> *mut u8
  tree param_types = build_function_type_list (
      ptr_type_node,      /* return type: *mut u8 */
      size_type_node,     /* arg 0: size: usize   */
      size_type_node,     /* arg 1: align: usize  */
      NULL_TREE);

  rust_alloc_fn
    = build_decl (UNKNOWN_LOCATION, FUNCTION_DECL,
                  get_identifier ("__rust_alloc"), param_types);
  DECL_EXTERNAL (rust_alloc_fn)  = 1;
  TREE_PUBLIC (rust_alloc_fn)    = 1;
  TREE_NOTHROW (rust_alloc_fn)   = 1;
  DECL_ARTIFICIAL (rust_alloc_fn) = 1;
  return rust_alloc_fn;
}

tree
Context::get_rust_dealloc_fn ()
{
  if (rust_dealloc_fn != NULL_TREE)
    return rust_dealloc_fn;

  // fn __rust_dealloc(ptr: *mut u8, size: usize, align: usize)
  tree param_types = build_function_type_list (
      void_type_node,     /* return type: () */
      ptr_type_node,      /* arg 0: ptr: *mut u8  */
      size_type_node,     /* arg 1: size: usize   */
      size_type_node,     /* arg 2: align: usize  */
      NULL_TREE);

  rust_dealloc_fn
    = build_decl (UNKNOWN_LOCATION, FUNCTION_DECL,
                  get_identifier ("__rust_dealloc"), param_types);
  DECL_EXTERNAL (rust_dealloc_fn)   = 1;
  TREE_PUBLIC (rust_dealloc_fn)     = 1;
  TREE_NOTHROW (rust_dealloc_fn)    = 1;
  DECL_ARTIFICIAL (rust_dealloc_fn) = 1;
  return rust_dealloc_fn;
}
```

---

## Step 4: The BoxExpr visitor — rust-compile-expr.cc

```cpp
// In: gcc/rust/backend/rust-compile-expr.cc
// New method — add at the end of the file or near other special expr handlers

void
CompileExpr::visit (HIR::BoxExpr &expr)
{
  // Box::new(inner_expr) desugars to:
  //   1. alloc = __rust_alloc(sizeof<T>, alignof<T>)
  //   2. typed_ptr = (T*) alloc
  //   3. *typed_ptr = inner_expr
  //   4. Box<T> = typed_ptr   (Box is repr(transparent) over *mut T)

  location_t locus = expr.get_locus ();

  // --- 1. Compile inner expression to get its type ---
  auto inner_tyty = ctx->get_typecheck_context ()
                       ->lookup_type (expr.get_inner_expr ().get_mappings ()
                                         .get_hirid ());
  tree inner_type = TyTyResolveCompile::compile (ctx, inner_tyty);

  // --- 2. Compute size and alignment of T ---
  tree size_of_t  = TYPE_SIZE_UNIT (inner_type);          // in bytes
  tree align_of_t = build_int_cst (size_type_node,
                                   TYPE_ALIGN_UNIT (inner_type));

  // --- 3. Call __rust_alloc(size, align) → *mut u8 ---
  tree alloc_fn  = ctx->get_rust_alloc_fn ();
  tree raw_alloc = build_call_expr (alloc_fn, 2, size_of_t, align_of_t);

  // Mark the call as non-null-returning (hint for GCC optimisers)
  // This is conservative — a null return means OOM, handled separately
  CALL_EXPR_MUST_TAIL_CALL (raw_alloc) = 0;

  // Save to a temporary so we don't call alloc twice
  tree alloc_tmp = ctx->get_backend ()->temporary_variable (
      ctx->peek_fn ().fndecl, NULL_TREE, ptr_type_node,
      raw_alloc, false, locus, nullptr);
  tree alloc_tmp_ref = alloc_tmp->get_tree (locus);

  // --- 4. Cast *mut u8 → *mut T ---
  tree ptr_to_t  = build_pointer_type (inner_type);
  tree typed_ptr = fold_convert_loc (locus, ptr_to_t, alloc_tmp_ref);

  // --- 5. Compile the inner expression ---
  tree inner_val = CompileExpr::Compile (ctx, expr.get_inner_expr ());

  // --- 6. Store: *typed_ptr = inner_val ---
  tree deref_ptr  = build1_loc (locus, INDIRECT_REF, inner_type, typed_ptr);
  tree store_stmt = build2_loc (locus, MODIFY_EXPR, inner_type,
                                deref_ptr, inner_val);
  ctx->add_statement (store_stmt);

  // --- 7. The Box<T> value is the pointer itself ---
  // Box<T> has repr(transparent) over *mut T for our purposes
  this->translated = typed_ptr;
}
```

---

## Step 5: Test file to add

```rust
// gcc/testsuite/rust/execute/alloc_box_basic.rs
// { dg-do run }
// { dg-options "-frust-incomplete-and-experimental-compiler-do-not-use" }
#![feature(no_core, lang_items, box_syntax, rustc_attrs)]
#![no_core]

#[lang = "sized"]   pub trait Sized {}
#[lang = "copy"]    pub trait Copy {}
#[lang = "owned_box"]
pub struct Box<T>(*mut T);

extern "C" {
    fn malloc(size: usize) -> *mut u8;
    fn free(ptr: *mut u8);
    fn printf(fmt: *const i8, ...) -> i32;
}

#[lang = "exchange_malloc"]
unsafe fn exchange_malloc(size: usize, _align: usize) -> *mut u8 {
    malloc(size)
}

fn main() -> i32 {
    let b: Box<i32> = Box::new(42i32);
    // Dereference the box
    let raw: *mut i32 = b.0;
    let val: i32 = unsafe { *raw };
    // Manual cleanup (until Drop is implemented)
    unsafe { free(raw as *mut u8) };
    val - 42i32  // return 0 = success
}
```

---

## Notes for Reviewer

- `TYPE_SIZE_UNIT` returns the size in bytes (a `tree` of `size_type_node`)
- `TYPE_ALIGN_UNIT` returns alignment in bytes (an `unsigned int` — we wrap in `build_int_cst`)
- The cast pattern (`fold_convert_loc + INDIRECT_REF`) is the same pattern used in `rust-compile-expr.cc:1829` for fat pointer construction — consistent with existing code
- The `Box<T>` representation here is `*mut T` directly; the `owned_box` lang item maps Box to this representation in typecheck
- Full `Box::drop` lowering (calling `__rust_dealloc`) depends on the Drop trait pass (Phase 3), which calls `drop_in_place` at scope exit

# dalmurii

> I seek for portability, not performance.

---

## aclspv / [essential](aclspv/essential/aclspv-essential.md)

An annotated C-family language compiler library that lowers to SPIR-V
directly from the libclang AST, without going through LLVM IR.

**Why not just link clspv?** I tried. It built, then I met static initialization
order and an infinite loop. The problem was not that library — it was that the
compiler boundary lived outside my code. So I moved the boundary inside.

```c
__attribute__((annotate("aclspv_execmodel(0)")))   /* vertex */
void vs(
    __attribute__((annotate("aclspv_storage_class(1)"))) const float* in,
    __attribute__((annotate("aclspv_storage_class(3)"))) float* out) {
    *out = *in * 2.0f;
}
```

| | |
|---|---|
| **Size** | 40k LOC · 365 commits · since 2025.12 |
| **Split** | 26k lines C · 12k lines headers · 2.3k lines C++ templates |
| **Tested** | 49 compile tests, every module validated by `spirv-val` |
| **Spec** | [aclang.adoc](https://github.com/aclspv/essential/blob/master/aclang.adoc) — 1,308 lines |
| **Attributes** | 19 (execution model, storage class, layout, builtin, …) |

**Read**

- [Overview](aclspv/essential/aclspv-essential.md) — timeline, summary, landing page
- [I. Input](aclspv/essential/part-1-input.md) — an IR that loses type is unusable
- [II. Shape](aclspv/essential/part-2-shape.md) — I dropped recursion and built a stack
- [III. Foundation](aclspv/essential/part-3-foundation.md) — the price of a changed requirement
- [IV. Boundary](aclspv/essential/part-4-boundary.md) — portability is not negotiable

<samp>C90 · libclang · SPIR-V · Vulkan · structured control flow · SSA</samp>

---

## Other work

When a tool is missing, I build it.

| | |
|---|---|
| **port89** | Converts headers that do not follow C90 at build time — `long long` to typedefs, enum commas repositioned |
| **PreProc** | The `ae2f_MAC` macro generator — a C++ template substitute that preserves types as comments |

---

[github.com/dalmurii](https://github.com/dalmurii) · [aclspv/essential](https://github.com/aclspv/essential)

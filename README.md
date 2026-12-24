# simd

Portable SIMD-style vector helpers for Velocodex over `[Float]` and `[Int]`
arrays. The API is kernel-oriented, so a future native SIMD backend can replace
the loops without changing callers.

## Installation

```sh
velocodex add simd
```

or:

```toml
[dependencies]
simd = "github:ZFOURTYONE2716/velo-simd"
```

## Usage

```velo
import "pkg:simd" as simd

let a: [Float] = [1.0, 2.0, 3.0, 4.0]
let b: [Float] = [5.0, 6.0, 7.0, 8.0]

let c = simd.fadd(a, b)
let d = simd.fdot(a, b)       // 70.0
let v = simd.fscale(a, 2.0)
```

## API

**Float vectors**
- `fadd`, `fsub`, `fmul`, `fdiv`
- `fscale(a, s)`, `faxpy(alpha, x, y)`
- `fdot(a, b)`, `fsum(a)`, `fmean(a)`, `fnorm(a)`
- `fmin_v`, `fmax_v`, `fclamp_v`, `ffill`

**Fixed 4-lane values**
- `F32x4`, `f32x4_splat`, `f32x4_add`, `f32x4_mul`, `f32x4_dot`

**Int vectors**
- `iadd`, `isub`, `imul`, `iand`, `ior`, `ixor`
- `isum`, `idot`, `iscale`

All element-wise binary operations require equal lengths and panic on mismatch.
## Native x64 SIMD

Import `pkg:simd/native` for compiler intrinsics: `sum_f64`, `dot_f64`, `add_f64`, `mul_f64` (AVX2, 4 doubles/iteration) and `sse_*` variants (SSE2, 2 doubles/iteration). Buffers are raw `Ptr` plus element count and calls belong inside an `unlock-memory-partial` block. These native intrinsics are x64-only; the original software kernels remain portable.

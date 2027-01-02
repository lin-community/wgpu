# wgpu

English | [简体中文](README.zh-CN.md)

WebGPU (`wgpu-native`) C API dynamic FFI bindings and idiomatic [Lin](https://github.com/linlang-dev/lin) (`>=0.22.0`) wrappers for GPU compute and rendering.

Raw bindings (`src/raw.lin`) are generated from the standard WebGPU C header (`headers/webgpu.h`, `webgpu-native/webgpu-headers`) and backed by `core.ffi` + [`lin-community/dynload`](https://github.com/lin-community/dynload) (`>=0.1.7`) with zero link-time C toolchain dependency.

## Features

- **Dynamic Loading (`core.ffi` + `dynload >=0.1.7`)**: Loads `wgpu_native` at runtime using `dynload.Open`, `dynload.Sym`, `dynload.ResolveCandidates`, and `dynload.SafeRegistry` (migrated in `0.2.0` along with `core.alloc`), with cross-platform candidates (`wgpu_native.dll` / `libwgpu_native.so` / `libwgpu_native.dylib`) and `LIN_WGPU_LIB` override.
- **Idiomatic `defer` Resource Management**: `Instance`, `Adapter`, `Device`, `Queue`, `Buffer`, `ShaderModule`, `CommandEncoder`, and `CommandBuffer` all provide idempotent `Release()` methods designed for Lin's `defer`.
- **Safe `WGPUStringView` Helpers**: `EmptyStringView`, `NullTerminatedStringView`, `StringViewFromPtr`, `StringViewToString` (supporting both explicit non-NUL-terminated slices and `WGPU_STRLEN`), and `AllocStringView`/`FreeStringView`.
- **Structured Error Handling**: `WgpuError` wraps dynamic library load errors (`ERR_LIBRARY_NOT_FOUND` / `ERR_SYMBOL_NOT_FOUND`), released-handle guards (`ERR_OBJECT_RELEASED`), argument validation, and native WebGPU status codes.
- **Callback Safety**: async request callbacks copy `WGPUStringView` messages into callback-owned inline buffers before returning (`PassedWithoutOwnership`), use `WGPUCallbackMode_AllowProcessEvents` with atomic completion/abandon handoff, and avoid freeing pending state while a callback may still fire.
- **Instance Lifetime**: `Adapter` retains its owning `Instance`; releasing the instance while an adapter is still in use is reported as `ERR_OBJECT_RELEASED` instead of calling into a dangling pointer.
- **Resilient Loader**: candidate search continues past a library that opens but lacks required symbols; loader state is synchronized by `dynload.SafeRegistry`, replaced handles are retired for process lifetime (never prematurely `dlclose`d) to prevent hot-swap use-after-free, and an explicit non-empty path (`LoadApi` / `LoadLibraryFrom` / `CandidateLibraryPaths`) resolves exclusively to that path with no env/default fallback while empty path preserves `LIN_WGPU_LIB` and platform default candidate search.

## Installation

Requires **Lin `>=0.22.0`**. Add to `lin.toml`:

```toml
[dependencies]
"lin-community/wgpu" = ">=0.2.6"
```

## Regenerating Raw Bindings

`src/raw.lin` is generated from `headers/webgpu.h` with [`bindgen`](https://github.com/lin-community/bindgen):

```bash
bindgen --mode dynamic \
  --input headers/webgpu.h \
  --output src/raw.lin \
  --lib wgpu_native \
  --env LIN_WGPU_LIB \
  --rename keep
```

## Quick Example

```lin
import wgpu

fun main() -> Unit ! wgpu.WgpuError {
	if !wgpu.IsAvailable() {
		return .Ok(.())
	}

	let inst = try wgpu.Instance.Create()
	defer inst.Release()

	let adapter = try inst.RequestDefaultAdapter()
	defer adapter.Release()

	let device = try adapter.RequestDevice("main-device")
	defer device.Release()

	let queue = try device.GetQueue()
	defer queue.Release()

	let shader = try device.CreateShaderModuleWGSL(
		"passthrough",
		"@compute @workgroup_size(1) fn main() {}",
	)
	defer shader.Release()

	let buf = try device.CreateBuffer(
		"storage-buf",
		256,
		wgpu.WGPUBufferUsage_Storage | wgpu.WGPUBufferUsage_CopyDst,
		false,
	)
	defer buf.Release()

	let encoder = try device.CreateCommandEncoder("frame-encoder")
	defer encoder.Release()
	try encoder.ClearBuffer(buf, 0, 256)

	let cmd = try encoder.Finish("frame-cmd")
	defer cmd.Release()
	try queue.SubmitOne(cmd)

	.Ok(.())
}
```

## Environment Variables

- `LIN_WGPU_LIB`: Optional shared library path tried as the first candidate when no explicit override path is given, before platform defaults (explicit non-empty API paths bypass the environment variable).

## Platform & Hardware Disclosure (Appendix H)

- **FFI Boundary (`[ffi]`, L4)**: `wgpu` dynamically loads `wgpu-native` (`libwgpu_native.dylib` / `libwgpu_native.so` / `wgpu_native.dll`) at runtime via `dynload.SafeRegistry` with zero link-time C toolchain requirement. Every `unsafe` block across both library and test files carries an explicit `// SAFETY:` audit comment.
- **Headless Verification vs. Physical GPU (Appendix H)**: All `18/18` unit, callback-trampoline, loader fault-injection, StringView fuzzing, and 8-worker `--race`/`--ubsan` tests execute deterministically without a physical GPU or installed `wgpu_native` library across `native`, `x86_64-linux`, `x86_64-windows`, and `wasm32-wasi`. Live Metal / Vulkan / Direct3D 12 command execution and swapchain presentation require a real `wgpu-native` shared library and compatible hardware GPU adapter (Appendix H).

## Development & Testing

All unit tests run cleanly even without a local `wgpu_native` shared library or GPU (`18/18` passing across default, `--opt speed`, `--race`, and `--ubsan`; 100% audited `// SAFETY:` sites):

```bash
lin fmt --check .
lin check --deny-warnings --include-tests .
lin check --deny-warnings --target x86_64-linux .
lin check --deny-warnings --target x86_64-windows .
lin check --deny-warnings --target wasm32-wasi .
lin test --no-cache -v .
lin test --no-cache --opt speed -v .
lin test --no-cache --race .
lin test --no-cache --ubsan .
lin bench --opt speed --time 100ms --samples 3 .
```

## Benchmarks (`Lin 0.22.0`)

Measured on `aarch64-macos` (`lin bench --opt speed --time 100ms --samples 3 .`, `v0.2.6`):

| Benchmark | Median | Throughput | B/op | allocs/op |
| :--- | :---: | :---: | :---: | :---: |
| `BenchStringViewAndLibraryResolution/StringViewToString` | `78.6 ns` | `400.4 MB/s` | `48 B` | `1` |
| `BenchStringViewAndLibraryResolution/AllocAndFreeStringView` | `100.4 ns` | `313.5 MB/s` | `0 B` | `0` |
| `BenchStringViewAndLibraryResolution/ResolveLibraryCandidates_linux` | `762.9 ns` | — | `223 B` | `4` |

## License

Apache-2.0

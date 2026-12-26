# wgpu

WebGPU (`wgpu-native`) C API dynamic FFI bindings and idiomatic Lin wrappers for GPU compute and rendering.

Raw bindings (`src/raw.lin`) are generated directly from the standard WebGPU C header (`headers/webgpu.h`, `webgpu-native/webgpu-headers`) using `bindgen --mode dynamic` (`core.ffi` + `std.ffi` helpers + `LoadLibraryA`/`dlopen`, zero link-time C toolchain dependency).

## Features

- **Dynamic Loading (`core.ffi` + `std.ffi`)**: Loads `wgpu_native` at runtime with cross-platform candidate resolution (`wgpu_native.dll` / `libwgpu_native.so` / `libwgpu_native.dylib`) and `LIN_WGPU_LIB` environment variable override.
- **Idiomatic `defer` Resource Management**: `Instance`, `Adapter`, `Device`, `Queue`, `Buffer`, `ShaderModule`, `CommandEncoder`, and `CommandBuffer` all provide idempotent `Release()` methods designed for Lin's `defer`.
- **Safe `WGPUStringView` Helpers**: `EmptyStringView`, `NullTerminatedStringView`, `StringViewFromPtr`, `StringViewToString` (supporting both explicit non-NUL-terminated slices and `WGPU_STRLEN`), and `AllocStringView`/`FreeStringView`.
- **Structured Error Handling**: `WgpuError` wraps dynamic library load errors (`ERR_LIBRARY_NOT_FOUND` / `ERR_SYMBOL_NOT_FOUND`), released-handle guards (`ERR_OBJECT_RELEASED`), argument validation, and native WebGPU status codes.
- **Callback Safety**: async request callbacks copy `WGPUStringView` messages into callback-owned inline buffers before returning (`PassedWithoutOwnership`), use `WGPUCallbackMode_AllowProcessEvents` with atomic completion/abandon handoff, and avoid freeing pending state while a callback may still fire.
- **Instance Lifetime**: `Adapter` retains its owning `Instance`; releasing the instance while an adapter is still in use is reported as `ERR_OBJECT_RELEASED` instead of calling into a dangling pointer.
- **Resilient Loader**: candidate search continues past a library that opens but lacks required symbols; loader state is serialized behind a module-level `Channel` semaphore, replaced handles are retired for process lifetime (never prematurely `dlclose`d) to prevent hot-swap use-after-free, and an explicit non-empty path (`LoadApi` / `LoadLibraryFrom` / `CandidateLibraryPaths`) resolves exclusively to that path with no env/default fallback while empty path preserves `LIN_WGPU_LIB` and platform default candidate search.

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

## Development & Testing

All unit tests run cleanly even without a local `wgpu_native` shared library or GPU:

```bash
lin fmt --check .
lin check --deny-warnings .
lin test --no-cache -v .
```

## License

Apache-2.0

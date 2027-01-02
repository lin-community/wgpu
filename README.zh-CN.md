# wgpu

[English](README.md) | 简体中文

基于 `core.ffi` 与 [`lin-community/dynload`](https://github.com/lin-community/dynload)（`>=0.1.7`）动态加载的 [Lin](https://github.com/linlang-dev/lin)（`>=0.22.0`）WebGPU (`wgpu-native`) C API 绑定与惯用封装，覆盖 GPU 计算与渲染。

底层绑定（`src/raw.lin`）由标准 WebGPU C 头文件（`headers/webgpu.h`、`webgpu-native/webgpu-headers`）生成，零链接期 C 工具链依赖。

## 特性

- **动态加载（`core.ffi` + `dynload >=0.1.7`）**：运行时通过 `dynload.Open`、`dynload.Sym`、`dynload.ResolveCandidates` 与 `dynload.SafeRegistry` 加载 `wgpu_native`（`0.2.0` 已迁移至 `dynload` 与 `core.alloc`），支持跨平台候选库名（`wgpu_native.dll` / `libwgpu_native.so` / `libwgpu_native.dylib`）与 `LIN_WGPU_LIB` 环境变量覆盖。
- **惯用 `defer` 资源管理**：`Instance`、`Adapter`、`Device`、`Queue`、`Buffer`、`ShaderModule`、`CommandEncoder` 与 `CommandBuffer` 均提供幂等的 `Release()` 方法，天然配合 Lin `defer`。
- **安全的 `WGPUStringView` 辅助函数**：提供 `EmptyStringView`、`NullTerminatedStringView`、`StringViewFromPtr`、`StringViewToString`（同时支持非 NUL 结尾切片长度与 `WGPU_STRLEN`）以及 `AllocStringView`/`FreeStringView`。
- **结构化错误处理**：`WgpuError` 封装动态库加载错误（`ERR_LIBRARY_NOT_FOUND` / `ERR_SYMBOL_NOT_FOUND`）、已释放句柄防护（`ERR_OBJECT_RELEASED`）、参数校验及原生 WebGPU 状态码。
- **回调安全**：异步请求回调在返回前将 `WGPUStringView` 消息拷入回调持有的内联缓冲（`PassedWithoutOwnership`），使用 `WGPUCallbackMode_AllowProcessEvents` 与原子完成/放弃交接，避免回调仍可能触发时释放挂起状态。
- **实例生命周期保护**：`Adapter` 持有所属 `Instance` 的引用；若在适配器仍在使用时提前释放实例，将返回 `ERR_OBJECT_RELEASED` 而非访问悬空指针。
- **健壮的加载器**：候选搜索会跳过虽能打开但缺少必需符号的库；加载状态由 `dynload.SafeRegistry` 并发保护，被替换的句柄在进程生命周期内保留（避免过早 `dlclose` 引发热切换 UAF）；传入显式非空路径（`LoadApi` / `LoadLibraryFrom` / `CandidateLibraryPaths`）时仅解析该路径而不回退环境变量或默认值，空路径则保持 `LIN_WGPU_LIB` 与平台默认搜索策略。

## 安装

要求 **Lin `>=0.22.0`**。在 `lin.toml` 中添加：

```toml
[dependencies]
"lin-community/wgpu" = ">=0.2.6"
```

## 重新生成底层绑定

`src/raw.lin` 可通过 [`bindgen`](https://github.com/lin-community/bindgen) 从 `headers/webgpu.h` 生成：

```bash
bindgen --mode dynamic \
  --input headers/webgpu.h \
  --output src/raw.lin \
  --lib wgpu_native \
  --env LIN_WGPU_LIB \
  --rename keep
```

## 快速示例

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

## 环境变量

- `LIN_WGPU_LIB`：可选共享库路径；当未传入显式覆盖路径时作为第一候选优先尝试（显式非空 API 路径会跳过该环境变量）。

## 平台与硬件边界披露（附录 H）

- **FFI 边界（`[ffi]`，L4）**：`wgpu` 在运行时经 `dynload.SafeRegistry` 动态加载 `wgpu-native`（`libwgpu_native.dylib` / `libwgpu_native.so` / `wgpu_native.dll`），零链接期 C 工具链依赖；源码与测试中的全部 `unsafe` 块均附 `// SAFETY:` 审计说明。
- **无头验证与真机 GPU 边界（附录 H）**：全部 `18/18` 单元测试、C 回调跳板测试、加载器故障注入、StringView 模糊测试与 8 协程 `--race`/`--ubsan` 压测均可在无实体 GPU 及未安装 `wgpu_native` 共享库环境下于 `native`、`x86_64-linux`、`x86_64-windows`、`wasm32-wasi` 稳定通过；真实 Metal / Vulkan / Direct3D 12 GPU 计算渲染与交换链呈现需宿主机提供 `wgpu-native` 动态库与物理显卡适配器（附录 H）。

## 开发与测试

即使本地没有 `wgpu_native` 动态库或 GPU，全部单元测试均可正常通过（`18/18` 通过默认、`--opt speed`、`--race` 与 `--ubsan`；100% 附 `// SAFETY:` 审计注释）：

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

## 性能基准（`Lin 0.22.0`）

在 `aarch64-macos` 上实测（`lin bench --opt speed --time 100ms --samples 3 .`，`v0.2.6`）：

| 基准用例 | 中位数 | 吞吐量 | B/op | allocs/op |
| :--- | :---: | :---: | :---: | :---: |
| `BenchStringViewAndLibraryResolution/StringViewToString` | `78.6 ns` | `400.4 MB/s` | `48 B` | `1` |
| `BenchStringViewAndLibraryResolution/AllocAndFreeStringView` | `100.4 ns` | `313.5 MB/s` | `0 B` | `0` |
| `BenchStringViewAndLibraryResolution/ResolveLibraryCandidates_linux` | `762.9 ns` | — | `223 B` | `4` |

## 许可证

Apache-2.0

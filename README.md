# onnxruntime

ONNX Runtime C API dynamic FFI bindings and idiomatic Lin wrappers for machine learning inference.

Raw bindings (`src/raw.lin`) are generated directly from the official ONNX Runtime `v1.32.0` C headers (`headers/onnxruntime_c_api.h`, MIT License, commit `fab30a4`) using `bindgen --mode dynamic` (`std.ffi` + `LoadLibraryA`/`dlopen`, zero link-time C toolchain dependency).

## Features

- **Dynamic Loading (`std.ffi`)**: Loads `onnxruntime` at runtime with cross-platform candidate resolution (`onnxruntime.dll` / `libonnxruntime.so.1` / `libonnxruntime.so` / `libonnxruntime.1.dylib` / `libonnxruntime.dylib`) and `LIN_ORT_LIB` environment variable override.
- **Full `OrtApi` Vtable & Version Query**: `Runtime.Init()` / `Runtime.InitWithVersion()` loads `OrtGetApiBase()`, queries `GetVersionString()`, and resolves the complete 429-slot `OrtApi` vtable.
- **Idiomatic Resource Lifecycle**: `Env`, `Session`, `SessionOptions`, `RunOptions`, `MemoryInfo`, and `Tensor` all provide idempotent `Release()` methods designed for Lin's `defer`.
- **Typed Tensor Helpers**: `Tensor.FromF32`, `Tensor.FromI64`, `Tensor.FromI32`, `Tensor.FromBytes`, plus shape/dtype inspection (`IsTensor`, `ElementType`, `Shape`) and data extraction (`ToF32List`, `ToI64List`, `ToI32List`).
- **Safe `OrtStatus` Error Handling**: `CheckStatus` extracts `OrtErrorCode` and error message into `OrtError` and always releases the native `OrtStatus` handle.

## Upstream Headers

- Source: [`microsoft/onnxruntime`](https://github.com/microsoft/onnxruntime) tag `v1.32.0` (`fab30a4`)
- Files: `headers/onnxruntime_c_api.h`, `headers/onnxruntime_error_code.h`, `headers/onnxruntime_ep_c_api.h`
- Upstream License: MIT

## Regenerating Raw Bindings

`src/raw.lin` is generated from `headers/onnxruntime_c_api.h` with [`bindgen`](https://github.com/lin-community/bindgen):

```bash
bindgen --mode dynamic \
  --input headers/onnxruntime_c_api.h \
  --output src/raw.lin \
  --lib onnxruntime \
  --libs libonnxruntime.so.1,libonnxruntime.1.dylib \
  --env LIN_ORT_LIB \
  --block-prefix OrtSessionOptionsAppendExecutionProvider_ \
  --rename keep
```

## Quick Example

```lin
import onnxruntime

fun Main() -> Unit ! onnxruntime.OrtError {
	if !onnxruntime.IsAvailable() {
		return .Ok(.())
	}

	let rt = try onnxruntime.Runtime.Init()
	Println("ONNX Runtime version: " + rt.VersionString())

	let env = try rt.CreateEnv(onnxruntime.ORT_LOGGING_LEVEL_WARNING, "lin-app")
	defer env.Release()

	let opts = try rt.CreateSessionOptions()
	defer opts.Release()
	try opts.SetIntraOpNumThreads(4)
	try opts.SetGraphOptimizationLevel(onnxruntime.ORT_ENABLE_ALL)

	let session = try env.CreateSessionFromFile("model.onnx", opts)
	defer session.Release()

	let mem = try onnxruntime.MemoryInfo.Cpu(rt)
	defer mem.Release()

	let input = try onnxruntime.Tensor.FromF32(mem, [1.0, 2.0, 3.0, 4.0], [1, 4])
	defer input.Release()

	let outputs = try session.Run(["input"], [input], ["output"])
	var i: I64 = 0
	for i < outputs.Len() {
		defer outputs[i].Release()
		let vals = try outputs[i].ToF32List()
		Println("output len: " + I64ToString(vals.Len()))
		i += 1
	}
	.Ok(.())
}
```

## Environment Variables

- `LIN_ORT_LIB`: Optional explicit path to the `onnxruntime` shared library (`onnxruntime.dll` / `libonnxruntime.so` / `libonnxruntime.dylib`).

## Development & Testing

All unit tests run cleanly even without a local `onnxruntime` shared library or `.onnx` model:

```bash
lin fmt --check .
lin check --deny-warnings .
lin test --no-cache -v .
```

## License

Apache-2.0

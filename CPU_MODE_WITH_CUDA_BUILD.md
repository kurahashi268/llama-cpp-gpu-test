# Using CPU Mode with CUDA-Enabled Build

## The Question

**Can a CUDA-enabled build (GPU Release mode) work on CPU-only systems?**

**Answer:** **Yes, by design it should work**, but there can be issues with DLL loading.

## How It's Supposed to Work

Your code has CPU fallback logic (lines 810-824 in `main.cpp`):

1. ✅ Calls `llama_backend_init()` 
2. ✅ Calls `ggml_backend_load_all()` - tries to load all backends
3. ✅ Checks `llama_supports_gpu_offload()` - detects if GPU is available
4. ✅ Falls back to CPU (`gpu_layers = 0`) if no GPU detected

**The code is designed to work in CPU mode even when CUDA is enabled at build time.**

## The Problem

When CUDA support is compiled in:
- The `ggml-cuda.dll` is built and linked
- Windows tries to load CUDA DLLs (`cudart64_12.dll`, `nvcuda.dll`) at startup
- If `nvcuda.dll` is missing (no GPU drivers), Windows shows an error **before your code runs**
- CPU fallback code never gets a chance to execute

## Solutions

### Solution 1: Force CPU Mode via Environment Variable

Even with a CUDA-enabled build, you can force CPU mode:

**Before running the application:**
```cmd
set LLAMA_GPU_LAYERS=0
llama-cpp-gpu.exe --test
```

**Or set it permanently:**
1. Windows Search → "Environment Variables"
2. Add new system/user variable:
   - Name: `LLAMA_GPU_LAYERS`
   - Value: `0`
3. Restart Visual Studio

This tells the application to use 0 GPU layers (CPU-only) regardless of GPU detection.

### Solution 2: Build Separate CPU-Only Version

For systems without NVIDIA GPUs, build a CPU-only version:

1. **Switch CMake preset:**
   - From: `Windows x64 CUDA Release`
   - To: `Windows x64 CPU Release`

2. **Rebuild:**
   ```cmd
   rmdir /s /q build
   ```
   Then rebuild in Visual Studio

3. **This version:**
   - ✅ No CUDA DLLs linked
   - ✅ Smaller executable
   - ✅ Works on any system
   - ❌ Can't use GPU even if available later

### Solution 3: Use Delay Loading (Advanced)

Modify CMakeLists.txt to use delay loading for CUDA DLLs, so they only load when actually needed:

```cmake
# After line 43 (before add_subdirectory)
if(MSVC AND GGML_CUDA)
    # Delay load CUDA DLLs so they don't block startup
    set(CMAKE_EXE_LINKER_FLAGS "${CMAKE_EXE_LINKER_FLAGS} /DELAYLOAD:cudart64_12.dll /DELAYLOAD:cublas64_12.dll")
endif()
```

This allows the application to start even if CUDA DLLs are missing, and only loads them when CUDA features are actually used.

## Current Behavior

With your current CUDA-enabled build:

| System Type | Result |
|-------------|--------|
| **Has NVIDIA GPU + Drivers** | ✅ Works with GPU acceleration |
| **Has NVIDIA GPU, no drivers** | ❌ Fails with `nvcuda.dll` error |
| **No NVIDIA GPU** | ❌ Fails with `nvcuda.dll` error |
| **Has NVIDIA GPU + `LLAMA_GPU_LAYERS=0`** | ✅ Works in CPU mode |

## Recommended Approach

**For maximum compatibility, build TWO versions:**

1. **GPU Version** (`windows-cuda-release`):
   - For systems with NVIDIA GPUs
   - Can fall back to CPU if `LLAMA_GPU_LAYERS=0` is set
   - But may fail on systems without GPU drivers

2. **CPU Version** (`windows-release`):
   - For systems without NVIDIA GPUs
   - Guaranteed to work everywhere
   - Can't use GPU even if available

## Quick Test

To test CPU mode with your current CUDA build:

```cmd
# Set environment variable
set LLAMA_GPU_LAYERS=0

# Run the application
llama-cpp-gpu.exe --test
```

You should see:
```
No GPU detected at runtime - falling back to CPU mode
The program will work normally using CPU, but may be slower.
```

If you still get the `nvcuda.dll` error, it means the DLL loading happens before environment variables are checked. In that case, Solution 3 (delay loading) or Solution 2 (separate CPU build) is needed.

## Summary

- **Design:** CUDA-enabled builds SHOULD work in CPU mode
- **Reality:** DLL loading can prevent CPU fallback from working
- **Fix:** Use `LLAMA_GPU_LAYERS=0` environment variable, or build separate CPU version
- **Best Practice:** Build both versions for maximum compatibility


# LLAMA.CPP GPU - Visual Studio CMake Project

Cross-platform LLM chatbot with CUDA GPU acceleration, configured for Visual Studio development on Windows x64.

## Prerequisites

### Required
- **Visual Studio 2022** (or later) with:
  - Desktop development with C++
  - CMake tools for Windows
- **CUDA Toolkit** (12.0 or later recommended)
- **CMake** 3.14 or later
- **Git**

### Optional
- **NVIDIA GPU** with Compute Capability 7.5 or higher
- **NVIDIA GPU Drivers** (latest version)

## Getting Started

### 1. Clone the Repository

```bash
git clone <repository-url>
cd llama-cpp-gpu
```

### 2. Visual Studio Setup

#### Option A: Using CMake Presets (Recommended)

1. Open Visual Studio 2022
2. Select **File → Open → CMake...**
3. Navigate to the project directory and select the root `CMakeLists.txt`
4. Visual Studio will automatically detect the CMake presets
5. Select a preset from the configuration dropdown:
   - **Windows x64 CUDA Release** - For optimized CUDA builds
   - **Windows x64 CUDA Debug** - For CUDA debugging
   - **Windows x64 CPU Release** - CPU-only release build
   - **Windows x64 CPU Debug** - CPU-only debug build

6. Build the project:
   - Press **F7** or select **Build → Build All**

#### Option B: Using Command Line

```bash
# Configure the project
cmake --preset windows-cuda-release

# Build the project
cmake --build --preset windows-release
```

### 3. Run the Application

The compiled executable will be located in:
```
build/bin/llama-cpp-gpu.exe
```

#### Test Mode (Interactive Chatbot)

```bash
.\build\bin\llama-cpp-gpu.exe --test
```

#### IPC Mode (Shared Memory for C# Integration)

```bash
.\build\bin\llama-cpp-gpu.exe
```

## Project Structure

```
llama-cpp-gpu/
├── CMakeLists.txt          # Main CMake configuration
├── CMakePresets.json       # Visual Studio presets
├── .gitignore              # Git ignore rules
├── main.cpp                # Application source code
└── llama.cpp/              # llama.cpp library (submodule)
```

## Configuration

### CUDA Settings

The project automatically detects and configures CUDA. You can customize CUDA settings in `CMakeLists.txt`:

```cmake
# Set CUDA architectures for your GPU
set(CMAKE_CUDA_ARCHITECTURES "75;80;86;89")  # Turing, Ampere, Ada, Blackwell

# Disable CUDA if needed
option(GGML_CUDA "Enable CUDA support" OFF)
```

### Build Types

- **Release**: Optimized build with full optimizations
- **Debug**: Debug symbols enabled, no optimizations

### Environment Variables

The application supports the following environment variables:

```bash
# Set number of GPU layers (0 = CPU only, 999 = all layers)
set LLAMA_GPU_LAYERS=999

# Set chunk size for streaming output
set LLAMA_CHUNK_TOKENS=8

# Configure CPU threading for optimal performance
# By default, uses all available CPU cores for maximum speed
# Set to specific values to limit CPU usage or for fine-tuning
set LLAMA_N_THREADS=8          # Number of threads for token generation (default: all cores)
set LLAMA_N_THREADS_BATCH=8    # Number of threads for batch/prompt processing (default: all cores)
```

## Troubleshooting

**For detailed troubleshooting, see [TROUBLESHOOTING.md](TROUBLESHOOTING.md)**

### CMake Compiler Test Error

If you see `CMake Error at CMakeTestCXXCompiler.cmake`:
1. **Switch from Visual Studio Insiders to Stable** (most common fix)
2. **Use Developer Command Prompt** instead of IDE
3. **Clear CMake cache**: Delete `build` folder and reconfigure

### CUDA Not Found

If CUDA is not detected:

1. Ensure CUDA Toolkit is installed: `nvcc --version`
2. Set `CUDA_PATH` environment variable to your CUDA installation
3. Restart Visual Studio after installing CUDA
4. In CMake, set the CUDA toolchain manually:
   ```
   -DCMAKE_CUDA_COMPILER="C:/Program Files/NVIDIA GPU Computing Toolkit/CUDA/v12.x/bin/nvcc.exe"
   ```

### Linking Errors

If you encounter linking errors:

1. Check that you have the correct architecture selected (x64)
2. Verify all required libraries are available
3. Clean and rebuild the solution
4. Ensure llama.cpp submodule is initialized: `git submodule update --init --recursive`

### GPU Not Detected at Runtime

The application will automatically fall back to CPU if no GPU is detected. This is normal behavior.

To verify GPU availability:
```bash
nvidia-smi
```

## Development Notes

### Visual Studio Features

- **IntelliSense**: Full C++ IntelliSense support
- **CMake Integration**: Native CMake support with presets
- **CUDA Debugging**: GPU debugging with NVIDIA Nsight
- **Parallel Compilation**: Automatic multi-threaded compilation

### Build Commands

Visual Studio build commands:
- **F7**: Build
- **Ctrl+F5**: Run without debugging
- **F5**: Run with debugging
- **Ctrl+Shift+B**: Build only active project

## License

MIT

## Acknowledgments

- Built on [llama.cpp](https://github.com/ggerganov/llama.cpp)
- GPU acceleration powered by CUDA and cuBLAS


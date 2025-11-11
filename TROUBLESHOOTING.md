# Troubleshooting Guide

## CMake Compiler Test Errors

### Error: `CMake Error at CMakeTestCXXCompiler.cmake`

This error occurs when CMake cannot compile a simple test program with your C++ compiler.

#### Solution 1: Visual Studio Insiders Version

If you're using **Visual Studio 2022 Insiders**, try switching to **Visual Studio 2022 Stable**:

1. In Visual Studio, go to: **Tools → Options → CMake**
2. Change the generator to: `Visual Studio 17 2022` (not Insiders)
3. Or manually edit `CMakePresets.json`:

```json
"generator": "Visual Studio 17 2022"
```

**Alternative**: Use the command line instead of Visual Studio:

```cmd
cmake -G "Visual Studio 17 2022" -A x64 -B build -S .
```

#### Solution 2: Clear CMake Cache

Sometimes a corrupted cache can cause this error:

```cmd
REM Delete the build directory
rmdir /s /q build

REM Or manually delete CMakeCache.txt
del CMakeCache.txt
```

#### Solution 3: Developer Command Prompt

Always run CMake from the **Developer Command Prompt for Visual Studio**:

1. Open **Start Menu** → Search for "Developer Command Prompt for Visual Studio 2022"
2. Navigate to your project directory
3. Run CMake commands from there

This ensures all compiler environment variables are set correctly.

#### Solution 4: Check Compiler Installation

Verify that MSVC is installed:

```cmd
cl
```

If this shows an error, you need to install the C++ compiler:

1. Open **Visual Studio Installer**
2. Click **Modify** on your VS 2022 installation
3. Enable **Desktop development with C++**
4. Click **Modify** to install

#### Solution 5: Specify Compiler Explicitly

Try specifying the compiler explicitly:

```cmd
cmake -G "Visual Studio 17 2022" -A x64 ^
  -DCMAKE_C_COMPILER="C:/Program Files/Microsoft Visual Studio/2022/Community/VC/Tools/MSVC/14.x/bin/Hostx64/x64/cl.exe" ^
  -DCMAKE_CXX_COMPILER="C:/Program Files/Microsoft Visual Studio/2022/Community/VC/Tools/MSVC/14.x/bin/Hostx64/x64/cl.exe" ^
  -B build -S .
```

Replace `14.x` with your actual MSVC version number.

#### Solution 6: Check CMake Version

Older CMake versions may have issues with Visual Studio 2022. Ensure you have CMake 3.14 or later:

```cmd
cmake --version
```

If outdated, update CMake:
- Download from: https://cmake.org/download/
- Or use Visual Studio's bundled CMake (usually latest)

## CUDA Not Found

### Error: "CUDA Toolkit not found"

**Solution:**

1. Verify CUDA installation:
   ```cmd
   nvcc --version
   ```

2. Set CUDA_PATH environment variable:
   - Open **System Properties → Environment Variables**
   - Add `CUDA_PATH` = `C:\Program Files\NVIDIA GPU Computing Toolkit\CUDA\v12.x`
   - Add to PATH: `%CUDA_PATH%\bin`
   - Restart Visual Studio after setting

3. Specify CUDA manually in CMake:
   ```cmd
   cmake -G "Visual Studio 17 2022" -A x64 ^
     -DCMAKE_CUDA_COMPILER="C:/Program Files/NVIDIA GPU Computing Toolkit/CUDA/v12.x/bin/nvcc.exe" ^
     -B build -S .
   ```

## Linking Errors

### Error: "Cannot open include file" or linking errors

**Solution:**

1. Verify llama.cpp is present:
   ```cmd
   dir llama.cpp
   ```

2. Reinitialize if needed:
   ```cmd
   git submodule update --init --recursive
   ```

3. Clean build:
   ```cmd
   rmdir /s /q build
   cmake --preset windows-cuda-release
   cmake --build --preset windows-release
   ```

## Build Performance Issues

### Build is extremely slow

**Solution:**

1. Use Release mode for testing:
   ```cmd
   cmake --preset windows-cuda-release
   ```

2. Enable parallel builds:
   ```cmd
   cmake --build --preset windows-release --parallel
   ```

3. Disable CUDA if not needed:
   ```cmd
   cmake --preset windows-release
   ```

## Runtime Errors

### "GPU not detected" message

This is **normal** if you don't have an NVIDIA GPU. The application will automatically use CPU mode.

To verify GPU:
```cmd
nvidia-smi
```

### "Model not found"

Create the models directory and add your GGUF model:

```cmd
mkdir models
REM Copy your .gguf model file to models/
```

## Visual Studio Specific Issues

### IntelliSense not working

**Solution:**

1. Go to **Project → CMake Settings**
2. Click **Reset Cache**
3. Close and reopen Visual Studio

### Configuration dropdown is empty

**Solution:**

1. Verify `CMakePresets.json` is in the project root
2. Check JSON syntax is valid
3. Restart Visual Studio

### CMake configuration keeps failing

**Solution:**

1. Close Visual Studio
2. Delete `.vs` folder in project root
3. Delete `build` folder
4. Reopen Visual Studio
5. Let CMake configure fresh

## Getting More Help

If you're still stuck:

1. Check CMake error log:
   ```
   build/CMakeFiles/CMakeError.log
   ```

2. Check CMake output log:
   ```
   build/CMakeFiles/CMakeOutput.log
   ```

3. Run CMake with verbose output:
   ```cmd
   cmake --preset windows-cuda-release -- --debug-output
   ```

4. Search for similar issues:
   - [llama.cpp issues](https://github.com/ggerganov/llama.cpp/issues)
   - [CMake documentation](https://cmake.org/documentation/)



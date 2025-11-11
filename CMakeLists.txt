cmake_minimum_required(VERSION 3.14)

project("llama-cpp-gpu" 
    VERSION 1.0.0
    LANGUAGES C CXX)

# Set C++ standard
set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

# Set output directories
set(CMAKE_RUNTIME_OUTPUT_DIRECTORY ${CMAKE_BINARY_DIR}/bin)
set(CMAKE_LIBRARY_OUTPUT_DIRECTORY ${CMAKE_BINARY_DIR}/lib)
set(CMAKE_ARCHIVE_OUTPUT_DIRECTORY ${CMAKE_BINARY_DIR}/lib)

# Set llama.cpp build options before adding subdirectory
set(LLAMA_STANDALONE OFF)
set(LLAMA_BUILD_COMMON OFF CACHE BOOL "Build common utils library" FORCE)
set(LLAMA_BUILD_TESTS OFF CACHE BOOL "Build tests" FORCE)
set(LLAMA_BUILD_TOOLS OFF CACHE BOOL "Build tools" FORCE)
set(LLAMA_BUILD_EXAMPLES OFF CACHE BOOL "Build examples" FORCE)
set(LLAMA_BUILD_SERVER OFF CACHE BOOL "Build server example" FORCE)
set(LLAMA_ALL_WARNINGS OFF CACHE BOOL "Enable all compiler warnings" FORCE)

# Fix PDB file conflicts (C1090 error) - Must be set BEFORE add_subdirectory
# This prevents multiple compiler processes from writing to the same PDB
if(MSVC)
    # Use /FS flag to allow multiple compiler processes to write to PDB files simultaneously
    # This is critical for parallel builds to avoid C1090 errors
    set(CMAKE_C_FLAGS "${CMAKE_C_FLAGS} /FS")
    set(CMAKE_CXX_FLAGS "${CMAKE_CXX_FLAGS} /FS")
    
    # Set global PDB output directory to avoid conflicts
    set(CMAKE_PDB_OUTPUT_DIRECTORY ${CMAKE_BINARY_DIR}/pdb)
    set(CMAKE_PDB_OUTPUT_DIRECTORY_DEBUG ${CMAKE_BINARY_DIR}/pdb/Debug)
    set(CMAKE_PDB_OUTPUT_DIRECTORY_RELEASE ${CMAKE_BINARY_DIR}/pdb/Release)
endif()

# Set CUDA as ON by default
option(GGML_CUDA "Enable CUDA support" ON)
set(GGML_CUDA_GRAPHS_DEFAULT ON)

# Use delay loading for CUDA DLLs to allow CPU fallback when GPU drivers are missing
# This allows the application to start even without nvcuda.dll, and only loads CUDA DLLs when actually needed
if(MSVC AND GGML_CUDA)
    set(CMAKE_EXE_LINKER_FLAGS "${CMAKE_EXE_LINKER_FLAGS} /DELAYLOAD:cudart64_12.dll /DELAYLOAD:cublas64_12.dll")
    # Add delay load helper library
    set(CMAKE_EXE_LINKER_FLAGS "${CMAKE_EXE_LINKER_FLAGS} delayimp.lib")
endif()

# Add llama.cpp as a subdirectory
add_subdirectory(llama.cpp)

# Set build type (only for single-config generators like Makefiles and Ninja)
# Must be after project() is called
if(NOT CMAKE_BUILD_TYPE AND NOT CMAKE_CONFIGURATION_TYPES)
    set(CMAKE_BUILD_TYPE Release CACHE STRING "Build type" FORCE)
    message(STATUS "Setting build type to '${CMAKE_BUILD_TYPE}' as none was specified.")
endif()

# Enable parallel builds
include(ProcessorCount)
ProcessorCount(N)
if(NOT N EQUAL 0)
    set(CMAKE_BUILD_PARALLEL_LEVEL ${N} CACHE STRING "Number of parallel jobs for building")
endif()


# Create the executable
add_executable(llama-cpp-gpu
    main.cpp
)

# Configure PDB file settings for the executable (prevents C1090 errors)
if(MSVC)
    set_target_properties(llama-cpp-gpu PROPERTIES
        PDB_OUTPUT_DIRECTORY ${CMAKE_BINARY_DIR}/pdb
        PDB_OUTPUT_DIRECTORY_DEBUG ${CMAKE_BINARY_DIR}/pdb/Debug
        PDB_OUTPUT_DIRECTORY_RELEASE ${CMAKE_BINARY_DIR}/pdb/Release
    )
endif()

# Link against llama library
target_link_libraries(llama-cpp-gpu
    PRIVATE
    llama
)

# Optional: Suppress warnings from llama.cpp library code
# Uncomment the following block if you want to suppress C6011, C6387, C6386 warnings
# These warnings are in third-party code (ggml-quants.c) and may not be immediately fixable
# if(MSVC)
#     # Suppress specific Code Analysis warnings from llama.cpp
#     target_compile_options(llama PRIVATE 
#         /wd6011  # NULL pointer dereference warning
#         /wd6387  # Buffer overrun warning (qsort contract)
#         /wd6386  # Buffer overrun warning
#     )
# endif()

# Include directories
target_include_directories(llama-cpp-gpu
    PRIVATE
    ${CMAKE_CURRENT_SOURCE_DIR}/llama.cpp/include
    ${CMAKE_CURRENT_SOURCE_DIR}/llama.cpp/ggml/include
)

# Set output directory for executable
# For multi-config generators (like Visual Studio), use per-config directories
if(CMAKE_CONFIGURATION_TYPES)
    set_target_properties(llama-cpp-gpu PROPERTIES
        RUNTIME_OUTPUT_DIRECTORY_DEBUG ${CMAKE_BINARY_DIR}/bin/Debug
        RUNTIME_OUTPUT_DIRECTORY_RELEASE ${CMAKE_BINARY_DIR}/bin/Release
        RUNTIME_OUTPUT_DIRECTORY_MINSIZEREL ${CMAKE_BINARY_DIR}/bin/MinSizeRel
        RUNTIME_OUTPUT_DIRECTORY_RELWITHDEBINFO ${CMAKE_BINARY_DIR}/bin/RelWithDebInfo
    )
else()
    set_target_properties(llama-cpp-gpu PROPERTIES
        RUNTIME_OUTPUT_DIRECTORY ${CMAKE_BINARY_DIR}/bin
    )
endif()


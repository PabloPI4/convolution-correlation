cmake_minimum_required(VERSION 3.20)
 
# ─────────────────────────────────────────────────────────────────────────────
# CUDA ARCHITECTURE — must be set BEFORE project() / enable_language(CUDA)
#
# CMake 4.x + CMP0104 NEW prohíbe que ptxas elija arquitectura por defecto
# (sm_52), lo que rompe con CUDA 11.x.  Fijamos aquí un valor conservador
# que funciona con CUDA 11.x y 12.x.  El usuario puede sobreescribirlo:
#   cmake … -DCMAKE_CUDA_ARCHITECTURES="86"        # una GPU concreta
#   cmake … -DCMAKE_CUDA_ARCHITECTURES="75;86;89"  # varias
#   cmake … -DCMAKE_CUDA_ARCHITECTURES=native      # detectar en tiempo de build (CUDA >= 11.6)
# ─────────────────────────────────────────────────────────────────────────────
set(CMAKE_CUDA_ARCHITECTURES "75" CACHE STRING
    "CUDA architectures to compile for (e.g. 75, 86, 89, native)")
 
if(POLICY CMP0104)
    cmake_policy(SET CMP0104 NEW)
endif()
 
# ─────────────────────────────────────────────────────────────────────────────
project(Convolution LANGUAGES CXX)
# CUDA se habilita más abajo (condicionalmente) para no pagar el coste del
# probe cuando ENABLE_GPU=OFF.
# ─────────────────────────────────────────────────────────────────────────────
 
# ─────────────────────────────────────────────
# 1.  C++ standard
# ─────────────────────────────────────────────
set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_CXX_EXTENSIONS OFF)
 
# ─────────────────────────────────────────────
# 2.  User-selectable optimisation flag
#     cmake -DOPT_LEVEL=O3   (default: O2)
# ─────────────────────────────────────────────
set(OPT_LEVEL "O2" CACHE STRING "Optimisation level: O0 | O1 | O2 | O3 | Ofast")
set_property(CACHE OPT_LEVEL PROPERTY STRINGS O0 O1 O2 O3 Ofast)
 
if(NOT OPT_LEVEL MATCHES "^O(0|1|2|3|fast)$")
    message(FATAL_ERROR
        "Invalid OPT_LEVEL '${OPT_LEVEL}'. "
        "Allowed values: O0, O1, O2, O3, Ofast.")
endif()
 
# Strip any -O flag that CMake's build-type machinery may inject, then add ours.
add_compile_options(-${OPT_LEVEL})
string(REGEX REPLACE "-O[0-9a-z]+" "" CMAKE_CXX_FLAGS_RELEASE "${CMAKE_CXX_FLAGS_RELEASE}")
string(REGEX REPLACE "-O[0-9a-z]+" "" CMAKE_CXX_FLAGS_DEBUG   "${CMAKE_CXX_FLAGS_DEBUG}")
 
message(STATUS "Optimisation level   : -${OPT_LEVEL}")
 
# ─────────────────────────────────────────────
# 3.  OpenMP  (required for the MT target)
# ─────────────────────────────────────────────
find_package(OpenMP REQUIRED)
 
# ─────────────────────────────────────────────
# 4.  Optional CUDA support  (-DENABLE_GPU=ON)
# ─────────────────────────────────────────────
option(ENABLE_GPU "Build the CUDA convolution target" OFF)
 
if(ENABLE_GPU)
    # enable_language aqui (no en LANGUAGES de project()) para que
    # CMAKE_CUDA_ARCHITECTURES ya este en cache cuando se lanza el probe.
    enable_language(CUDA)
    find_package(CUDAToolkit REQUIRED)
 
    # Propagar el flag de optimizacion al compilador de device code
    set(CMAKE_CUDA_FLAGS "${CMAKE_CUDA_FLAGS} -${OPT_LEVEL}")
 
    message(STATUS "CUDA architectures   : ${CMAKE_CUDA_ARCHITECTURES}")
    message(STATUS "CUDA toolkit version : ${CUDAToolkit_VERSION}")
endif()
 
# ─────────────────────────────────────────────
# 5.  GoogleTest
# ─────────────────────────────────────────────
find_package(GTest REQUIRED)
include(GoogleTest)
enable_testing()
 
# ─────────────────────────────────────────────
# 6.  Common warning flags (Clang & GCC)
# ─────────────────────────────────────────────
set(COMMON_WARNINGS
    -Wall
    -Wextra
    -Wpedantic
    -Werror
)
 
# ─────────────────────────────────────────────
# 7.  Library targets
# ─────────────────────────────────────────────
 
# -- 7a. Pure C++ ---------------------------------------------------------------
add_library(convolution_scst STATIC
    src/cpu/convolution_scst.cpp
)
target_include_directories(convolution_scst PUBLIC include)
target_compile_options(convolution_scst PRIVATE ${COMMON_WARNINGS})
 
# -- 7b. C++ + AVX2 -------------------------------------------------------------
add_library(convolution_vtst STATIC
    src/cpu/convolution_vtst.cpp
)
target_include_directories(convolution_vtst PUBLIC include)
target_compile_options(convolution_vtst PRIVATE
    ${COMMON_WARNINGS}
    -mavx2
    -mfma
)
 
# -- 7c. C++ + AVX2 + OpenMP ----------------------------------------------------
add_library(convolution_vtmt STATIC
    src/cpu/convolution_vtmt.cpp
)
target_include_directories(convolution_vtmt PUBLIC include)
target_compile_options(convolution_vtmt PRIVATE
    ${COMMON_WARNINGS}
    -mavx2
    -mfma
)
target_link_libraries(convolution_vtmt PUBLIC OpenMP::OpenMP_CXX)
 
# -- 7d. CUDA -------------------------------------------------------------------
if(ENABLE_GPU)
    add_library(convolution_gpu STATIC
        src/gpu/convolution_gpu.cu
    )
    target_include_directories(convolution_gpu PUBLIC include)
    set_target_properties(convolution_gpu PROPERTIES
        CUDA_SEPARABLE_COMPILATION ON
    )
    target_link_libraries(convolution_gpu PUBLIC CUDA::cudart)
endif()
 
# ─────────────────────────────────────────────
# 8.  Test executables  (one per suite -> ctest -L <suite>)
# ─────────────────────────────────────────────
 
add_executable(test_scst tests/test_scst.cpp)
target_link_libraries(test_scst PRIVATE convolution_scst GTest::GTest GTest::Main)
gtest_discover_tests(test_scst PROPERTIES LABELS "scst")
 
add_executable(test_vtst tests/test_vtst.cpp)
target_link_libraries(test_vtst PRIVATE convolution_vtst GTest::GTest GTest::Main)
gtest_discover_tests(test_vtst PROPERTIES LABELS "vtst")
 
add_executable(test_vtmt tests/test_vtmt.cpp)
target_link_libraries(test_vtmt PRIVATE convolution_vtmt GTest::GTest GTest::Main)
gtest_discover_tests(test_vtmt PROPERTIES LABELS "vtmt")
 
if(ENABLE_GPU)
    add_executable(test_gpu tests/test_gpu.cpp)
    target_link_libraries(test_gpu PRIVATE
        convolution_gpu GTest::GTest GTest::Main CUDA::cudart)
    gtest_discover_tests(test_gpu PROPERTIES LABELS "gpu")
endif()
 
# ─────────────────────────────────────────────
# 9.  Summary
# ─────────────────────────────────────────────
message(STATUS "Compiler (CXX)       : ${CMAKE_CXX_COMPILER_ID} ${CMAKE_CXX_COMPILER_VERSION}")
message(STATUS "Build type           : ${CMAKE_BUILD_TYPE}")
message(STATUS "GPU support          : ${ENABLE_GPU}")
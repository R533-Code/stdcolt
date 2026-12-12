set(CMAKE_POLICY_VERSION_MINIMUM 3.5 CACHE STRING "" FORCE)
list(APPEND CMAKE_MODULE_PATH "${CMAKE_CURRENT_SOURCE_DIR}/3rd_party/libsimdpp/cmake")
include(SimdppMultiarch)

simdpp_get_compilable_archs(COMPILABLE_ARCHS)
# Apple clang compiles for any Apple architecture (-arch arm64 on an Intel
# Mac), so keep only the variants of the architecture being built.
if(APPLE)
    if(CMAKE_OSX_ARCHITECTURES)
        set(_stdcolt_simd_arch "${CMAKE_OSX_ARCHITECTURES}")
    else()
        set(_stdcolt_simd_arch "${CMAKE_SYSTEM_PROCESSOR}")
    endif()
    if(_stdcolt_simd_arch MATCHES "^(x86_64|amd64)$")
        list(FILTER COMPILABLE_ARCHS EXCLUDE REGEX "NEON")
    else()
        list(FILTER COMPILABLE_ARCHS EXCLUDE REGEX "X86")
    endif()
endif()
simdpp_multiarch(STDCOLT_SIMD_OBJS
    "simd.cpp"
    ${COMPILABLE_ARCHS}
)

ec_add_library_dynamic(simd OUT _simd
    NO_CONFORMANT_PREPROCESSOR_MSVC
)

target_include_directories(${_simd} PRIVATE "3rd_party/libsimdpp")
# fix sources of simd target:
target_sources(${_simd} PRIVATE ${STDCOLT_SIMD_OBJS})

if (STDCOLT_ENABLE_TESTS)
    ec_add_tests(test_simd OUT _test
        TESTING_FRAMEWORK doctest
        LINK_WITH ${_simd}
    )
endif()
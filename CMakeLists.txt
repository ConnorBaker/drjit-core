# ----------------------------------------------------------
# Top-level Dr.Jit-Core CMake file, requires a recent version
# ----------------------------------------------------------
cmake_minimum_required (VERSION 3.13...3.18)

project(drjit-core
  DESCRIPTION
    "Dr.Jit-Core"
  LANGUAGES
    CXX C
)

# ----------------------------------------------------------
#  Optional features available to users
# ----------------------------------------------------------

set(_drjit_core_standalone OFF)
if (CMAKE_SOURCE_DIR STREQUAL CMAKE_CURRENT_SOURCE_DIR)
  set(_drjit_core_standalone ON)
endif()
option(DRJIT_CORE_INSTALL "Install Dr.Jit-Core and its CMake package?" ${_drjit_core_standalone})
option(DRJIT_USE_SYSTEM_NANOTHREAD "Use an installed nanothread?" OFF)
option(DRJIT_USE_SYSTEM_LZ4 "Use an installed LZ4?" OFF)
option(DRJIT_USE_SYSTEM_XXHASH "Use an installed xxHash?" OFF)
option(DRJIT_USE_SYSTEM_ROBIN_MAP "Use an installed robin-map?" OFF)

option(DRJIT_DYNAMIC_LLVM "Resolve LLVM dynamically at run time?" ON)
option(DRJIT_CORE_ENABLE_TESTS "Build Dr.Jit-Core test suite?" OFF)

if (NOT APPLE)
  option(DRJIT_ENABLE_CUDA  "Enable the NVIDIA CUDA backend?" ON)
  option(DRJIT_DYNAMIC_CUDA "Resolve CUDA dynamically at run time?" ON)
  option(DRJIT_ENABLE_OPTIX "Allow the use of OptiX ray tracing calls in kernels?" ON)
endif()

if (APPLE)
  option(DRJIT_ENABLE_METAL "Enable the Apple Metal backend?" ON)
endif()

if (NOT MSVC)
  option(DRJIT_SANITIZE_UBSAN   "Enable the address sanitizer (GCC, Clang)" OFF)
  option(DRJIT_SANITIZE_ASAN    "Enable the undefined behavior sanitizer (GCC, Clang)" OFF)
  option(DRJIT_SANITIZE_INTENSE "Add costly internal instrumentation to catch undefined behavior." OFF)
endif()

# ----------------------------------------------------------
#  Check if submodules have been checked out, or fail early
# ----------------------------------------------------------

set(DRJIT_CMAKE_DEFAULTS "${CMAKE_CURRENT_SOURCE_DIR}/ext/nanothread/ext/cmake-defaults"
    CACHE PATH "Directory containing the Mitsuba cmake-defaults project")
if (NOT EXISTS "${DRJIT_CMAKE_DEFAULTS}/CMakeLists.txt")
  message(FATAL_ERROR "The Dr.Jit-Core dependencies are missing! "
    "You probably did not clone the project with --recursive. It is possible to recover "
    "by invoking\n$ git submodule update --init --recursive")
endif()

# ----------------------------------------------------------
#  Build defaults for projects by the Realistic Graphics Lab
# ----------------------------------------------------------

include("${DRJIT_CMAKE_DEFAULTS}/CMakeLists.txt")

# ----------------------------------------------------------
#  Print a few messages explaining what will be compiled
# ----------------------------------------------------------

if (DRJIT_DYNAMIC_LLVM)
  message(STATUS "Dr.Jit-Core: LLVM will be loaded dynamically at runtime.")
else()
  message(STATUS "Dr.Jit-Core: linking against LLVM shared libraries.")
endif()

if (DRJIT_ENABLE_CUDA)
  if (DRJIT_DYNAMIC_CUDA)
    message(STATUS "Dr.Jit-Core: CUDA will be loaded dynamically at runtime.")
  else()
    message(STATUS "Dr.Jit-Core: linking against CUDA shared libraries.")
  endif()

  if (DRJIT_ENABLE_OPTIX)
    message(STATUS "Dr.Jit-Core: OptiX support enabled.")
  else()
    message(STATUS "Dr.Jit-Core: OptiX support disabled.")
  endif()
endif()

if (DRJIT_ENABLE_METAL)
  message(STATUS "Dr.Jit-Core: Metal GPU backend enabled.")
else()
  message(STATUS "Dr.Jit-Core: Metal GPU backend disabled.")
endif()

# ----------------------------------------------------------
#  Build the nanothread library
# ----------------------------------------------------------

if (DRJIT_USE_SYSTEM_NANOTHREAD)
  find_package(nanothread CONFIG REQUIRED)
else()
  add_subdirectory(ext/nanothread)
  mark_as_advanced(NANOTHREAD_ENABLE_TESTS NANOTHREAD_STATIC)
endif()

# Tool to embed binary blobs (compressed PTX kernels, the Metal metallib)
include(${CMAKE_CURRENT_SOURCE_DIR}/cmake/bin2c.cmake)

# LZ4 dictionaries for the kernel cache
if (WIN32)
  set(DRJIT_LZ4_DICT_OBJECT coff)
  set(DRJIT_OBJECT_SUFFIX obj)
elseif (APPLE)
  set(DRJIT_LZ4_DICT_OBJECT macho)
  set(DRJIT_OBJECT_SUFFIX o)
else()
  set(DRJIT_LZ4_DICT_OBJECT elf)
  set(DRJIT_OBJECT_SUFFIX o)
endif()

set(DRJIT_LZ4_DICT_SYMBOLS lz4_dict_object)
set(DRJIT_LZ4_DICT_INPUTS
  ${CMAKE_CURRENT_SOURCE_DIR}/resources/lz4_dict_${DRJIT_LZ4_DICT_OBJECT})

if (DRJIT_ENABLE_METAL)
  list(APPEND DRJIT_LZ4_DICT_SYMBOLS lz4_dict_metallib lz4_dict_mpso)
  list(APPEND DRJIT_LZ4_DICT_INPUTS
    ${CMAKE_CURRENT_SOURCE_DIR}/resources/lz4_dict_metallib
    ${CMAKE_CURRENT_SOURCE_DIR}/resources/lz4_dict_mpso)
endif()

drjit_embed_binary(
  OUTPUT  ${CMAKE_CURRENT_BINARY_DIR}/resources/lz4_dicts.c
  SYMBOLS ${DRJIT_LZ4_DICT_SYMBOLS}
  INPUTS  ${DRJIT_LZ4_DICT_INPUTS}
  TYPE    char)


# ----------------------------------------------------------
#  Build Dr.Jit-Core
# ----------------------------------------------------------

if (DRJIT_ENABLE_CUDA)
  # Precompiled CUDA PTX kernels
  drjit_embed_binary(
    OUTPUT  ${CMAKE_CURRENT_BINARY_DIR}/resources/kernels_75.c
    SYMBOLS kernels_75
    INPUTS  ${CMAKE_CURRENT_SOURCE_DIR}/resources/kernels_75.lz4
    TYPE    char
    HEADER  resources/kernels.h)

  set(DRJIT_CUDA_FILES
    # CUDA backend
    src/cuda_api.h
    src/cuda_api.cpp
    src/cuda_core.cpp
    src/cuda_green.h
    src/cuda_green.cpp
    src/cuda_tex.h
    src/cuda_tex.cpp
    src/cuda_eval.cpp
    src/cuda_ts.h
    src/cuda_ts.cpp
    src/cuda_scatter.h
    src/cuda_scatter.cpp
    src/cuda_packet.h
    src/cuda_packet.cpp
    src/cuda_array.h
    src/cuda_array.cpp
    # CUDA / OpenGL interop
    include/drjit-core/gl_interop.h
    src/gl_interop.cpp

    # Precompiled CUDA PTX kernels (embedded above)
    ${CMAKE_CURRENT_BINARY_DIR}/resources/kernels_75.c
  )
endif()

if (DRJIT_ENABLE_OPTIX)
  set(DRJIT_OPTIX_FILES
    src/optix.h
    src/optix_api.h
    src/optix_api.cpp
    src/optix_coop_vec.h
    src/optix_coop_vec.cpp
    src/optix_core.cpp)
endif()

if (DRJIT_ENABLE_METAL)
  set(DRJIT_METAL_FILES
    include/drjit-core/metal.h
    src/metal.h
    src/metal_core.mm
    src/metal_eval.h
    src/metal_eval.cpp
    src/metal_ts.h
    src/metal_ts.mm
    src/metal_tex.h
    src/metal_tex.mm
    src/metal_scatter.h
    src/metal_scatter.cpp
    src/metal_packet.h
    src/metal_packet.cpp
    src/metal_array.h
    src/metal_array.cpp
    src/metal_coop_vec.h
    src/metal_coop_vec.cpp)
endif()


add_library(
  drjit-core SHARED
  include/drjit-core/jit.h
  include/drjit-core/traits.h
  include/drjit-core/hash.h
  include/drjit-core/array.h
  include/drjit-core/texture.h
  include/drjit-core/half.h

  src/common.h
  src/internal.h
  src/alloc.h
  src/hash.h
  src/log.h           src/log.cpp
  src/strbuf.h        src/strbuf.cpp
  src/var.h           src/var.cpp
  src/array.h         src/array.cpp
  src/op.h            src/op.cpp
  src/malloc.h        src/malloc.cpp
  src/registry.h      src/registry.cpp
  src/util.h          src/util.cpp
  src/record_ts.h     src/record_ts.cpp
  src/coop_vec.h      src/coop_vec.cpp
  src/reorder.h       src/reorder.cpp

  # CUDA backend, if enabled
  ${DRJIT_CUDA_FILES}

  # OptiX backend, if enabled
  ${DRJIT_OPTIX_FILES}

  # Metal backend, if enabled
  ${DRJIT_METAL_FILES}

  # LLVM backend
  src/llvm_api.h
  src/llvm_api.cpp
  src/llvm_core.cpp
  src/llvm_orcv2.h
  src/llvm_orcv2.cpp
  src/llvm_eval.h
  src/llvm_eval.cpp
  src/llvm_red.h
  src/llvm_gemm.h
  src/llvm_ts.h
  src/llvm_ts.cpp
  src/llvm_scatter.h
  src/llvm_scatter.cpp
  src/llvm_packet.h
  src/llvm_packet.cpp
  src/llvm_array.h
  src/llvm_array.cpp
  src/llvm_coop_vec.h
  src/llvm_coop_vec.cpp

  src/io.h       src/io.cpp
  src/history.h  src/history.cpp
  src/unit.h     src/unit.cpp
  src/eval.h     src/eval.cpp
  src/call.h     src/call.cpp
  src/isect.h    src/isect.cpp
  src/loop.h     src/loop.cpp
  src/cond.h     src/cond.cpp
  src/init.cpp
  src/api.cpp

  # Profiling
  src/nvtx_api.h src/nvtx_api.cpp
  src/profile.h src/profile.cpp

  # LZ4 kernel-cache dictionaries (CUDA PTX kernels are added under
  # DRJIT_CUDA_FILES so they are only compiled with the CUDA backend)
  resources/kernels.h
  ${CMAKE_CURRENT_BINARY_DIR}/resources/lz4_dicts.c
)

target_include_directories(drjit-core PRIVATE ${CMAKE_CURRENT_SOURCE_DIR})
target_include_directories(drjit-core PRIVATE ${CMAKE_CURRENT_BINARY_DIR})

target_compile_features(drjit-core PUBLIC cxx_std_17)

if (DRJIT_USE_SYSTEM_ROBIN_MAP)
  find_package(tsl-robin-map CONFIG REQUIRED)
  # Upstream 1.4.1 and Mitsuba's patched copy share the same version.
  include(CMakePushCheckState)
  include(CheckCXXSourceCompiles)
  cmake_push_check_state(RESET)
  set(CMAKE_REQUIRED_LIBRARIES tsl::robin_map)
  unset(DRJIT_HAS_EMPLACE_HASH CACHE)
  check_cxx_source_compiles([=[
    #include <tsl/robin_map.h>
    int main() {
      tsl::robin_map<int, int> values;
      values.try_emplace_hash(1, 1, 1);
    }
  ]=] DRJIT_HAS_EMPLACE_HASH)
  cmake_pop_check_state()
  if (NOT DRJIT_HAS_EMPLACE_HASH)
    message(FATAL_ERROR "The selected robin-map lacks try_emplace_hash. Install "
      "mitsuba-renderer/robin-map at the ext/robin_map revision or set "
      "DRJIT_USE_SYSTEM_ROBIN_MAP=OFF.")
  endif()
  target_link_libraries(drjit-core PRIVATE tsl::robin_map)
else()
  target_include_directories(drjit-core PRIVATE ext/robin_map/include)
endif()

# LZ4 and xxHash share a source directory. Stage only selected headers so a
# bundled library cannot shadow the other one's installed headers.
set(_drjit_private_includes "${CMAKE_CURRENT_BINARY_DIR}/drjit-private")
if (DRJIT_USE_SYSTEM_LZ4)
  find_package(lz4 CONFIG QUIET)
  if (TARGET LZ4::lz4)
    target_link_libraries(drjit-core PRIVATE LZ4::lz4)
  else()
    find_package(PkgConfig REQUIRED)
    pkg_check_modules(LZ4 REQUIRED IMPORTED_TARGET liblz4)
    target_link_libraries(drjit-core PRIVATE PkgConfig::LZ4)
  endif()
else()
  target_sources(drjit-core PRIVATE ext/lz4/lz4.c ext/lz4/lz4hc.c)
  target_compile_definitions(drjit-core PRIVATE -DLZ4LIB_VISIBILITY=)
  foreach(_header lz4.h lz4hc.h)
    configure_file("ext/lz4/${_header}" "${_drjit_private_includes}/${_header}" COPYONLY)
  endforeach()
endif()

if (DRJIT_USE_SYSTEM_XXHASH)
  find_package(xxHash CONFIG REQUIRED)
  target_link_libraries(drjit-core PRIVATE xxHash::xxhash)
else()
  # src/hash.h requests XXH_INLINE_ALL. The bundled copy is header only.
  configure_file(ext/lz4/xxhash.h "${_drjit_private_includes}/xxhash.h" COPYONLY)
endif()
target_include_directories(drjit-core PRIVATE "${_drjit_private_includes}")

if (MSVC)
  # C24127 conditional expression is constant (a few in robin_hash.h)
  # C24324 structure was padded due to alignment specifier
  # C26800 use of a moved from object: 'object'. (false-positive when using structured bindings)
  target_compile_options(drjit-core PRIVATE /wd4127 /wd4324 /wd6800)

  # Allow throwing exceptions even from "extern C" code
  target_compile_options(drjit-core PUBLIC /EHs)

  # MSVC doesn't define this instruction set macro unlike all other compilers
  # so force enable it
  target_compile_definitions(drjit-core PUBLIC -D__F16C__)

  # Workaround to avoid a particular crash due to MS VC++ runtime library binary
  # incompatibility. In general the runtime version needs to be at least as new
  # as toolset version but this define provides one such "escape hatch" if that
  # strictly isn't the case to combat against a commonly encountered reported crash
  target_compile_definitions(drjit-core PUBLIC -D_DISABLE_CONSTEXPR_MUTEX_CONSTRUCTOR)
endif()

if (CMAKE_CXX_COMPILER_ID MATCHES "GNU")
  # GCC static analysis incorrectly warns about free() application to Variable::stmt
  target_compile_options(drjit-core PRIVATE -Wno-free-nonheap-object)
  target_link_options(drjit-core PRIVATE -Wno-free-nonheap-object)
endif()

# The stack protector (on by default on some distributions) has a noticeable
# runtime cost in Dr.Jit's hot tracing functions, with little benefit given its
# threat model (nonexistent). Disable it in optimized builds only.
if (CMAKE_CXX_COMPILER_ID MATCHES "GNU" OR CMAKE_CXX_COMPILER_ID MATCHES "Clang")
  include(CheckCXXCompilerFlag)
  check_cxx_compiler_flag(-fno-stack-protector DRJIT_HAVE_NO_STACK_PROTECTOR)
  if (DRJIT_HAVE_NO_STACK_PROTECTOR)
    target_compile_options(drjit-core PRIVATE
      $<$<OR:$<CONFIG:Release>,$<CONFIG:MinSizeRel>>:-fno-stack-protector>)
  endif()
endif()

# The following compiler flags are needed for Clang/GCC to autovectorize the
# batched GEMM
if (NOT MSVC)
  set_source_files_properties(src/llvm_ts.cpp PROPERTIES COMPILE_OPTIONS
    "-fassociative-math;-fno-signed-zeros;-fno-trapping-math")
endif()


target_include_directories(drjit-core
  PUBLIC
  $<BUILD_INTERFACE:${CMAKE_CURRENT_SOURCE_DIR}/include>
  $<INSTALL_INTERFACE:${CMAKE_INSTALL_INCLUDEDIR}>)

target_compile_definitions(drjit-core PRIVATE -DDRJIT_BUILD=1)

# File name suffix of cache entries holding LLVM object files
target_compile_definitions(drjit-core PRIVATE
  -DDRJIT_OBJECT_SUFFIX="${DRJIT_OBJECT_SUFFIX}")
target_link_libraries(drjit-core PRIVATE nanothread)

if (DRJIT_DYNAMIC_CUDA OR APPLE)
  target_compile_definitions(drjit-core PRIVATE -DDRJIT_DYNAMIC_CUDA=1)
else()
  find_package(CUDA REQUIRED)
  target_include_directories(drjit-core PRIVATE ${CUDA_INCLUDE_DIRS})
  target_link_libraries(drjit-core PRIVATE cuda)
endif()

if (DRJIT_DYNAMIC_LLVM)
  target_compile_definitions(drjit-core PRIVATE -DDRJIT_DYNAMIC_LLVM=1)
else()
  # LLVM's package version file only accepts an exact major.minor match, so
  # check the minimum version by hand
  find_package(LLVM REQUIRED)
  if (LLVM_VERSION_MAJOR LESS 18)
    message(FATAL_ERROR "Dr.Jit-Core: LLVM 18 or newer is required (found version ${LLVM_PACKAGE_VERSION}).")
  endif()
  target_include_directories(drjit-core PRIVATE ${LLVM_INCLUDE_DIRS})
  target_link_directories(drjit-core PRIVATE ${LLVM_LIB_DIRS})
  llvm_config(drjit-core USE_SHARED core support executionengine orcjit orcdebugging analysis native target mcdisassembler irreader scalaropts)
endif()

if (DRJIT_ENABLE_OPTIX)
  target_compile_definitions(drjit-core PRIVATE -DDRJIT_ENABLE_OPTIX=1)
  if (WIN32)
    target_link_libraries(drjit-core PRIVATE Cfgmgr32)
  endif()
endif()


if (DRJIT_ENABLE_CUDA)
  target_compile_definitions(drjit-core PRIVATE -DDRJIT_ENABLE_CUDA=1)
endif()

if (DRJIT_ENABLE_METAL)
  target_compile_definitions(drjit-core PRIVATE -DDRJIT_ENABLE_METAL=1)
  # Precompiled (and compressed) Metal utility kernels
  drjit_embed_binary(
    OUTPUT  ${CMAKE_CURRENT_BINARY_DIR}/resources/metal_kernels.c
    SYMBOLS metal_kernels
    INPUTS  ${CMAKE_CURRENT_SOURCE_DIR}/resources/metal_kernels.lz4
    TYPE    char
    HEADER  resources/metal_kernels.h)
  target_sources(drjit-core PRIVATE
    resources/metal_kernels.h
    "${CMAKE_CURRENT_BINARY_DIR}/resources/metal_kernels.c")
  target_link_libraries(drjit-core PRIVATE
    "-framework Foundation"
    "-framework Metal"
    "-framework MetalPerformanceShaders")

  # The native Objective-C++ Metal backend files use ARC.
  set_source_files_properties(
    src/metal_core.mm
    src/metal_ts.mm
    src/metal_tex.mm
    PROPERTIES COMPILE_FLAGS "-fobjc-arc")
endif()

if (UNIX)
  target_link_libraries(drjit-core PRIVATE dl pthread)
endif()

if (DRJIT_USE_STD_MUTEX)
  # Public: the Dr.Jit AD layer includes lock.h and must agree on the layout
  target_compile_definitions(drjit-core PUBLIC -DDRJIT_USE_STD_MUTEX)
endif()

if (DRJIT_SANITIZE_UBSAN)
  list(APPEND DRJIT_SANITIZE "undefined")
endif()

if (DRJIT_SANITIZE_ASAN)
  list(APPEND DRJIT_SANITIZE "address")
endif()

if (DRJIT_SANITIZE_INTENSE)
  target_compile_definitions(drjit-core PRIVATE -DDRJIT_SANITIZE_INTENSE)
endif()

if (DRJIT_SANITIZE)
  string (REPLACE ";" "," DRJIT_SANITIZE "${DRJIT_SANITIZE}")
  target_compile_options(drjit-core PUBLIC -fsanitize=${DRJIT_SANITIZE})
  target_link_options (drjit-core PUBLIC -fsanitize=${DRJIT_SANITIZE})
endif()

set_target_properties(drjit-core PROPERTIES INTERPROCEDURAL_OPTIMIZATION_RELEASE        TRUE)
set_target_properties(drjit-core PROPERTIES INTERPROCEDURAL_OPTIMIZATION_MINSIZEREL     TRUE)
set_target_properties(drjit-core PROPERTIES INTERPROCEDURAL_OPTIMIZATION_RELWITHDEBINFO FALSE)
set_target_properties(drjit-core PROPERTIES INTERPROCEDURAL_OPTIMIZATION_DEBUG          FALSE)

if (DRJIT_CORE_ENABLE_TESTS)
  enable_testing()
  add_subdirectory(tests)
endif()

if (DRJIT_CORE_INSTALL)
  set(_drjit_core_cmake_dir "${CMAKE_INSTALL_LIBDIR}/cmake/drjit-core")
  if (NOT DRJIT_USE_SYSTEM_NANOTHREAD AND NOT NANOTHREAD_STATIC)
    install(TARGETS nanothread EXPORT drjit-core-targets
            RUNTIME DESTINATION "${CMAKE_INSTALL_BINDIR}"
            LIBRARY DESTINATION "${CMAKE_INSTALL_LIBDIR}"
            ARCHIVE DESTINATION "${CMAKE_INSTALL_LIBDIR}")
    if (APPLE)
      set_property(TARGET drjit-core APPEND PROPERTY INSTALL_RPATH "@loader_path")
    elseif (UNIX)
      set_property(TARGET drjit-core APPEND PROPERTY INSTALL_RPATH "$ORIGIN")
    endif()
  endif()
  install(TARGETS drjit-core EXPORT drjit-core-targets
          RUNTIME DESTINATION "${CMAKE_INSTALL_BINDIR}"
          LIBRARY DESTINATION "${CMAKE_INSTALL_LIBDIR}"
          ARCHIVE DESTINATION "${CMAKE_INSTALL_LIBDIR}")
  install(DIRECTORY include/drjit-core DESTINATION "${CMAKE_INSTALL_INCLUDEDIR}")
  install(FILES drjit-core-config.cmake DESTINATION "${_drjit_core_cmake_dir}")
  install(EXPORT drjit-core-targets
          FILE drjit-core-targets.cmake DESTINATION "${_drjit_core_cmake_dir}")
endif()

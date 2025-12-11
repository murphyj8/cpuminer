cmake_minimum_required(VERSION 3.36)
project(cpuminer VERSION 2.5.1 LANGUAGES C ASM)

include(CheckIncludeFile)
include(CheckFunctionExists)
include(CheckCSourceCompiles)
include(GNUInstallDirs)

# Options
option(ENABLE_ASSEMBLY "Enable assembly-language routines" ON)
option(USE_BUNDLED_JANSSON "used bundled compat/jansson instead of system jansson" OFF)

# Architecture detection
string(TOLOWER "${CMAKE_SYSTEM_PROCESSOR}" PROC)
message(STATUS "Detected Architecture -> ${PROC}")

set(ARCH_x86 FALSE)
set(ARCH_x86_64 FALSE)
set(ARCH_ARM FALSE)
set(ARCH_PPC FALSE)

if (PROC MATCHES "i.86")
    set(ARCH_x86 TRUE)
elseif (PROC MATCHES "x86_64|amd64")
    set(ARCH_x86_64 TRUE)
elseif (PROC MATCHES "arm|arm64|aarch64")
    set(ARCH_ARM TRUE)
elseif (PROC MATCHES "ppc|powerpc")
    set(ARCH_PPC TRUE)
endif()

# sources
set(MINERD_SOURCES
    cpu-miner.c
    util.c
    sha2.c
    scrypt.c
)

set(MINERD_HEADERS
    elist.h
    miner.h
    compat.h
)

# Conditional Assembly (ASM) sources
if(ENABLE_ASSEMBLY)
  add_compile_definitions(USE_ASM=1)

  if(ARCH_x86)
    list(APPEND MINERD_SOURCES sha2-x86.S scrypt-x86.S)
  endif()

  if(ARCH_x86_64)
    list(APPEND MINERD_SOURCES sha2-x64.S scrypt-x64.S)
  endif()

  if(ARCH_ARM)
    list(APPEND MINERD_SOURCES sha2-arm.S scrypt-arm.S)
  endif()

  if(ARCH_PPC)
    list(APPEND MINERD_SOURCES sha2-ppc.S scrypt-ppc.S)
  endif()

else()
  add_compile_definitions(USE_ASM=0)
endif()

# pthrads
find_package(Threads REQUIRED)

# libcurl
find_package(CURL REQUIRED)
if(NOT CURL_FOUND)
  message(FATAL_ERROR "Missing required libcurl >= 7.15.2")
endif()

if(USE_BUNDLED_JANSSON)
  add_subdirectory(compat/jansson)
  set(JANSSON_LIBS jansson)
  set(JANSSON_INCLUDES ${CMAKE_SOURCE_DIR}/compat/jansson)
else()
  find_library(JANSSON_LIB jansson)
  find_path(JANSSON_INCLUDE_DIR NAMES jansson.h)
  
  if(JANSSON_LIB)
    set(JANSSON_LIBS ${JANSSON_LIB})
    message(STATUS, "JANSSON_LIB -> ${JANSSON_LIB}")
    message(STATUS, "INCLUDES -> ${JANSSON_INCLUDE_DIR}")
  else()
    message(FATAL_ERROR "jansson not found (use -DUSE_BUNDLED_JANSSON=ON)")
  endif()
endif()

# header & system checks
check_include_file("sys/endian.h" HAVE_SYS_ENDIAN_H)
check_include_file("sys/param.h" HAVE_SYS_PARAM_H)
check_include_file("syslog.h" HAVE_SYSLOG_H)
check_include_file("sys/sysctl.h" HAVE_SYS_SYSCTL_H)

check_function_exists(getopt_long HAVE_GETOPT_LONG)
check_function_exists(alloca HAVE_ALLOCA)

# SIMD / AVX probing (macOS + Linux) (leaned on AI Gemini for this bit)
if(ENABLE_ASSEMBLY AND ARCH_x86_64)
  CHECK_C_SOURCE_COMPILES(
    "int main(){ __asm__(\"vmovdqa %ymm0, %ymm1\"); return 0; }"
    HAVE_AVX
  )

  CHECK_C_SOURCE_COMPILES(
    "int main(){ __asm__(\"vprotd $7, %xmm0, %xmm1\"); return 0; }"
    HAVE_XOP
  )

  CHECK_C_SOURCE_COMPILES(
    "int main(){ __asm__(\"vpaddd %ymm0, %ymm1, %ymm2\"); return 0; }"
    HAVE_AVX2
  )

  if(HAVE_AVX)
    target_compile_options(minerd PRIVATE -mavx)
    add_compile_definitions(USE_AVX=1)
  endif()

  if(HAVE_XOP)
    add_compile_definitions(USE_XOP=1)
  endif()

  if(HAVE_AVX2)
    target_compile_options(minerd PRIVATE -mavx2)
    add_compile_definitions(USE_AVX2=1)
  endif()

endif()

# Generate config header
configure_file(
  ${CMAKE_SOURCE_DIR}/cpuminer-cmake-config.h.in
  ${CMAKE_BINARY_DIR}/cpuminer-config.h
)

include_directories(
  ${CMAKE_BINARY_DIR}
  ${JANSSON_INCLUDE_DIR}
)

# Build executable
add_executable(minerd
  ${MINERD_SOURCES}
  ${MINERD_HEADERS}
)

# Match minerd_CFLAGS
target_compile_options(minerd PRIVATE -fno-strict-aliasing)

# Match minerd_CPPFLAGS
target_include_directories(minerd PRIVATE ${JANSSON_INCLUDE_DIR})

# Match minerd_LDADD
target_link_libraries(minerd
  PRIVATE
    CURL::libcurl
    ${JANSSON_LIBS}
    Threads::Threads
)

# -----------------------
# Installation (Linux + macOS)
# -----------------------
install(TARGETS minerd
  RUNTIME DESTINATION ${CMAKE_INSTALL_BINDIR}
)

install(FILES minerd.1
  DESTINATION ${CMAKE_INSTALL_MANDIR}/man1
)

install(FILES example-cfg.json nomacro.pl
  DESTINATION ${CMAKE_INSTALL_DATADIR}/cpuminer
)
cmake_minimum_required(VERSION 3.20...3.30)

if(CMAKE_VERSION VERSION_GREATER_EQUAL 4.3)
  set(_spdx_license SPDX_LICENSE "MIT")
endif()

project(CMakeDemos
LANGUAGES C CXX
${_spdx_license}
DESCRIPTION "Demonstrate CMake usage"
HOMEPAGE_URL https://github.com/scivision/cmake-utils)

enable_testing()

list(APPEND CMAKE_MODULE_PATH ${CMAKE_CURRENT_SOURCE_DIR}/cmake)

option(fortran "Enable Fortran" ON)
set_directory_properties(PROPERTIES EP_UPDATE_DISCONNECTED true)


# --- auto-ignore build directory
file(GENERATE OUTPUT .gitignore CONTENT "*")

message(STATUS "CMake ${CMAKE_VERSION}")

add_subdirectory(autotools)

if(fortran)
  add_subdirectory(fetchContent)
endif()

add_subdirectory(archive_extract)

add_subdirectory(print_target_properties)

add_subdirectory(openmp)
add_subdirectory(opencl)

add_subdirectory(system)

add_subdirectory(syntax)

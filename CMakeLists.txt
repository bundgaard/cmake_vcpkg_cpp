cmake_minimum_required(VERSION 3.20)

project(AppWithVcpkg LANGUAGES CXX VERSION 1.0.0 DESCRIPTION "CMake project with VCPKG")

set(CMAKE_CXX_STANDARD 20)
set(CMAKE_CXX_STANDARD_REQUIRED On)

add_subdirectory(cli)
add_subdirectory(lib)
add_subdirectory(test)
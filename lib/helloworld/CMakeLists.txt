set(This "helloworld")

add_library(${This} STATIC 
    src/helloworld.cpp 
    include/helloworld/helloworld.h)

target_include_directories(${This} 
    PUBLIC 
    $<BUILD_INTERFACE:${CMAKE_CURRENT_SOURCE_DIR}/include>
    $<INSTALL_INTERFACE:include>)

target_sources(${This} 
    PUBLIC 
    FILE_SET headers 
    TYPE HEADERS 
    BASE_DIRS ${CMAKE_CURRENT_SOURCE_DIR} 
    FILES "include/helloworld/helloworld.h")

add_library(lib::${This} ALIAS ${This})
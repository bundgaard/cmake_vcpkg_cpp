set(This "hello")
add_executable(${This} src/main.cpp)

target_link_libraries(${This} PRIVATE lib::helloworld)
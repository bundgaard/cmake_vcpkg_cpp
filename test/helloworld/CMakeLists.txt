find_package(GTest CONFIG REQUIRED)

set(This "helloworld-test")

add_executable(${This} src/HelloWorldTest.cpp)


target_link_libraries(${This} PRIVATE GTest::gtest_main)
enable_testing()
add_test(AllTestInMain ${This})
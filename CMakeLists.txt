cmake_minimum_required(VERSION 3.21)
project(boost-project)

add_executable(myboostapp main.cpp)
target_include_directories(myboostapp PRIVATE ${BOOST_INCLUDE_DIRS})
target_link_libraries(myboostapp PRIVATE uring)

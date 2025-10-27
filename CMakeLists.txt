cmake_minimum_required(VERSION 3.15)
project(opengl_demo CXX)

find_package(OpenGL REQUIRED)
find_package(glfw3 REQUIRED)

add_executable(${PROJECT_NAME} main.cpp)
target_link_libraries(${PROJECT_NAME} OpenGL::GL glfw)

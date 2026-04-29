cmake_minimum_required(VERSION 3.15)
project(IntroOpenGl)

set(CMAKE_CXX_STANDARD 20)
set(CMAKE_CXX_STANDARD_REQUIRED ON)



add_executable(IntroOpenGl
    "main.cpp"
    "config.h"
   )


find_package(glfw3 CONFIG REQUIRED)
find_package(glm CONFIG REQUIRED)
find_package(Stb REQUIRED)
find_package(OpenGL REQUIRED)
find_package(GLUT REQUIRED)
find_package(glad CONFIG REQUIRED)


target_link_libraries(IntroOpenGl PRIVATE
    glfw
    glm::glm
    OpenGL::GL
    GLUT::GLUT
    glad::glad
)


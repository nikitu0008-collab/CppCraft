cmake_minimum_required(VERSION 3.20)
project(CppCraft LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 23)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_CXX_EXTENSIONS OFF)

find_package(FLTK REQUIRED)
if(FLTK_FOUND)
  include_directories(${FLTK_INCLUDE_DIR})
endif()

add_executable(cpp_craft
    src/main.cpp
    src/CodeGenerator.cpp
    src/GuiGenerator.cpp
)

target_include_directories(cpp_craft PRIVATE include)
target_link_libraries(cpp_craft PRIVATE ${FLTK_LIBRARIES})

if (WIN32)
  target_link_libraries(cpp_craft PRIVATE ws2_32 comctl32)
endif()

if (MSVC)
  target_compile_options(cpp_craft PRIVATE /W4)
else()
  target_compile_options(cpp_craft PRIVATE -Wall -Wextra -pedantic)
endif()

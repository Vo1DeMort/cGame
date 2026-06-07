cmake_minimum_required(VERSION 3.20)
project(cGame C)

find_package(raylib REQUIRED)

add_executable(cGame src/main.c)

target_link_libraries(cGame PRIVATE raylib)

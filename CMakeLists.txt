cmake_minimum_required(VERSION 4.1)
project(algorithms)

set(CMAKE_CXX_STANDARD 20)

add_executable(algorithms main.cpp
        StackInterface.h
        StackTypes.h)

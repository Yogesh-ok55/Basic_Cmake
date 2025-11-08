cmake_minimum_required(VERSION 3.10)
project(MyProject)

# Set C++ standard
set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED True)

# Include header files
include_directories(include)

# Binary files destination
set(CMAKE_RUNTIME_OUTPUT_DIRECTORY ${CMAKE_SOURCE_DIR}/bin)

# First executable
add_executable(app1
    src/main1.cpp
    src/utils.cpp
)

# Second executable
add_executable(app2
    src/main2.cpp
    src/utils.cpp
)


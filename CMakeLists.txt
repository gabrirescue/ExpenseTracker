cmake_minimum_required(VERSION 3.28)
project(ExpenseTracker)

set(CMAKE_CXX_STANDARD 11)

set(Qt6_DIR "/opt/homebrew/Cellar/qt/6.9.2:")

find_package(Qt6 COMPONENTS Widgets REQUIRED)

add_executable(ExpenseTracker main.cpp)

target_link_libraries(ExpenseTracker Qt6::Widgets)

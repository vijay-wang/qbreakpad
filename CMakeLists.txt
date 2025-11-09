cmake_minimum_required(VERSION 3.14)

project(qbreakpad_prj LANGUAGES CXX)

set(CMAKE_INCLUDE_CURRENT_DIR ON)
set(CMAKE_AUTOUIC ON)
set(CMAKE_AUTOMOC ON)
set(CMAKE_AUTORCC ON)
set(CMAKE_CXX_STANDARD 11)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

find_package(QT NAMES Qt6 Qt5 COMPONENTS Core Network REQUIRED)
find_package(Qt${QT_VERSION_MAJOR} COMPONENTS Core Network REQUIRED)

include_directories(third_party/breakpad/src)

add_library(qbreakpad_static STATIC
    handler/QBreakpadHttpUploader.h
    handler/QBreakpadHandler.h
    handler/singletone/singleton.h
    handler/singletone/call_once.h
    handler/QBreakpadHttpUploader.cpp
    handler/QBreakpadHandler.cpp
)
set_target_properties(qbreakpad_static PROPERTIES OUTPUT_NAME "QBreakpad")
target_link_libraries(qbreakpad_static PRIVATE Qt${QT_VERSION_MAJOR}::Core Qt${QT_VERSION_MAJOR}::Network)

add_library(qbreakpad SHARED
    handler/QBreakpadHttpUploader.h
    handler/QBreakpadHandler.h
    handler/singletone/singleton.h
    handler/singletone/call_once.h
    handler/QBreakpadHttpUploader.cpp
    handler/QBreakpadHandler.cpp
)
set_target_properties(qbreakpad PROPERTIES OUTPUT_NAME "QBreakpad")
target_link_libraries(qbreakpad PRIVATE Qt${QT_VERSION_MAJOR}::Core Qt${QT_VERSION_MAJOR}::Network)

target_compile_definitions(qbreakpad PRIVATE QBREAKPAD_PRJ_LIBRARY)

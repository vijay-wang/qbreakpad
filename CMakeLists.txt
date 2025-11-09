cmake_minimum_required(VERSION 3.14)

project(qbreakpad_prj LANGUAGES CXX ASM)

set(CMAKE_INCLUDE_CURRENT_DIR ON)
set(CMAKE_AUTOUIC ON)
set(CMAKE_AUTOMOC ON)
set(CMAKE_AUTORCC ON)
set(CMAKE_CXX_STANDARD 11)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

find_package(QT NAMES Qt6 Qt5 COMPONENTS Core Network REQUIRED)
find_package(Qt${QT_VERSION_MAJOR} COMPONENTS Core Network REQUIRED)

include_directories(third_party/breakpad/src)

set(SOURCES
    handler/QBreakpadHttpUploader.cpp
    handler/QBreakpadHandler.cpp
    third_party/breakpad/src/client/minidump_file_writer.cc
    third_party/breakpad/src/common/convert_UTF.cc
    third_party/breakpad/src/common/md5.cc
    third_party/breakpad/src/common/string_conversion.cc
    third_party/breakpad/src/client/linux/crash_generation/crash_generation_client.cc
    third_party/breakpad/src/client/linux/dump_writer_common/thread_info.cc
    third_party/breakpad/src/client/linux/dump_writer_common/ucontext_reader.cc
    third_party/breakpad/src/client/linux/handler/exception_handler.cc
    third_party/breakpad/src/client/linux/handler/minidump_descriptor.cc
    third_party/breakpad/src/client/linux/log/log.cc
    third_party/breakpad/src/client/linux/microdump_writer/microdump_writer.cc
    third_party/breakpad/src/client/linux/minidump_writer/linux_core_dumper.cc
    third_party/breakpad/src/client/linux/minidump_writer/linux_dumper.cc
    third_party/breakpad/src/client/linux/minidump_writer/linux_ptrace_dumper.cc
    third_party/breakpad/src/client/linux/minidump_writer/minidump_writer.cc
    third_party/breakpad/src/client/linux/minidump_writer/pe_file.cc
    third_party/breakpad/src/common/linux/elfutils.cc
    third_party/breakpad/src/common/linux/file_id.cc
    third_party/breakpad/src/common/linux/guid_creator.cc
    third_party/breakpad/src/common/linux/linux_libc_support.cc
    third_party/breakpad/src/common/linux/memory_mapped_file.cc
    third_party/breakpad/src/common/linux/safe_readlink.cc
    third_party/breakpad/src/common/linux/elf_core_dump.cc
    third_party/breakpad/src/common/linux/breakpad_getcontext.S
)

add_library(qbreakpad_static STATIC ${SOURCES})
set_target_properties(qbreakpad_static PROPERTIES OUTPUT_NAME "QBreakpad")
target_link_libraries(qbreakpad_static PRIVATE Qt${QT_VERSION_MAJOR}::Core Qt${QT_VERSION_MAJOR}::Network)

add_library(qbreakpad SHARED ${SOURCES} )
set_target_properties(qbreakpad PROPERTIES OUTPUT_NAME "QBreakpad")
target_link_libraries(qbreakpad PRIVATE Qt${QT_VERSION_MAJOR}::Core Qt${QT_VERSION_MAJOR}::Network)

target_compile_definitions(qbreakpad PRIVATE QBREAKPAD_PRJ_LIBRARY)

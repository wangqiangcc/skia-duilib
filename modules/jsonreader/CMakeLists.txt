# Copyright 2018 Google Inc.
#
# Use of this source code is governed by a BSD-style license that can be
# found in the LICENSE file.

# Skia JSON Reader Module CMakeLists.txt
# Converted from BUILD.gn

cmake_minimum_required(VERSION 3.10)

# jsonreader library
add_library(jsonreader STATIC)

# Source files
set(JSONREADER_SOURCES
    SkJSONReader.cpp
    SkJSONReader.h
)

target_sources(jsonreader PRIVATE ${JSONREADER_SOURCES})

# Include directories
target_include_directories(jsonreader
    PUBLIC
        $<BUILD_INTERFACE:${CMAKE_CURRENT_SOURCE_DIR}>
        $<INSTALL_INTERFACE:include>
)

# Link dependencies
target_link_libraries(jsonreader
    PUBLIC
        skia
)

# Compiler options
if(MSVC)
    target_compile_options(jsonreader PRIVATE /W0)
else()
    target_compile_options(jsonreader PRIVATE -w)
endif()

# Output directory (for nim_duilib build)
if(SKIA_NIM_DUILIB)
    set_target_properties(jsonreader PROPERTIES
        ARCHIVE_OUTPUT_DIRECTORY "${CMAKE_CURRENT_LIST_DIR}/../../../../../lib"
        ARCHIVE_OUTPUT_DIRECTORY_DEBUG "${CMAKE_CURRENT_LIST_DIR}/../../../../../lib/Debug"
        ARCHIVE_OUTPUT_DIRECTORY_RELEASE "${CMAKE_CURRENT_LIST_DIR}/../../../../../lib/Release"
    )
endif()

# Source groups for IDE
source_group("" FILES ${JSONREADER_SOURCES})

# Install
install(TARGETS jsonreader
    EXPORT skia-targets
    LIBRARY DESTINATION lib
    ARCHIVE DESTINATION lib
    RUNTIME DESTINATION bin
)

install(FILES SkJSONReader.h
    DESTINATION include
)
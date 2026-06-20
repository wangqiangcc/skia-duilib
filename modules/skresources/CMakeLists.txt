# Copyright 2019 Google LLC
#
# Use of this source code is governed by a BSD-style license that can be
# found in the LICENSE file.

# Skia SkResources Module CMakeLists.txt
# Converted from BUILD.gn

cmake_minimum_required(VERSION 3.10)

# skresources library
add_library(skresources STATIC)

# Public headers
set(SKRESOURCES_PUBLIC_HEADERS
    include/SkResources.h
)

# Source files
set(SKRESOURCES_SOURCES
    src/SkAnimCodecPlayer.cpp
    src/SkAnimCodecPlayer.h
    src/SkResources.cpp
)

target_sources(skresources PRIVATE ${SKRESOURCES_SOURCES})

# Include directories
target_include_directories(skresources
    PUBLIC
        $<BUILD_INTERFACE:${CMAKE_CURRENT_SOURCE_DIR}/include>
        $<INSTALL_INTERFACE:include>
    PRIVATE
        ${CMAKE_CURRENT_SOURCE_DIR}/src
)

# Link dependencies
target_link_libraries(skresources
    PUBLIC
        skia
)

# Compiler options
if(MSVC)
    target_compile_options(skresources PRIVATE /W0)
else()
    target_compile_options(skresources PRIVATE -w)
endif()

# Output directory (for duilib-x build)
if(SKIA_NIM_DUILIB)
    set_target_properties(skresources PROPERTIES
        ARCHIVE_OUTPUT_DIRECTORY "${CMAKE_CURRENT_LIST_DIR}/../../../../../lib"
        ARCHIVE_OUTPUT_DIRECTORY_DEBUG "${CMAKE_CURRENT_LIST_DIR}/../../../../../lib/Debug"
        ARCHIVE_OUTPUT_DIRECTORY_RELEASE "${CMAKE_CURRENT_LIST_DIR}/../../../../../lib/Release"
    )
endif()

# Source groups for IDE
source_group("include" FILES ${SKRESOURCES_PUBLIC_HEADERS})
source_group("src" REGULAR_EXPRESSION "src/[^/]+\\.(cpp|h)$")

# Install
install(TARGETS skresources
    EXPORT skia-targets
    LIBRARY DESTINATION lib
    ARCHIVE DESTINATION lib
    RUNTIME DESTINATION bin
)

install(FILES ${SKRESOURCES_PUBLIC_HEADERS}
    DESTINATION include/skresources
)

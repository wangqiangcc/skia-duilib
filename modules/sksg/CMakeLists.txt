# Copyright 2018 Google Inc.
#
# Use of this source code is governed by a BSD-style license that can be
# found in the LICENSE file.

# Skia SkSG (Scene Graph) Module CMakeLists.txt
# Converted from BUILD.gn

cmake_minimum_required(VERSION 3.10)

# SkSG library
add_library(sksg STATIC)

# Public headers
set(SKSG_PUBLIC_HEADERS
    include/SkSGClipEffect.h
    include/SkSGColorFilter.h
    include/SkSGDraw.h
    include/SkSGEffectNode.h
    include/SkSGGeometryEffect.h
    include/SkSGGeometryNode.h
    include/SkSGGradient.h
    include/SkSGGroup.h
    include/SkSGImage.h
    include/SkSGInvalidationController.h
    include/SkSGMaskEffect.h
    include/SkSGMerge.h
    include/SkSGNode.h
    include/SkSGOpacityEffect.h
    include/SkSGPaint.h
    include/SkSGPath.h
    include/SkSGPlane.h
    include/SkSGRect.h
    include/SkSGRenderEffect.h
    include/SkSGRenderNode.h
    include/SkSGScene.h
    include/SkSGText.h
    include/SkSGTransform.h
)

# Source files
set(SKSG_SOURCES
    src/SkSGClipEffect.cpp
    src/SkSGColorFilter.cpp
    src/SkSGDraw.cpp
    src/SkSGEffectNode.cpp
    src/SkSGGeometryEffect.cpp
    src/SkSGGeometryNode.cpp
    src/SkSGGradient.cpp
    src/SkSGGroup.cpp
    src/SkSGImage.cpp
    src/SkSGInvalidationController.cpp
    src/SkSGMaskEffect.cpp
    src/SkSGMerge.cpp
    src/SkSGNode.cpp
    src/SkSGNodePriv.h
    src/SkSGOpacityEffect.cpp
    src/SkSGPaint.cpp
    src/SkSGPath.cpp
    src/SkSGPlane.cpp
    src/SkSGRect.cpp
    src/SkSGRenderEffect.cpp
    src/SkSGRenderNode.cpp
    src/SkSGScene.cpp
    src/SkSGText.cpp
    src/SkSGTransform.cpp
    src/SkSGTransformPriv.h
)

target_sources(sksg PRIVATE ${SKSG_SOURCES})

# Include directories
target_include_directories(sksg
    PUBLIC
        $<BUILD_INTERFACE:${CMAKE_CURRENT_SOURCE_DIR}/include>
        $<INSTALL_INTERFACE:include>
    PRIVATE
        ${CMAKE_CURRENT_SOURCE_DIR}/src
)

# Link dependencies
target_link_libraries(sksg
    PUBLIC
        skia
)

# Compiler options
if(MSVC)
    target_compile_options(sksg PRIVATE /W0)
else()
    target_compile_options(sksg PRIVATE -w)
endif()

# Output directory (for nim_duilib build)
if(SKIA_NIM_DUILIB)
    set_target_properties(sksg PROPERTIES
        ARCHIVE_OUTPUT_DIRECTORY "${CMAKE_CURRENT_LIST_DIR}/../../../../../lib"
        ARCHIVE_OUTPUT_DIRECTORY_DEBUG "${CMAKE_CURRENT_LIST_DIR}/../../../../../lib/Debug"
        ARCHIVE_OUTPUT_DIRECTORY_RELEASE "${CMAKE_CURRENT_LIST_DIR}/../../../../../lib/Release"
    )
endif()

# Source groups for IDE
source_group("include" FILES ${SKSG_PUBLIC_HEADERS})
source_group("src" REGULAR_EXPRESSION "src/[^/]+\\.(cpp|h)$")

# Tests (optional)
option(SKIA_BUILD_SKSG_TESTS "Build sksg tests" OFF)
if(SKIA_BUILD_SKSG_TESTS)
    add_executable(sksg_tests)
    
    target_sources(sksg_tests PRIVATE
        tests/SGTest.cpp
    )
    
    target_link_libraries(sksg_tests
        PRIVATE
            sksg
            skia
    )
endif()

# Slides (optional, for demos)
option(SKIA_BUILD_SKSG_SLIDES "Build sksg slides" OFF)
if(SKIA_BUILD_SKSG_SLIDES)
    add_library(sksg_slides STATIC)
    
    target_sources(sksg_slides PRIVATE
        slides/SVGPongSlide.cpp
    )
    
    target_link_libraries(sksg_slides
        PUBLIC
            sksg
            skia
    )
endif()

# Install
install(TARGETS sksg
    EXPORT skia-targets
    LIBRARY DESTINATION lib
    ARCHIVE DESTINATION lib
    RUNTIME DESTINATION bin
)

install(FILES ${SKSG_PUBLIC_HEADERS}
    DESTINATION include/sksg
)

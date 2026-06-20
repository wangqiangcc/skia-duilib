# Copyright 2018 Google Inc.
#
# Use of this source code is governed by a BSD-style license that can be
# found in the LICENSE file.

# Skia Skottie Module CMakeLists.txt
# Converted from BUILD.gn

cmake_minimum_required(VERSION 3.10)

# Skottie library
add_library(skottie STATIC)

# Public headers
set(SKOTTIE_PUBLIC_HEADERS
    include/ExternalLayer.h
    include/Skottie.h
    include/SkottieProperty.h
    include/SlotManager.h
    include/TextShaper.h
)

# Source files
set(SKOTTIE_SOURCES
    src/Adapter.h
    src/BlendModes.cpp
    src/Camera.cpp
    src/Camera.h
    src/Composition.cpp
    src/Composition.h
    src/Layer.cpp
    src/Layer.h
    src/Path.cpp
    src/Skottie.cpp
    src/SkottieJson.cpp
    src/SkottieJson.h
    src/SkottiePriv.h
    src/SkottieProperty.cpp
    src/SkottieValue.h
    src/SlotManager.cpp
    src/Transform.cpp
    src/Transform.h
    src/animator/Animator.cpp
    src/animator/Animator.h
    src/animator/KeyframeAnimator.cpp
    src/animator/KeyframeAnimator.h
    src/animator/ScalarKeyframeAnimator.cpp
    src/animator/ShapeKeyframeAnimator.cpp
    src/animator/TextKeyframeAnimator.cpp
    src/animator/Vec2KeyframeAnimator.cpp
    src/animator/VectorKeyframeAnimator.cpp
    src/animator/VectorKeyframeAnimator.h
    src/effects/BlackAndWhiteEffect.cpp
    src/effects/BrightnessContrastEffect.cpp
    src/effects/BulgeEffect.cpp
    src/effects/CCTonerEffect.cpp
    src/effects/CornerPinEffect.cpp
    src/effects/DirectionalBlur.cpp
    src/effects/DisplacementMapEffect.cpp
    src/effects/DropShadowEffect.cpp
    src/effects/Effects.cpp
    src/effects/Effects.h
    src/effects/FillEffect.cpp
    src/effects/FractalNoiseEffect.cpp
    src/effects/GaussianBlurEffect.cpp
    src/effects/GlowStyles.cpp
    src/effects/GradientEffect.cpp
    src/effects/HueSaturationEffect.cpp
    src/effects/InvertEffect.cpp
    src/effects/LevelsEffect.cpp
    src/effects/LinearWipeEffect.cpp
    src/effects/MotionTileEffect.cpp
    src/effects/RadialWipeEffect.cpp
    src/effects/ShadowStyles.cpp
    src/effects/SharpenEffect.cpp
    src/effects/ShiftChannelsEffect.cpp
    src/effects/SkSLEffect.cpp
    src/effects/SphereEffect.cpp
    src/effects/ThresholdEffect.cpp
    src/effects/TintEffect.cpp
    src/effects/TransformEffect.cpp
    src/effects/TritoneEffect.cpp
    src/effects/VenetianBlindsEffect.cpp
    src/layers/AudioLayer.cpp
    src/layers/FootageLayer.cpp
    src/layers/NullLayer.cpp
    src/layers/PrecompLayer.cpp
    src/layers/SolidLayer.cpp
    src/layers/TextLayer.cpp
    src/layers/shapelayer/Ellipse.cpp
    src/layers/shapelayer/FillStroke.cpp
    src/layers/shapelayer/Gradient.cpp
    src/layers/shapelayer/MergePaths.cpp
    src/layers/shapelayer/OffsetPaths.cpp
    src/layers/shapelayer/Polystar.cpp
    src/layers/shapelayer/PuckerBloat.cpp
    src/layers/shapelayer/Rectangle.cpp
    src/layers/shapelayer/Repeater.cpp
    src/layers/shapelayer/RoundCorners.cpp
    src/layers/shapelayer/ShapeLayer.cpp
    src/layers/shapelayer/ShapeLayer.h
    src/layers/shapelayer/TrimPaths.cpp
    src/text/Font.cpp
    src/text/Font.h
    src/text/RangeSelector.cpp
    src/text/RangeSelector.h
    src/text/TextAdapter.cpp
    src/text/TextAdapter.h
    src/text/TextAnimator.cpp
    src/text/TextAnimator.h
    src/text/TextShaper.cpp
    src/text/TextValue.cpp
    src/text/TextValue.h
    src/text/Unicode.cpp
)

target_sources(skottie PRIVATE ${SKOTTIE_SOURCES})

# Include directories
target_include_directories(skottie
    PUBLIC
        $<BUILD_INTERFACE:${CMAKE_CURRENT_SOURCE_DIR}/include>
        $<INSTALL_INTERFACE:include>
    PRIVATE
        ${CMAKE_CURRENT_SOURCE_DIR}/src
)

# Compile definitions
target_compile_definitions(skottie
    PUBLIC
        SK_ENABLE_SKOTTIE
        SK_ENABLE_SKOTTIE_SKSLEFFECT
)

# Link dependencies
target_link_libraries(skottie
    PUBLIC
        skia
        jsonreader
        skresources
        sksg
        skshaper
        skunicode
)

# Compiler options
if(MSVC)
    target_compile_options(skottie PRIVATE /W0)
else()
    target_compile_options(skottie PRIVATE -w)
endif()

# Output directory (for nim_duilib build)
if(SKIA_NIM_DUILIB)
    set_target_properties(skottie PROPERTIES
        ARCHIVE_OUTPUT_DIRECTORY "${CMAKE_CURRENT_LIST_DIR}/../../../../../lib"
        ARCHIVE_OUTPUT_DIRECTORY_DEBUG "${CMAKE_CURRENT_LIST_DIR}/../../../../../lib/Debug"
        ARCHIVE_OUTPUT_DIRECTORY_RELEASE "${CMAKE_CURRENT_LIST_DIR}/../../../../../lib/Release"
    )
endif()

# Source groups for IDE
source_group("include" FILES ${SKOTTIE_PUBLIC_HEADERS})
source_group("src" REGULAR_EXPRESSION "src/[^/]+\\.(cpp|h)$")
source_group("src/animator" REGULAR_EXPRESSION "src/animator/[^/]+\\.(cpp|h)$")
source_group("src/effects" REGULAR_EXPRESSION "src/effects/[^/]+\\.(cpp|h)$")
source_group("src/layers" REGULAR_EXPRESSION "src/layers/[^/]+\\.(cpp|h)$")
source_group("src/layers/shapelayer" REGULAR_EXPRESSION "src/layers/shapelayer/[^/]+\\.(cpp|h)$")
source_group("src/text" REGULAR_EXPRESSION "src/text/[^/]+\\.(cpp|h)$")

# Utils library (optional, for tools/tests)
option(SKIA_BUILD_SKOTTIE_UTILS "Build skottie utils" OFF)
if(SKIA_BUILD_SKOTTIE_UTILS)
    add_library(skottie_utils STATIC)
    
    target_sources(skottie_utils PRIVATE
        utils/SkottieUtils.cpp
        utils/TextEditor.cpp
        utils/TextPreshape.cpp
    )
    
    target_include_directories(skottie_utils
        PUBLIC
            $<BUILD_INTERFACE:${CMAKE_CURRENT_SOURCE_DIR}/utils>
    )
    
    target_link_libraries(skottie_utils
        PUBLIC
            skottie
            skia
    )
endif()

# Tests (optional)
option(SKIA_BUILD_SKOTTIE_TESTS "Build skottie tests" OFF)
if(SKIA_BUILD_SKOTTIE_TESTS)
    add_executable(skottie_tests)
    
    target_sources(skottie_tests PRIVATE
        src/SkottieTest.cpp
        tests/AudioLayer.cpp
        tests/Expression.cpp
        tests/Image.cpp
        tests/Keyframe.cpp
        tests/PropertyObserver.cpp
        tests/Shaper.cpp
        tests/Text.cpp
    )
    
    target_link_libraries(skottie_tests
        PRIVATE
            skottie
            skia
            skshaper
            skunicode
    )
endif()

# Fuzz tests (optional)
option(SKIA_BUILD_SKOTTIE_FUZZ "Build skottie fuzz tests" OFF)
if(SKIA_BUILD_SKOTTIE_FUZZ)
    add_executable(skottie_fuzz)
    
    target_sources(skottie_fuzz PRIVATE
        fuzz/FuzzSkottieJSON.cpp
    )
    
    target_include_directories(skottie_fuzz PRIVATE
        ${CMAKE_CURRENT_SOURCE_DIR}/../../tools
        ${CMAKE_CURRENT_SOURCE_DIR}/../../tools/flags
        ${CMAKE_CURRENT_SOURCE_DIR}/../../tools/fonts
    )
    
    target_link_libraries(skottie_fuzz
        PRIVATE
            skottie
            skia
    )
endif()

# Install
install(TARGETS skottie
    EXPORT skia-targets
    LIBRARY DESTINATION lib
    ARCHIVE DESTINATION lib
    RUNTIME DESTINATION bin
)

install(FILES ${SKOTTIE_PUBLIC_HEADERS}
    DESTINATION include/skottie
)

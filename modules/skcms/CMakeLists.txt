# Copyright 2018 Google Inc.
#
# Use of this source code is governed by a BSD-style license that can be
# found in the LICENSE file.

# Skia skcms Module CMakeLists.txt

cmake_minimum_required(VERSION 3.10)

add_library(skcms STATIC)

target_sources(skcms PRIVATE
    skcms.cc
    src/skcms_TransformBaseline.cc
    src/skcms_TransformHsw.cc
    src/skcms_TransformSkx.cc
)

target_include_directories(skcms PUBLIC
    ${CMAKE_CURRENT_SOURCE_DIR}
)

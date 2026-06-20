cmake_minimum_required(VERSION 3.14)

add_library(skunicode STATIC
    src/SkUnicode.cpp
    src/SkUnicode_hardcoded.cpp
)

target_include_directories(skunicode PUBLIC include)
target_compile_definitions(skunicode 
    PUBLIC SK_UNICODE_AVAILABLE
    PRIVATE SKUNICODE_IMPLEMENTATION=1
)

target_link_libraries(skunicode PUBLIC skia)

if(SKIA_NIM_DUILIB)
    set_target_properties(skunicode PROPERTIES
        ARCHIVE_OUTPUT_DIRECTORY "${CMAKE_CURRENT_LIST_DIR}/../../../../../lib"
        ARCHIVE_OUTPUT_DIRECTORY_DEBUG "${CMAKE_CURRENT_LIST_DIR}/../../../../../lib/Debug"
        ARCHIVE_OUTPUT_DIRECTORY_RELEASE "${CMAKE_CURRENT_LIST_DIR}/../../../../../lib/Release"
    )
endif()

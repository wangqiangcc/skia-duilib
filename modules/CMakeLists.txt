project(skia-modules LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

add_compile_options("$<$<C_COMPILER_ID:MSVC>:/utf-8>")
add_compile_options("$<$<CXX_COMPILER_ID:MSVC>:/utf-8>")

add_definitions(-DUNICODE -D_UNICODE)

add_subdirectory(jsonreader)
add_subdirectory(skottie)
add_subdirectory(skresources)
add_subdirectory(skcms)
add_subdirectory(sksg)
add_subdirectory(skshaper)
add_subdirectory(skunicode)
add_subdirectory(svg)
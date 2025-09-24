cmake_minimum_required(VERSION 3.28)
set(CMAKE_C_STANDARD 99)
set(CMAKE_C_STANDARD_REQUIRED ON)
project(minaudio_test)

include(FetchContent)

FetchContent_Declare(
  miniaudio
  GIT_REPOSITORY https://github.com/mackron/miniaudio.git
  GIT_TAG        0.11.23
)
FetchContent_MakeAvailable(miniaudio)
if(NOT miniaudio_POPULATED)
  message(FATAL_ERROR "Failed to fetch miniaudio")
endif()

set(CMAKE_RUNTIME_OUTPUT_DIRECTORY ${CMAKE_BINARY_DIR}/bin)

add_library(simple_playback_sine STATIC simple_playback_sine.c)
target_include_directories(simple_playback_sine PUBLIC ${miniaudio_SOURCE_DIR})
target_link_libraries(simple_playback_sine PUBLIC miniaudio)


add_executable(index main.c)
target_link_libraries(index PUBLIC simple_playback_sine)

if(EMSCRIPTEN)
  set(CMAKE_EXECUTABLE_SUFFIX ".html")
  set(EMSCRIPTEN_FLAGS
    "-sEXPORTED_RUNTIME_METHODS=['ccall','cwrap']"
  )
  target_compile_options(index PUBLIC ${EMSCRIPTEN_FLAGS})
  target_link_options(index PUBLIC ${EMSCRIPTEN_FLAGS})
endif()

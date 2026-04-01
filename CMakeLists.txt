cmake_minimum_required(VERSION 3.20)

# When included via add_subdirectory(), this project() call is subordinate
# to the parent. When built standalone, it acts as the top-level project.
project(EventOS C)

# ---------------------------------------------------------------------------
# EventOS library target
# ---------------------------------------------------------------------------
# Collect all OS kernel sources. HAL and platform sources are intentionally
# excluded — those are project-specific and provided by the parent project.
file(GLOB_RECURSE EVENTOS_SOURCES "${CMAKE_CURRENT_SOURCE_DIR}/app/source/os/*.c")

add_library(eventos STATIC ${EVENTOS_SOURCES})

# Public include path — consumers get app/include automatically
target_include_directories(eventos PUBLIC
    ${CMAKE_CURRENT_SOURCE_DIR}/app/include
)

# Private includes — internal headers the OS needs but consumers don't
target_include_directories(eventos PRIVATE
    ${CMAKE_CURRENT_SOURCE_DIR}/app/include/os
)

# C standard
target_compile_features(eventos PUBLIC c_std_11)

cmake_minimum_required(VERSION 4.0)
project(SpyHunter)

set(CMAKE_CXX_STANDARD 23)

include(FetchContent)

function(include_dependency libName gitURL gitTag)
    FetchContent_Declare(${libName}
            GIT_REPOSITORY ${gitURL}
            GIT_TAG        ${gitTag}
            GIT_SHALLOW    TRUE
            GIT_PROGRESS   TRUE
    )
    FetchContent_MakeAvailable(${libName})
endfunction()

find_package(SDL3 QUIET)
if (NOT SDL3_FOUND)
    message(STATUS "Getting SDL3 from Github")
    include_dependency(SDL3 https://github.com/libsdl-org/SDL.git release-3.2.24)
else()
    message(STATUS "Using local SDL3")
endif()

add_executable(SpyHunter main.cpp)

target_include_directories(SpyHunter PUBLIC ${SDL3_INCLUDE_DIRS})

target_compile_definitions(SpyHunter PRIVATE SDL_MAIN_USE_CALLBACKS)

target_link_libraries(SpyHunter PRIVATE SDL3::SDL3)

if (WIN32)
    add_custom_command(
            TARGET SpyHunter POST_BUILD
            COMMAND "${CMAKE_COMMAND}" -E copy_if_different "$<TARGET_FILE:SDL3::SDL3>" "$<TARGET_FILE_DIR:SpyHunter>"
            VERBATIM
    )
endif()
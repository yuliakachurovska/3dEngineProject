cmake_minimum_required(VERSION 3.30)
project(MyMiniEngine)

set(CMAKE_CXX_STANDARD 17)

add_subdirectory(external)

add_executable(MyMiniEngine main.cpp)

include_directories(
        ${CMAKE_SOURCE_DIR}/external/glfw/include
        ${CMAKE_SOURCE_DIR}/external/glad/include
        ${CMAKE_SOURCE_DIR}/external/glm
        ${CMAKE_SOURCE_DIR}/external/assimp-6.0.1/include
        ${CMAKE_SOURCE_DIR}/cmake-build-debug/external/assimp-6.0.1/include
)

target_link_libraries(MyMiniEngine
        glfw
        glad
        glm
        assimp
)

add_custom_command(
        TARGET MyMiniEngine POST_BUILD
        COMMAND ${CMAKE_COMMAND} -E copy_directory
        ${CMAKE_SOURCE_DIR}/models
        $<TARGET_FILE_DIR:MyMiniEngine>/models
)
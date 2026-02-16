cmake_minimum_required(VERSION 3.21)

project(ImageProcessing LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

find_package(OpenCV REQUIRED)

add_executable(image_app src/main.cpp)

# Collect all cpp files under src/
file(GLOB_RECURSE IMAGE_APP_SOURCES
    CONFIGURE_DEPENDS
    ${CMAKE_CURRENT_SOURCE_DIR}/src/**/*.cpp
)

target_sources(image_app PRIVATE ${IMAGE_APP_SOURCES})

target_include_directories(image_app PRIVATE
    ${CMAKE_CURRENT_SOURCE_DIR}/src
    ${CMAKE_CURRENT_SOURCE_DIR}/external
)

target_link_libraries(image_app PRIVATE
    opencv_core
    opencv_highgui
    opencv_imgcodecs
)

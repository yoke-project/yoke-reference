# The reference Qt panel: a managed interface built against the published C++ family, found by
# find_package as any consumer finds it, and Qt's widgets.
cmake_minimum_required(VERSION 3.25)
project(panel LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_AUTOMOC OFF)

# 0.6 left out the administrative contract, which the panel never used, 0.7 gave the plugin library the
# shared ring, 0.8 added a Plugin template, 0.9 gave a stream a socket with a length and a client the ring
# to read, 0.10 added a QML binding beside the library, 0.11 waited on the ring's wake word with no bound,
# 0.12 let a unit use another, and 0.13 gave an event the line its producer wrote; what the panel calls of the
# interface library is the same in the nine. The family's version file accepts one minor version alone, so
# the nine are checked here.
find_package(yoke-sdk-cpp REQUIRED)
if(yoke-sdk-cpp_VERSION VERSION_LESS 0.5 OR NOT yoke-sdk-cpp_VERSION VERSION_LESS 0.14)
    message(FATAL_ERROR "the panel builds against yoke-sdk-cpp 0.5 to 0.13, and found ${yoke-sdk-cpp_VERSION}")
endif()
find_package(Qt6 REQUIRED COMPONENTS Widgets)

add_library(panel-lib STATIC src/picture.cpp src/window.cpp)
target_include_directories(panel-lib PUBLIC src)
target_link_libraries(panel-lib PUBLIC yoke::yoke-cpp Qt6::Widgets)
target_compile_options(panel-lib PRIVATE -Wall -Wextra -Werror)

add_executable(panel src/main.cpp)
target_link_libraries(panel PRIVATE panel-lib)
target_compile_options(panel PRIVATE -Wall -Wextra -Werror)

add_executable(panel_test tests/panel_test.cpp)
target_compile_definitions(panel_test PRIVATE SOURCE_DIR="${CMAKE_CURRENT_SOURCE_DIR}")
target_link_libraries(panel_test PRIVATE panel-lib)
target_compile_options(panel_test PRIVATE -Wall -Wextra -Werror)

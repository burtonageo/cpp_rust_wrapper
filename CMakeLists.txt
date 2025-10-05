cmake_minimum_required(VERSION 4.1.0)
project(rust_lib_c C)

set(RUST_LIB_CARGO_PROFILE "debug"
    CACHE STRING "Cargo profile used to build inner_lib rust library with")

add_custom_target(rust_lib
    DEPENDS
        ${CMAKE_CURRENT_SOURCE_DIR}/Cargo.toml
        ${CMAKE_CURRENT_SOURCE_DIR}/src/lib.rs)

target_sources(rust_lib
    PRIVATE
        ${CMAKE_CURRENT_SOURCE_DIR}/Cargo.toml 
        ${CMAKE_CURRENT_SOURCE_DIR}/src/lib.rs
        ${CMAKE_CURRENT_SOURCE_DIR}/include/rust_lib/rust_lib.h)

if(MSVC)
    set(INNER_LIB_LIBRARY_NAME rust_lib.lib)
else()
    set(INNER_LIB_LIBRARY_NAME librust_lib.a)
endif()

find_program(CARGO cargo)
if(NOT CARGO)
    message(FATAL_ERROR "Cargo not found - please ensure that you have a valid rust installation")
endif()

add_library(${PROJECT_NAME} INTERFACE)

if(CMAKE_BUILD_TYPE)
    string(TOLOWER ${CMAKE_BUILD_TYPE} CMAKE_BUILD_TYPE)
endif()
if(RUST_LIB_CARGO_PROFILE)
    string(TOLOWER ${RUST_LIB_CARGO_PROFILE} RUST_LIB_CARGO_PROFILE)
endif()
if(DEBUG_CONFIGURATIONS)
    list(TRANSFORM DEBUG_CONFIGURATIONS TOLOWER)
endif()

if((RUST_LIB_CARGO_PROFILE) AND NOT ((${RUST_LIB_CARGO_PROFILE} STREQUAL "debug") OR (${RUST_LIB_CARGO_PROFILE} STREQUAL "release")))
    set(LIBRARY_PATH ${CMAKE_BINARY_DIR}/rust_lib/target/${RUST_LIB_CARGO_PROFILE}/${INNER_LIB_LIBRARY_NAME})
    set(CARGO_COMMAND ${CARGO} build --target-dir ${CMAKE_BINARY_DIR}/rust_lib/target --profile ${RUST_LIB_CARGO_PROFILE})
elseif((NOT CMAKE_BUILD_TYPE IN_LIST DEBUG_CONFIGURATIONS) OR (${RUST_LIB_CARGO_PROFILE} STREQUAL "release"))
    set(LIBRARY_PATH ${CMAKE_BINARY_DIR}/rust_lib/target/release/${INNER_LIB_LIBRARY_NAME})
    set(CARGO_COMMAND ${CARGO} build --target-dir ${CMAKE_BINARY_DIR}/rust_lib/target --release)
else()
    set(LIBRARY_PATH ${CMAKE_BINARY_DIR}/rust_lib/target/debug/${INNER_LIB_LIBRARY_NAME})
    set(CARGO_COMMAND ${CARGO} build --target-dir ${CMAKE_BINARY_DIR}/rust_lib/target)
endif()

add_custom_command(
    TARGET
        rust_lib
    POST_BUILD
    COMMAND
        ${CARGO_COMMAND}
    BYPRODUCTS
        ${LIBRARY_PATH}
    WORKING_DIRECTORY
        ${CMAKE_CURRENT_SOURCE_DIR})

target_link_libraries(${PROJECT_NAME}
    INTERFACE
        ${LIBRARY_PATH})

add_dependencies(${PROJECT_NAME} rust_lib)

target_include_directories(${PROJECT_NAME}
    INTERFACE
        ${CMAKE_CURRENT_SOURCE_DIR}/include)

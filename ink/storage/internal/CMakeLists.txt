# ------------------------------------------------------------------------------
#  ink_native/ink/storage/internal/CMakeLists.txt
#  等价于 ink/storage/internal/BUILD.bazel
# ------------------------------------------------------------------------------
cmake_minimum_required(VERSION 3.20)
project(ink_storage_internal LANGUAGES CXX)
set(CMAKE_CXX_STANDARD 20)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

## easing_function
add_library(ink_storage_internal_easing_function STATIC
        easing_function.cc easing_function.h
)
target_link_libraries(ink_storage_internal_easing_function
        PUBLIC
        ink::brush::easing_function
        ink::geometry::point
        ink::storage::proto::brush_family_cc_proto
        absl::status
        absl::status_macros
        absl::statusor
        absl::strings
)
add_library(ink::storage::internal::easing_function ALIAS ink_storage_internal_easing_function)
target_include_directories(ink_storage_internal_easing_function
        PUBLIC
        "$<BUILD_INTERFACE:${CMAKE_CURRENT_SOURCE_DIR}/../..>"
)

## color_function
add_library(ink_storage_internal_color_function STATIC
        color_function.cc color_function.h
)
target_link_libraries(ink_storage_internal_color_function
        PUBLIC
        ink::brush::color_function
        ink::geometry::angle
        ink::storage::color
        ink::storage::proto::brush_family_cc_proto
        absl::status
        absl::status_macros
        absl::statusor
)
add_library(ink::storage::internal::color_function ALIAS ink_storage_internal_color_function)
target_include_directories(ink_storage_internal_color_function
        PUBLIC
        "$<BUILD_INTERFACE:${CMAKE_CURRENT_SOURCE_DIR}/../..>"
)

## brush_paint
add_library(ink_storage_internal_brush_paint STATIC
        brush_paint.cc brush_paint.h
)
target_link_libraries(ink_storage_internal_brush_paint
        PUBLIC
        ink::storage::internal::color_function
        ink::brush::brush_paint
        ink::brush::color_function
        ink::brush::version
        ink::geometry::angle
        ink::storage::proto::brush_family_cc_proto
        absl::function_ref
        absl::status
        absl::status_macros
        absl::statusor
        absl::strings
        absl::time
)
add_library(ink::storage::internal::brush_paint ALIAS ink_storage_internal_brush_paint)
target_include_directories(ink_storage_internal_brush_paint
        PUBLIC
        "$<BUILD_INTERFACE:${CMAKE_CURRENT_SOURCE_DIR}/../..>"
)

## brush_behavior
add_library(ink_storage_internal_brush_behavior STATIC
        brush_behavior.cc brush_behavior.h
)
target_link_libraries(ink_storage_internal_brush_behavior
        PUBLIC
        ink::storage::internal::easing_function
        ink::brush::brush_behavior
        ink::brush::easing_function
        ink::storage::proto::brush_family_cc_proto
        ink::storage::proto::stroke_input_batch_cc_proto
        absl::status
        absl::status_macros
        absl::statusor
        absl::strings
)
add_library(ink::storage::internal::brush_behavior ALIAS ink_storage_internal_brush_behavior)
target_include_directories(ink_storage_internal_brush_behavior
        PUBLIC
        "$<BUILD_INTERFACE:${CMAKE_CURRENT_SOURCE_DIR}/../..>"
)

cmake_minimum_required(VERSION 3.21)
project(text_map_vk LANGUAGES CXX)

find_package(mxvk 0.36 CONFIG REQUIRED)
find_package(MXWrite CONFIG REQUIRED)

# Some MXVK package configs omit dependencies for optional features.
get_target_property(mxvk_features mxvk::mxvk INTERFACE_COMPILE_DEFINITIONS)
if("MXVK_WITH_MIXER" IN_LIST mxvk_features)
    find_package(SDL3_mixer CONFIG REQUIRED)
endif()
if("MXVK_WITH_JPEG" IN_LIST mxvk_features AND NOT TARGET JPEG::JPEG)
    find_package(JPEG REQUIRED)
endif()
if("MXVK_CUDA" IN_LIST mxvk_features)
    find_package(CUDAToolkit REQUIRED)
    # Some OpenCV builds use the CUDAToolkit namespace for these targets.
    foreach(cuda_library IN ITEMS cudart cuda_driver)
        if(NOT TARGET CUDAToolkit::${cuda_library})
            add_library(CUDAToolkit::${cuda_library} ALIAS CUDA::${cuda_library})
        endif()
    endforeach()
endif()
if(("MXVK_WITH_CV" IN_LIST mxvk_features OR "MXVK_CUDA" IN_LIST mxvk_features) AND NOT TARGET opencv_core)
    find_package(OpenCV CONFIG REQUIRED)
endif()

add_executable(text_map
    main.cpp
)
target_compile_features(text_map PRIVATE cxx_std_20)
set_target_properties(text_map PROPERTIES CXX_EXTENSIONS OFF)
target_link_libraries(text_map PRIVATE mxvk::mxvk MXWrite::mxwrite)

find_program(GLSLC_EXECUTABLE glslc
    HINTS "$ENV{VULKAN_SDK}/Bin" "$ENV{VULKAN_SDK}/bin"
)
if(NOT GLSLC_EXECUTABLE)
    message(FATAL_ERROR "glslc not found. Please install Vulkan SDK shader tools.")
endif()

# Match the shared shaders to the installed library. The second prefix hint
# handles CMake package directories below an architecture-specific lib directory.
find_path(MXVK_SHADER_DIR NAMES sprite.vert.spv
    HINTS "${mxvk_DIR}/../../.." "${mxvk_DIR}/../../../.."
    PATH_SUFFIXES share/mxvk/shaders
    NO_DEFAULT_PATH
    NO_CACHE
)
if(NOT MXVK_SHADER_DIR)
    message(FATAL_ERROR "MXVK shaders not found. Set MXVK_SHADER_DIR to the installed MXVK shader directory.")
endif()

set(text_map_SHADER_SOURCE_DIR ${CMAKE_CURRENT_SOURCE_DIR}/shaders)
set(text_map_SHADER_OUTPUT_DIR ${CMAKE_CURRENT_BINARY_DIR}/shaders)

set(text_map_VERTEX_SHADER ${text_map_SHADER_SOURCE_DIR}/vertex.vert)
set(text_map_FRAGMENT_SHADER ${text_map_SHADER_SOURCE_DIR}/fragment.frag)
set(text_map_VERTEX_SPV ${text_map_SHADER_OUTPUT_DIR}/text_map.vert.spv)
set(text_map_FRAGMENT_SPV ${text_map_SHADER_OUTPUT_DIR}/text_map.frag.spv)

add_custom_command(
    OUTPUT ${text_map_VERTEX_SPV}
    COMMAND ${CMAKE_COMMAND} -E make_directory ${text_map_SHADER_OUTPUT_DIR}
    COMMAND ${GLSLC_EXECUTABLE} ${text_map_VERTEX_SHADER} -o ${text_map_VERTEX_SPV}
    DEPENDS ${text_map_VERTEX_SHADER}
    COMMENT "Compiling text_map vertex shader"
    VERBATIM
)

add_custom_command(
    OUTPUT ${text_map_FRAGMENT_SPV}
    COMMAND ${CMAKE_COMMAND} -E make_directory ${text_map_SHADER_OUTPUT_DIR}
    COMMAND ${GLSLC_EXECUTABLE} ${text_map_FRAGMENT_SHADER} -o ${text_map_FRAGMENT_SPV}
    DEPENDS ${text_map_FRAGMENT_SHADER}
    COMMENT "Compiling text_map fragment shader"
    VERBATIM
)

set(text_map_DATA_DIR "$<TARGET_FILE_DIR:text_map>/data")

add_custom_target(text_map_runtime_data
    COMMAND ${CMAKE_COMMAND} -E make_directory "${text_map_DATA_DIR}"
    COMMAND ${CMAKE_COMMAND} -E copy_if_different
        "${CMAKE_CURRENT_SOURCE_DIR}/data/font.ttf"
        "${CMAKE_CURRENT_SOURCE_DIR}/data/intro.png"
        "${MXVK_SHADER_DIR}/sprite.vert.spv"
        "${MXVK_SHADER_DIR}/sprite.frag.spv"
        "${MXVK_SHADER_DIR}/text.vert.spv"
        "${MXVK_SHADER_DIR}/text.frag.spv"
        "${text_map_VERTEX_SPV}"
        "${text_map_FRAGMENT_SPV}"
        "${text_map_DATA_DIR}"
    DEPENDS
        ${text_map_VERTEX_SPV}
        ${text_map_FRAGMENT_SPV}
    COMMENT "Copying text_map assets to runtime output directory"
    VERBATIM
)

add_dependencies(text_map text_map_runtime_data)
target_compile_definitions(text_map PRIVATE
    text_map_ASSET_DIR="$<TARGET_FILE_DIR:text_map>"
)

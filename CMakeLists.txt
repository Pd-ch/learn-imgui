cmake_minimum_required(VERSION 3.21)

project(imgui_glfw_vulkan)

# 使用全局变量
set(CMAKE_CXX_STANDARD 26)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_CXX_EXTENSIONS OFF)
set(CMAKE_EXPORT_COMPILE_COMMANDS ON)

# 寻找 GLFW
find_package(glfw3 REQUIRED)

# 寻找 Vulkan
find_package(Vulkan REQUIRED)

# ImGui 源文件
set(IMGUI_SOURCES
    third_party/imgui/imgui.cpp
    third_party/imgui/imgui_demo.cpp
    third_party/imgui/imgui_draw.cpp
    third_party/imgui/imgui_tables.cpp
    third_party/imgui/imgui_widgets.cpp
    third_party/imgui/backends/imgui_impl_glfw.cpp
    third_party/imgui/backends/imgui_impl_vulkan.cpp
)

# 编译 ImGui 库
add_library(imgui STATIC ${IMGUI_SOURCES})
target_include_directories(imgui
    PUBLIC
        third_party/imgui
        third_party/imgui/backends
)
target_link_libraries(imgui
    PUBLIC
        glfw
        Vulkan::Vulkan
)

# 主程序
add_executable(main main.cpp)
target_link_libraries(main
    PRIVATE
        imgui
        glfw
        Vulkan::Vulkan
)
target_include_directories(main
    PRIVATE
        third_party/imgui
        third_party/imgui/backends
)

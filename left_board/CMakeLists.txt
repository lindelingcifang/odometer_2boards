cmake_minimum_required(VERSION 3.22)

# 1. 交叉编译必备设置 (必须在 project 之前)
set(CMAKE_SYSTEM_NAME Generic)
set(CMAKE_SYSTEM_PROCESSOR arm)

# 告诉 CMake 编译器没问题，不用自己瞎测 (防止报错)
set(CMAKE_TRY_COMPILE_TARGET_TYPE "STATIC_LIBRARY")
set(CMAKE_C_COMPILER_WORKS 1)
set(CMAKE_CXX_COMPILER_WORKS 1)
set(CMAKE_ASM_COMPILER_WORKS 1)

# 指定编译器路径 (如果不在环境变量里，请写绝对路径)
set(CMAKE_C_COMPILER arm-none-eabi-gcc)
set(CMAKE_CXX_COMPILER arm-none-eabi-g++)
set(CMAKE_ASM_COMPILER arm-none-eabi-gcc)

# --- 核心：引入你原本工程的工具链配置 ---
include("cmake/gcc-arm-none-eabi.cmake")


# 2. 项目声明
project(CM4_stm32 LANGUAGES C CXX ASM)

# 3. 硬件参数与全局编译选项
set(CPU_FLAGS -mcpu=cortex-m4 -mthumb -mfloat-abi=hard -mfpu=fpv4-sp-d16)
add_compile_options(${CPU_FLAGS})
add_compile_options(-g -Wall -Wextra -ffunction-sections -fdata-sections)

set(CMAKE_C_STANDARD 11)
set(CMAKE_CXX_STANDARD 20)
set(CMAKE_EXPORT_COMPILE_COMMANDS TRUE)

# 4. 生成目标与源码管理
add_executable(${PROJECT_NAME})

# 引入 CubeMX 自动生成的子目录
add_subdirectory(cmake/stm32cubemx)

# 自动搜寻你的代码
file(GLOB_RECURSE USER_SOURCES 
    "${PROJECT_SOURCE_DIR}/Component/device/motor/src/*.cpp"
    "${PROJECT_SOURCE_DIR}/Component/algorithms/pid/src/*.cpp"
    "${PROJECT_SOURCE_DIR}/Task/src/*.cpp"
)
target_sources(${PROJECT_NAME} PRIVATE ${USER_SOURCES})

# 包含路径
target_include_directories(${PROJECT_NAME} PRIVATE
    ${PROJECT_SOURCE_DIR}/Component/device/motor/inc
    ${PROJECT_SOURCE_DIR}/Component/algorithms/pid/inc
    ${PROJECT_SOURCE_DIR}/Component/algorithms/base/inc
    ${PROJECT_SOURCE_DIR}/Task/inc
)


# 只需要这一行，把生成的驱动库连进来
target_link_libraries(${PROJECT_NAME} stm32cubemx)

# 如果你发现依然没有打印内存，或者报错，才考虑在这里加东西。

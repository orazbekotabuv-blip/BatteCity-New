cmake_minimum_required(VERSION 3.13 FATAL_ERROR)

project(BattleCity_1)

# 1. GLFW sozlamalari (FORCE so'zini to'g'riladik)
set(GLFW_BUILD_DOCS OFF CACHE BOOL "" FORCE)
set(GLFW_BUILD_TESTS OFF CACHE BOOL "" FORCE)
set(GLFW_BUILD_EXAMPLES OFF CACHE BOOL "" FORCE)
set(GLFW_INSTALL OFF CACHE BOOL "" FORCE)

# 2. GLFW papkasini loyihaga qo'shish
# external/glfw papkasi ichida GLFW'ning CMakeLists.txt fayli borligiga ishonch hosil qiling
add_subdirectory(external/glfw)

# 3. Ijro etuvchi faylni yaratish
add_executable(${PROJECT_NAME} src/main.cpp)

# 4. Kutubxonani bog'lash (PROJECT_NAME so'zidagi T harfini tuzatdik)

# Faqat 'glfw' emas, yoniga 'opengl32'ni ham qo'shing
target_link_libraries(${PROJECT_NAME} glfw opengl32)

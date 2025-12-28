cmake_minimum_required(VERSION 3.15)
project(learnopengl-tutorial)

# Znajdowanie paczek zainstalowanych przez vcpkg
find_package(glfw3 CONFIG REQUIRED)
find_package(glad CONFIG REQUIRED)
find_package(OpenGL REQUIRED)

# Tworzenie pliku wykonywalnego (załóżmy, że plik to main.cpp)
add_executable(${PROJECT_NAME} main.cpp)

# Linkowanie bibliotek
# vcpkg dla glad tworzy target glad::glad, a dla glfw3 - glfw
target_link_libraries(${PROJECT_NAME} PRIVATE glad::glad glfw OpenGL::GL)
cmake_minimum_required(VERSION 3.10)

project(mi_proyecto)

# Versión de C++
set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

# Carpeta de include
include_directories(include)

# Busca todos los .cpp dentro de src/
file(GLOB_RECURSE SOURCES "src/*.cpp")

# Crear el ejecutable
add_executable(mi_proyecto ${SOURCES})

# Guardar ejecutables en bin/
set_target_properties(mi_proyecto PROPERTIES
    RUNTIME_OUTPUT_DIRECTORY ${CMAKE_SOURCE_DIR}/bin
)


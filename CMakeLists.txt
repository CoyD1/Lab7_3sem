cmake_minimum_required(VERSION 3.10.0)
project(LAB7 VERSION 0.1.0 LANGUAGES C CXX)

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_CXX_EXTENSIONS OFF)

# Для MSVC указываем другой путь к Boost
if(MSVC)
    # Указываем путь к Boost для MSVC
    set(BOOST_ROOT "C:/local/boost_1_83_0")  # Измените на ваш путь
    set(BOOST_INCLUDEDIR "${BOOST_ROOT}")
    set(BOOST_LIBRARYDIR "${BOOST_ROOT}/lib64-msvc-14.2")  # Или другая версия
    
    find_package(Boost 1.70 REQUIRED COMPONENTS filesystem system program_options)
    
    message(STATUS "Boost include dirs: ${Boost_INCLUDE_DIRS}")
    message(STATUS "Boost libraries: ${Boost_LIBRARIES}")
else()
    # Для других компиляторов
    find_package(Boost REQUIRED COMPONENTS filesystem system program_options)
endif()

find_package(ZLIB REQUIRED)
find_package(OpenSSL REQUIRED)

add_executable(LAB7 
    src/main.cpp 
    src/Duplicates.cpp 
    src/FileHash.cpp 
    src/FileScanner.cpp 
    src/Parser.cpp
)

target_link_libraries(LAB7 
    ${Boost_LIBRARIES} 
    ZLIB::ZLIB 
    OpenSSL::Crypto
)

set(CPACK_PACKAGE_NAME "LAB7")
set(CPACK_PACKAGE_VERSION ${PROJECT_VERSION})

if(WIN32)
    target_compile_definitions(LAB7 PRIVATE 
        _CRT_SECURE_NO_WARNINGS
        NOMINMAX
    )
    
    if(MSVC)
        target_compile_options(LAB7 PRIVATE /W4 /EHsc)
    else()
        target_compile_options(LAB7 PRIVATE -Wall -Wextra -Wno-reorder)
    endif()
endif()

if(UNIX AND NOT APPLE)
    set(CPACK_GENERATOR "DEB")
    set(CPACK_DEBIAN_PACKAGE_MAINTAINER "apranovich <apranovich@gmail.com>")
endif()

install(TARGETS LAB7 DESTINATION bin)
include(CPack)
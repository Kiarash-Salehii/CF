
set(LIB_SRC
    mutex.c
)

if(WIN32)
    message(STATUS "Building for Win32")

    list(APPEND LIB_SRC
        win32_Window.c
        win32_thread.c
    )

elseif(CMAKE_SYSTEM_NAME STREQUAL "Linux")
    message(STATUS "Building for X11")

    find_package(X11 REQUIRED)
    find_package(Threads REQUIRED)

    list(APPEND LIB_SRC
        x11_Window.c
    )
endif()

add_library(${PROJECT_NAME} ${LIB_SRC})
add_library(CF ALIAS ${PROJECT_NAME})

target_include_directories(${PROJECT_NAME}
    PUBLIC
        ${PROJECT_SOURCE_DIR}/include
)

if(CMAKE_SYSTEM_NAME STREQUAL "Linux")
    target_link_libraries(${PROJECT_NAME}
        PRIVATE
            X11::X11
            Threads::Threads
    )
endif()

if(MSVC)
    target_compile_options(${PROJECT_NAME} PRIVATE /W4)
else()
    target_compile_options(${PROJECT_NAME} PRIVATE
        -Wall
        -Wextra
        -Wpedantic
    )
endif()

set_target_properties(${PROJECT_NAME} PROPERTIES
    C_STANDARD 11
    C_STANDARD_REQUIRED ON
    C_EXTENSIONS OFF
)

target_include_directories(${PROJECT_NAME} PUBLIC ../include)

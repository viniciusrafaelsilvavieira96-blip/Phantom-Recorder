
cmake_minimum_required(VERSION 3.25)

project(PhantomRecorder C)

add_executable(PhantomRecorder main.c)

set_target_properties(PhantomRecorder PROPERTIES
    C_STANDARD 17
    C_EXTENSIONS ON
)

target_compile_options(PhantomRecorder PRIVATE
    -Wall
    -Wextra
    -Werror
)

xsdk_add_xex(PhantomRecorder)

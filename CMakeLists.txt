cmake_minimum_required(VERSION 3.25)

project(PhantomRecorder C)

add_executable(PhantomRecorder main.c)

target_link_libraries(PhantomRecorder PRIVATE xsdk)

xsdk_add_xex(PhantomRecorder)
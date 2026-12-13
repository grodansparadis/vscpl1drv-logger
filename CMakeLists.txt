cmake_minimum_required(VERSION 3.16)

project(vscpl1drv-logger
        VERSION 26.12.0
        DESCRIPTION "VSCP Level I (CANAL) driver that logs CAN frames to a file"
        LANGUAGES C CXX)

if(NOT (WIN32 OR CMAKE_SYSTEM_NAME STREQUAL "Linux"))
    message(FATAL_ERROR "vscpl1drv-logger builds on Linux and Windows")
endif()

if(NOT CMAKE_BUILD_TYPE AND NOT CMAKE_CONFIGURATION_TYPES)
    set(CMAKE_BUILD_TYPE Release CACHE STRING "Build type" FORCE)
endif()

# The VSCP daemon looks for Level I drivers in <prefix>/drivers/level1
if(CMAKE_INSTALL_PREFIX_INITIALIZED_TO_DEFAULT)
    if(WIN32)
        set(CMAKE_INSTALL_PREFIX "C:/Program Files/VSCP" CACHE PATH "Install prefix" FORCE)
    else()
        set(CMAKE_INSTALL_PREFIX "/var/lib/vscp" CACHE PATH "Install prefix" FORCE)
    endif()
endif()

# VSCP sources (formerly the vscp git submodule)
include(${CMAKE_CURRENT_SOURCE_DIR}/cmake/dependencies.cmake)
if(NOT EXISTS "${THIRD_PARTY_VSCP_DIR}/src/common/dllist.c")
    message(FATAL_ERROR "VSCP sources not found in ${THIRD_PARTY_VSCP_DIR}")
endif()

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_POSITION_INDEPENDENT_CODE ON)

set(VSCP_COMMON ${THIRD_PARTY_VSCP_DIR}/src/vscp/common)
set(VSCP_COMMON2 ${THIRD_PARTY_VSCP_DIR}/src/common)

if(WIN32)
    # Windows: vscpl1_loggerdrv.dll, exports from windows/canallogger.def
    add_library(vscpl1drv-logger SHARED
        ${CMAKE_CURRENT_SOURCE_DIR}/windows/canallogger.cpp
        ${CMAKE_CURRENT_SOURCE_DIR}/common/dlldrvobj.cpp
        ${CMAKE_CURRENT_SOURCE_DIR}/common/log.cpp
        ${VSCP_COMMON2}/dllist.c
        ${CMAKE_CURRENT_SOURCE_DIR}/windows/canallogger.def
    )
    set_target_properties(vscpl1drv-logger PROPERTIES
        OUTPUT_NAME vscpl1_loggerdrv
        PREFIX "")
    target_compile_definitions(vscpl1drv-logger PRIVATE
        WIN32 _WINDOWS _CRT_SECURE_NO_WARNINGS)
    if(MSVC)
        # Static runtime: the DLL needs no Visual C++ redistributable
        set_property(TARGET vscpl1drv-logger PROPERTY
            MSVC_RUNTIME_LIBRARY "MultiThreaded$<$<CONFIG:Debug>:Debug>")
    else()
        target_link_options(vscpl1drv-logger PRIVATE -static-libgcc -static-libstdc++)
    endif()
else()
    # Linux: a CANAL driver is loaded with dlopen, so it is built as a module
    # without the lib prefix: vscpl1drv-logger.so
    find_package(Threads REQUIRED)
    add_library(vscpl1drv-logger MODULE
        ${CMAKE_CURRENT_SOURCE_DIR}/linux/vscpl1drv-logger.cpp
        ${CMAKE_CURRENT_SOURCE_DIR}/common/log.cpp
        ${VSCP_COMMON2}/dllist.c
    )
    set_target_properties(vscpl1drv-logger PROPERTIES PREFIX "")
    target_compile_definitions(vscpl1drv-logger PRIVATE __LINUX__ _REENTRANT)
    target_link_libraries(vscpl1drv-logger PRIVATE Threads::Threads ${CMAKE_DL_LIBS} m)
    target_link_options(vscpl1drv-logger PRIVATE -Wl,--no-undefined)
endif()

target_include_directories(vscpl1drv-logger PRIVATE
    ${CMAKE_CURRENT_SOURCE_DIR}/common
    ${VSCP_COMMON}
    ${VSCP_COMMON2}
)

target_compile_definitions(vscpl1drv-logger PRIVATE
    MAJOR_VERSION=${PROJECT_VERSION_MAJOR}
    MINOR_VERSION=${PROJECT_VERSION_MINOR}
    RELEASE_VERSION=${PROJECT_VERSION_PATCH}
    BUILD_VERSION=0
)

install(TARGETS vscpl1drv-logger
    LIBRARY DESTINATION drivers/level1
    RUNTIME DESTINATION drivers/level1)

# Packages: cpack -G DEB (or TGZ) in the build folder
set(CPACK_PACKAGE_NAME "vscpl1drv-logger")
set(CPACK_PACKAGE_VENDOR "Grodans Paradis AB")
set(CPACK_PACKAGE_CONTACT "Ake Hedman <akhe@grodansparadis.com>")
set(CPACK_PACKAGE_DESCRIPTION_SUMMARY "VSCP Level I (CANAL) driver that logs CAN frames to a file")
set(CPACK_PACKAGE_HOMEPAGE_URL "https://github.com/grodansparadis/vscpl1drv-logger")
set(CPACK_RESOURCE_FILE_LICENSE "${CMAKE_CURRENT_SOURCE_DIR}/LICENSE")
if(WIN32)
    set(CPACK_GENERATOR "ZIP")
else()
    set(CPACK_PACKAGING_INSTALL_PREFIX "${CMAKE_INSTALL_PREFIX}")
    set(CPACK_DEBIAN_PACKAGE_SHLIBDEPS ON)
    set(CPACK_DEBIAN_FILE_NAME DEB-DEFAULT)
    set(CPACK_GENERATOR "DEB;TGZ")
endif()
include(CPack)

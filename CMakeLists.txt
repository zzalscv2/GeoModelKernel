cmake_minimum_required(VERSION 3.5)

set(module_dir "GeoModelKernel")
list (APPEND CMAKE_MODULE_PATH ${CMAKE_CURRENT_SOURCE_DIR})

include(GNUInstallDirs)

###########################
### General Boilerplate ###
###########################

# Release is default build mode
if(NOT CMAKE_BUILD_TYPE)
  set(CMAKE_BUILD_TYPE Release)
endif(NOT CMAKE_BUILD_TYPE)

# comment if you want to get debug messages in Release
if(CMAKE_BUILD_TYPE MATCHES Release)
        add_definitions(-DQT_NO_DEBUG_OUTPUT)
endif(CMAKE_BUILD_TYPE MATCHES Release)

# Find includes in corresponding build directories
set(CMAKE_INCLUDE_CURRENT_DIR ON)
        
set(CMAKE_CXX_STANDARD 14)

########################################
### GeoModelKernel compilation setup ###
########################################

#find_package(GeoGenericFunctions REQUIRED)
find_package (Eigen3 REQUIRED)

add_subdirectory(external/GeoGenericFunctions)

# Files
file(GLOB SOURCES src/*.cxx)
file(GLOB HEADERS ${module_dir}/*.h)

#include_directories(${EIGEN3_INCLUDE_DIR})

add_library(${module_dir} SHARED ${SOURCES})
target_link_libraries(${module_dir} PUBLIC GeoGenericFunctions)
target_include_directories(${module_dir} SYSTEM PUBLIC ${EIGEN3_INCLUDE_DIR})
target_include_directories(${module_dir} PUBLIC $<BUILD_INTERFACE:${CMAKE_CURRENT_SOURCE_DIR}/> $<INSTALL_INTERFACE:include>)


install (TARGETS ${module_dir}
         EXPORT "${module_dir}Targets"
         LIBRARY DESTINATION ${CMAKE_INSTALL_LIBDIR}
         RUNTIME DESTINATION ${CMAKE_INSTALL_BINDIR})
install (DIRECTORY ${module_dir}
         DESTINATION ${CMAKE_INSTALL_INCLUDEDIR})


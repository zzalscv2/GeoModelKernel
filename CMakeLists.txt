cmake_minimum_required(VERSION 3.5)

set(module_dir "GeoModelKernel")
list (APPEND CMAKE_MODULE_PATH ${CMAKE_CURRENT_SOURCE_DIR})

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

find_package(CLHEP REQUIRED)
find_package (Eigen3 REQUIRED)
# Files
file(GLOB SOURCES src/*.cxx)
file(GLOB HEADERS ${module_dir}/*.h)

include_directories( ${CLHEP_INCLUDE_DIRS} )

add_library(${module_dir} SHARED ${SOURCES})


include_directories(${CLHEP_INCLUDE_DIRS})
include_directories(${EIGEN3_INCLUDE_DIR})
target_link_libraries (${module_dir} ${CLHEP_LIBRARIES})

install( TARGETS ${module_dir} DESTINATION lib )
install( DIRECTORY ${CMAKE_SOURCE_DIR}/${module_dir}
	 DESTINATION include
	 FILES_MATCHING PATTERN "*.h" )

# Include in app bundle
if(APPLE)
    install(TARGETS ${module_dir}
        DESTINATION ${PROJECT_BINARY_DIR}/local/bin/vp1light.app/Contents/Frameworks)

    install(
        DIRECTORY ${CMAKE_SOURCE_DIR}/${module_dir}/${module_dir}/
        DESTINATION ${PROJECT_BINARY_DIR}/local/bin/vp1light.app/Contents/local/include/${module_dir}
        FILES_MATCHING PATTERN "*.h")
endif()

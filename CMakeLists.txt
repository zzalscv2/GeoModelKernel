cmake_minimum_required(VERSION 3.7)


set(module_dir "GeoModelKernel")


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


# For Mac OSX
if(APPLE)
        #Compiler flags:
        set(CMAKE_CXX_STANDARD 14)
        set(CMAKE_SHARED_LINKER_FLAGS "-undefined dynamic_lookup")

        # RPATH handling:
        # use, i.e. don't skip the full RPATH for the build tree
        SET(CMAKE_SKIP_BUILD_RPATH  FALSE)

        # when building, don't use the install RPATH already
        # (but later on when installing)
        SET(CMAKE_BUILD_WITH_INSTALL_RPATH FALSE)

        SET(CMAKE_INSTALL_RPATH "${CMAKE_INSTALL_PREFIX}/../")

        # add the automatically determined parts of the RPATH
        # which point to directories outside the build tree to the install RPATH
        SET(CMAKE_INSTALL_RPATH_USE_LINK_PATH TRUE)

        # the RPATH to be used when installing, but only if it's not a system directory
        LIST(FIND CMAKE_PLATFORM_IMPLICIT_LINK_DIRECTORIES "${CMAKE_INSTALL_PREFIX}/../" isSystemDir)
        IF("${isSystemDir}" STREQUAL "-1")
           SET(CMAKE_INSTALL_RPATH "${CMAKE_INSTALL_PREFIX}/../")
        ENDIF("${isSystemDir}" STREQUAL "-1")

#               set(CMAKE_MACOSX_RPATH 1)
#               set(CMAKE_INSTALL_RPATH “@loader_path/../lib”)


        # Find CLHEP:
        #find_package(CLHEP REQUIRED)

        # Set include directories for Qt5 and Eigen to be included
        #set(EIGEN3_INCLUDE_DIR "/usr/local/include/eigen3")
endif()



########################################
### GeoModelKernel compilation setup ###
########################################

# Files
file(GLOB SOURCES src/*.cxx)
file(GLOB HEADERS ${module_dir}/*.h)

include_directories (${PROJECT_BINARY_DIR})

# Set include path for CLHEP in mac osx
if(APPLE)
    set(INCLUDES ${CLHEP_INCLUDE_DIRS})
    link_directories(/usr/local/lib)
endif()

# Create the library
if(UNIX AND NOT APPLE)
    add_library(${module_dir} SHARED ${SOURCES} )
endif()
if(APPLE)
    add_library(${module_dir} SHARED ${SOURCES} ${INCLUDES} )
endif()

# Set the libraries to be linked
set(LIBS CLHEP)

# Use the defined modules
target_link_libraries(${module_dir} ${LIBS})

# Link to CLHEP
if(APPLE)
    target_include_directories(${module_dir} PRIVATE ${INCLUDES})
endif()

# Install target
install(TARGETS ${module_dir}
		DESTINATION ${PROJECT_BINARY_DIR}/local/lib)

install(
    DIRECTORY ${CMAKE_SOURCE_DIR}/${module_dir}/${module_dir}/
    DESTINATION ${PROJECT_BINARY_DIR}/local/include/${module_dir}
    FILES_MATCHING PATTERN "*.h")

# Include in app bundle
if(APPLE)
    install(TARGETS ${module_dir}
        DESTINATION ${PROJECT_BINARY_DIR}/local/bin/vp1light.app/Contents/Frameworks)

    install(
        DIRECTORY ${CMAKE_SOURCE_DIR}/${module_dir}/${module_dir}/
        DESTINATION ${PROJECT_BINARY_DIR}/local/bin/vp1light.app/Contents/local/include/${module_dir}
        FILES_MATCHING PATTERN "*.h")
endif()


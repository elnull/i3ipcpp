cmake_minimum_required(VERSION 3.10 FATAL_ERROR)
project(i3ipc++)

option(I3IPCpp_WITH_TESTS "Build unit tests executables" OFF)
option(I3IPCpp_BUILD_EXAMPLES "Build example executables" OFF)

add_library(i3ipc++ ${CMAKE_CURRENT_SOURCE_DIR}/src/ipc.cpp ${CMAKE_CURRENT_SOURCE_DIR}/src/ipc-util.cpp)

find_package(PkgConfig REQUIRED)

pkg_check_modules(JSONCPP REQUIRED jsoncpp)
pkg_check_modules(SIGCPP sigc++-3.0)
if(NOT SIGCPP_FOUND)
	pkg_check_modules(SIGCPP REQUIRED sigc++-2.0)
endif()

if(SIGCPP_FOUND)
	target_compile_definitions(i3ipc++ PUBLIC I3CPP_IPC_SIGCPP3=1)
endif()

target_include_directories(i3ipc++
	PUBLIC
		${CMAKE_CURRENT_SOURCE_DIR}/3rd/auss/include
		${CMAKE_CURRENT_SOURCE_DIR}/include
		${SIGCPP_INCLUDE_DIRS}
	PRIVATE
		${JSONCPP_INCLUDE_DIRS}
		${CMAKE_CURRENT_SOURCE_DIR}/include/i3ipc++
)

target_link_libraries(i3ipc++
	PUBLIC
		${SIGCPP_LIBRARIES}
		${JSONCPP_LIBRARIES}
)

target_compile_options(i3ipc++
	PRIVATE
		-Wall
		-Wextra
		-Wno-unused-parameter
)

if(CMAKE_BUILD_TYPE STREQUAL "DEBUG")
	target_compile_options(i3ipc++ PUBLIC -g3)
	target_compile_definitions(i3ipc++ PRIVATE DEBUG=1)
elseif(CMAKE_BUILD_TYPE STREQUAL "RELEASE")
	target_compile_options(i3ipc++ PUBLIC -O2)
endif()

if(I3IPCpp_BUILD_EXAMPLES)
	add_subdirectory(${CMAKE_CURRENT_SOURCE_DIR}/examples)
endif()

if(I3IPCpp_WITH_TESTS)
	find_package(CxxTest)
	if(CXXTEST_FOUND)
		enable_testing()
		set(SRC_TEST ${CMAKE_CURRENT_SOURCE_DIR}/test/test_ipc.hpp)
		CXXTEST_ADD_TEST(i3ipcpp_check test.cpp ${SRC_TEST})
		target_compile_options(i3ipcpp_check PUBLIC -Wall -Wextra -Wno-unused-parameter -g3)
		target_compile_definitions(i3ipcpp_check PRIVATE DEBUG=1)

		target_include_directories(i3ipcpp_check
			PUBLIC
				${CMAKE_CURRENT_SOURCE_DIR}/3rd/auss/include
				${CMAKE_CURRENT_SOURCE_DIR}/include
				${SIGCPP_INCLUDE_DIRS}
			PRIVATE
				${JSONCPP_INCLUDE_DIRS}
				${CMAKE_CURRENT_SOURCE_DIR}/include/i3ipc++
		)

		target_link_libraries(i3ipcpp_check PUBLIC i3ipc++ ${SIGCPP_LIBRARIES} ${JSONCPP_LIBRARIES})
	else()
		message(WARNING "CxxTest not found. Unable to run unit-tests")
	endif()
endif()

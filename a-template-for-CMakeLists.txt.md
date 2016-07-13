cmake_minimum_required(VERSION 2.6)
set(TARGET_NAME ProcessManager)
set(HOST_SYS_ROOT  /usr)
set(SYS_ROOT  /home/one/projects/fc360_build/oe/build/sysroots/x86_64-linux)
set(GTEST_ROOT ${SYS_ROOT}/usr)
set(GMOCK_ROOT ${SYS_ROOT}/usr)
set(TARGET_TOP ${CMAKE_CURRENT_BINARY_DIR}/../..)

enable_testing()
set(CMAKE_C_COMPILER gcc)
set(CMAKE_CXX_COMPILER g++)
set(CMAKE_C_FLAGS "${CMAKE_C_FLAGS} -g -pthread -Wall -Wextra -Wshadow -fprofile-arcs -ftest-coverage -lgcov")
set(CMAKE_CXX_FLAGS "${CMAKE_C_FLAGS} -g -pthread -Wall -Wextra -Wshadow -fprofile-arcs -ftest-coverage -lgcov")
set(CMAKE_EXE_LINKER_FLAGS "${CMAKE_EXE_LINKER_FLAG} -pthread -fprofile-arcs -ftest-coverage -lgcov")

include(CTest)
find_package(GTest REQUIRED)
if (EXISTS ${GMOCK_ROOT}/include/gmock)
    set(GMOCK_INCLUDE_DIRS ${GMOCK_ROOT}/include)
    set(GMOCK_BOTH_LIBRARIES ${GMOCK_ROOT}/lib/libgmock.a ${GMOCK_ROOT}/lib/libgmock_main.a)
    set(GMOCK_LIBRARIES ${GMOCK_ROOT}/lib/libgmock.a)
    set(GMOCK_FOUND ON)
endif()

if(GTEST_FOUND AND GMOCK_FOUND)
    set (TARGET_SRC
         ${TARGET_TOP}/Src/PmUtility.cpp
         ${TARGET_TOP}/Src/CPmLog.cpp
         ${TARGET_TOP}/Src/CProcessManager.cpp
         ${TARGET_TOP}/Src/CProcessItem.cpp
         ${TARGET_TOP}/Src/CWatchdogMonitor.cpp
         ${TARGET_TOP}/Src/PmApplication.cpp
         ${TARGET_TOP}/Src/PmMessageIO.cpp)

    #add stub interfaces in stubs folder
    set(STUB_DIR ${CMAKE_CURRENT_BINARY_DIR}/stubs)
    if(EXISTS ${STUB_DIR})
        aux_source_directory(${STUB_DIR} STUB_SOURCES)
        foreach (stub_source ${STUB_SOURCES})
            message(STATUS ${stub_source})
            list(APPEND TARGET_SRC ${stub_source})
        endforeach()
    endif()

    add_library(${TARGET_NAME} STATIC  ${TARGET_SRC})
    message(STATUS "${TARGET_NAME}")
    include_directories(
                    ${HOST_SYS_ROOT}/include/
                    ${SYS_ROOT}/include/
                    ${GTEST_INCLUDE_DIRS}/
                    ${GMOCK_INCLUDE_DIRS}/
                    ${CMAKE_CURRENT_SOURCE_DIR}/stubs/
                    ${TARGET_TOP}/Include/
                    ${TARGET_TOP}/Src/)

    set(TEST_SRC
         ${CMAKE_CURRENT_SOURCE_DIR}/main.cpp
         ${CMAKE_CURRENT_SOURCE_DIR}/CProcessItem_Test.cpp)

    add_executable(unit_test ${TEST_SRC})

    target_link_libraries(unit_test
                        ${TARGET_NAME}
                        ${GTEST_LIBRARIES}
                        ${GMOCK_LIBRARIES})
   add_test(test unit_test)
else()
   message(status "Can not find GTest or GMock insalled directories")
"CMakeLists.txt" 69L, 2624C                                  
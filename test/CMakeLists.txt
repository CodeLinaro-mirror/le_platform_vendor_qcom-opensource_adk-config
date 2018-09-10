
cmake_minimum_required (VERSION 3.1)

# Locate GTest
find_package(GTest)
if (GTEST_FOUND)
    include_directories(${GTEST_INCLUDE_DIRS})
else(GTEST_FOUND)
    message ("GTEST Not found; not building unit tests")
endif()


# Link runTests with what we want to test and the GTest and pthread library
if (GTEST_FOUND)
  add_executable(
      Manager-Test
      config-manager-test.cc
      ${CMAKE_SOURCE_DIR}/src/adk_cfg_db_manager.cc
    )

  target_link_libraries(
      Manager-Test
      ${GTEST_LIBRARIES}
      ${CMAKE_THREAD_LIBS_INIT}
      ${CMAKE_DL_LIBS}
      ${SQLITE3_LIBRARIES}
      ${JSONC_LIBRARIES}
    )
  
  target_include_directories(
    Manager-Test
    PRIVATE ${CMAKE_SOURCE_DIR}/src
    )

  add_executable(Library-Test config-library-test.cc)
  target_link_libraries(
    Library-Test
    ${GTEST_LIBRARIES}
    ${CMAKE_THREAD_LIBS_INIT}
    ${CMAKE_DL_LIBS}
    ${SQLITE3_LIBRARIES}
    ${JSONC_LIBRARIES}
    adk-config
  )

  add_custom_command(
    OUTPUT adk.core.db
    COMMAND cat "${CMAKE_SOURCE_DIR}/docs/adk-schema-v1.0.sql" "${CMAKE_CURRENT_SOURCE_DIR}/unit-test-db.txt" | sqlite3 adk.core.db
    WORKING_DIRECTORY ${CMAKE_CURRENT_BINARY_DIR}
    DEPENDS "${CMAKE_CURRENT_SOURCE_DIR}/unit-test-db.txt" "${CMAKE_SOURCE_DIR}/docs/adk-schema-v1.0.sql"
    COMMENT "Building custom command adk.core.db"
    VERBATIM
  )

  add_custom_target (
    create_example_db ALL
    DEPENDS adk.core.db
    COMMENT "Building custom target adk.core.db" VERBATIM
  )



# now run the tests

##################################
# Just make the test runnable with
#   $ make test

    add_test(NAME   Make_clean
     COMMAND make clean)

    add_test(NAME   Make
     COMMAND make)

    add_test(NAME   ManagerTest
         COMMAND Manager-Test)

    add_test(NAME   LibraryTest
         COMMAND Library-Test)
endif(GTEST_FOUND)


cmake_minimum_required (VERSION 3.0)

project(adk-config VERSION 0.1)

set(CONFIG_DEFAULT_PATH "./" CACHE STRING "Path to the default database location")
set(CMAKE_CXX_STANDARD 11)

find_package(Threads REQUIRED)
find_package(PkgConfig REQUIRED)

pkg_check_modules(SQLITE3 sqlite3 REQUIRED)
pkg_check_modules(JSONC json-c REQUIRED)
add_definitions(-DCONFIG_PATH="${CONFIG_DEFAULT_PATH}")

include_directories(
  include
)

include(GNUInstallDirs)

add_subdirectory(include)
add_subdirectory(src)

option(WITH_TEST "Set ON to build adk-config/test" OFF)

if (WITH_TEST)
  enable_testing()
  add_subdirectory(test)
endif(WITH_TEST)

configure_file(
  adk-config.pc.in
  adk-config.pc
  @ONLY
)

install(
  FILES ${CMAKE_CURRENT_BINARY_DIR}/adk-config.pc
  DESTINATION ${CMAKE_INSTALL_LIBDIR}/pkgconfig
)

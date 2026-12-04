cmake_minimum_required(VERSION 3.16)
project(hector_ci_smoke)

find_package(ament_cmake REQUIRED)
# Only available from deb.teamhector.de (/opt/hector), not from upstream ROS
find_package(hector_ros2_utils REQUIRED)

# Set by this repository's CI when it builds hector_ros2_utils from test/ci.repos
option(EXPECT_SOURCE_DEPENDENCIES "hector_ros2_utils must come from the workspace" OFF)
if(EXPECT_SOURCE_DEPENDENCIES AND hector_ros2_utils_DIR MATCHES "^/opt/")
  message(FATAL_ERROR "hector_ros2_utils comes from ${hector_ros2_utils_DIR}, not from the workspace")
endif()

if(BUILD_TESTING)
  find_package(ament_cmake_gtest REQUIRED)
  ament_add_gtest(test_smoke test/test_smoke.cpp)
endif()

ament_package()

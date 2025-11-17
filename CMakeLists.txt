# Copyright (c) 2015, Autonomous Systems Lab, ETH Zurich
# All rights reserved.
#
# Redistribution and use in source and binary forms, with or without
# modification, are permitted provided that the following conditions are met:
#     * Redistributions of source code must retain the above copyright
#       notice, this list of conditions and the following disclaimer.
#     * Redistributions in binary form must reproduce the above copyright
#       notice, this list of conditions and the following disclaimer in the
#       documentation and/or other materials provided with the distribution.
#     * Neither the name of the <organization> nor the
#       names of its contributors may be used to endorse or promote products
#       derived from this software without specific prior written permission.
#
# THIS SOFTWARE IS PROVIDED BY THE COPYRIGHT HOLDERS AND CONTRIBUTORS "AS IS" AND
# ANY EXPRESS OR IMPLIED WARRANTIES, INCLUDING, BUT NOT LIMITED TO, THE IMPLIED
# WARRANTIES OF MERCHANTABILITY AND FITNESS FOR A PARTICULAR PURPOSE ARE
# DISCLAIMED. IN NO EVENT SHALL <COPYRIGHT HOLDER> BE LIABLE FOR ANY
# DIRECT, INDIRECT, INCIDENTAL, SPECIAL, EXEMPLARY, OR CONSEQUENTIAL DAMAGES
# (INCLUDING, BUT NOT LIMITED TO, PROCUREMENT OF SUBSTITUTE GOODS OR SERVICES;
# LOSS OF USE, DATA, OR PROFITS; OR BUSINESS INTERRUPTION) HOWEVER CAUSED AND
# ON ANY THEORY OF LIABILITY, WHETHER IN CONTRACT, STRICT LIABILITY, OR TORT
# (INCLUDING NEGLIGENCE OR OTHERWISE) ARISING IN ANY WAY OUT OF THE USE OF THIS
# SOFTWARE, EVEN IF ADVISED OF THE POSSIBILITY OF SUCH DAMAGE.

cmake_minimum_required(VERSION 3.5)
project(eigen_checks)

# Enable C++14
set(CMAKE_CXX_STANDARD 14)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

# Find required dependencies
find_package(ament_cmake REQUIRED)
find_package(Eigen3 REQUIRED)
find_package(gflags REQUIRED)
find_package(glog REQUIRED)
find_package(ament_cmake_gtest REQUIRED)
find_package(Threads REQUIRED)  

# Add library
add_library(${PROJECT_NAME} src/eigen-checks.cc)

# Add tests
if(BUILD_TESTING)
  find_package(Threads REQUIRED)

  ament_add_gtest(test_gtest_near test/test_gtest-near.cc)
  if(TARGET test_gtest_near)
    target_link_libraries(test_gtest_near ${PROJECT_NAME} glog gflags Threads::Threads)
    target_include_directories(test_gtest_near PUBLIC include ${EIGEN3_INCLUDE_DIRS})
  endif()

  ament_add_gtest(test_gtest_equal test/test_gtest-equal.cc)
  if(TARGET test_gtest_equal)
    target_link_libraries(test_gtest_equal ${PROJECT_NAME} glog gflags Threads::Threads)
    target_include_directories(test_gtest_equal PUBLIC include ${EIGEN3_INCLUDE_DIRS})
  endif()

  ament_add_gtest(test_gtest_zero test/test_gtest-zero.cc)
  if(TARGET test_gtest_zero)
    target_link_libraries(test_gtest_zero ${PROJECT_NAME} glog gflags Threads::Threads)
    target_include_directories(test_gtest_zero PUBLIC include ${EIGEN3_INCLUDE_DIRS})
  endif()

  ament_add_gtest(test_gtest_equal_double test/test_gtest-equal-double.cc)
  if(TARGET test_gtest_equal_double)
    target_link_libraries(test_gtest_equal_double ${PROJECT_NAME} glog gflags Threads::Threads)
    target_include_directories(test_gtest_equal_double PUBLIC include ${EIGEN3_INCLUDE_DIRS})
  endif()

  ament_add_gtest(test_gtest_zero_sized_types test/test_gtest-zero-sized-types.cc)
  if(TARGET test_gtest_zero_sized_types)
    target_link_libraries(test_gtest_zero_sized_types ${PROJECT_NAME} glog gflags Threads::Threads)
    target_include_directories(test_gtest_zero_sized_types PUBLIC include ${EIGEN3_INCLUDE_DIRS})
  endif()

  ament_add_gtest(test_glog_near test/test_glog-near.cc)
  if(TARGET test_glog_near)
    target_link_libraries(test_glog_near ${PROJECT_NAME} glog gflags Threads::Threads)
    target_include_directories(test_glog_near PUBLIC include ${EIGEN3_INCLUDE_DIRS})
  endif()

  ament_add_gtest(test_glog_equal test/test_glog-equal.cc)
  if(TARGET test_glog_equal)
    target_link_libraries(test_glog_equal ${PROJECT_NAME} glog gflags Threads::Threads)
    target_include_directories(test_glog_equal PUBLIC include ${EIGEN3_INCLUDE_DIRS})
  endif()

  ament_add_gtest(test_glog_zero test/test_glog-zero.cc)
  if(TARGET test_glog_zero)
    target_link_libraries(test_glog_zero ${PROJECT_NAME} glog gflags Threads::Threads)
    target_include_directories(test_glog_zero PUBLIC include ${EIGEN3_INCLUDE_DIRS})
  endif()

  ament_add_gtest(test_glog_equal_double test/test_glog-equal-double.cc)
  if(TARGET test_glog_equal_double)
    target_link_libraries(test_glog_equal_double ${PROJECT_NAME} glog gflags Threads::Threads)
    target_include_directories(test_glog_equal_double PUBLIC include ${EIGEN3_INCLUDE_DIRS})
  endif()

  ament_add_gtest(test_glog_zero_sized_types test/test_glog-zero-sized-types.cc)
  if(TARGET test_glog_zero_sized_types)
    target_link_libraries(test_glog_zero_sized_types ${PROJECT_NAME} glog gflags Threads::Threads)
    target_include_directories(test_glog_zero_sized_types PUBLIC include ${EIGEN3_INCLUDE_DIRS})
  endif()

  ament_target_dependencies(test_gtest_near ament_cmake_gtest glog gflags)
  ament_target_dependencies(test_gtest_equal ament_cmake_gtest glog gflags)
  ament_target_dependencies(test_gtest_zero ament_cmake_gtest glog gflags)
  ament_target_dependencies(test_gtest_equal_double ament_cmake_gtest glog gflags)
  ament_target_dependencies(test_glog_near ament_cmake_gtest glog gflags)
  ament_target_dependencies(test_glog_equal ament_cmake_gtest glog gflags)
  ament_target_dependencies(test_glog_zero ament_cmake_gtest glog gflags)
  ament_target_dependencies(test_glog_equal_double ament_cmake_gtest glog gflags)
  ament_target_dependencies(test_glog_zero_sized_types ament_cmake_gtest glog gflags)

endif()

# Install targets
install(
  TARGETS ${PROJECT_NAME}
  EXPORT export_${PROJECT_NAME}
  ARCHIVE DESTINATION lib
  LIBRARY DESTINATION lib
  RUNTIME DESTINATION bin
)
ament_export_libraries(${PROJECT_NAME})

install(EXPORT export_${PROJECT_NAME}
  NAMESPACE ${PROJECT_NAME}::
  DESTINATION share/${PROJECT_NAME}/cmake
)

# Install include directory
install(DIRECTORY include/
  DESTINATION include)
# Export configuration
ament_export_include_directories(include)

ament_package()
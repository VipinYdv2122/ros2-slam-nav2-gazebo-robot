cmake_minimum_required(VERSION 3.16)
project(diff_drive_bot)

find_package(ament_cmake REQUIRED)

install(
  DIRECTORY urdf worlds config launch maps
  DESTINATION share/${PROJECT_NAME}
)

ament_package()

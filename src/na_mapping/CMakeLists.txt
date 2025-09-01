cmake_minimum_required(VERSION 2.8.3)  #指定CMake的最低版本要求。这里要求CMake版本至少为2.8.3
project(na_mapping)  #定义项目的名称,CMake会根据这个名称生成相应的构建目标和安装规则。

SET(CMAKE_BUILD_TYPE "Release")


ADD_COMPILE_OPTIONS(-std=c++14 )
ADD_COMPILE_OPTIONS(-std=c++14 )
set( CMAKE_CXX_FLAGS "-std=c++14 -O3" )

add_definitions(-DROOT_DIR=\"${CMAKE_CURRENT_SOURCE_DIR}/\")


set(CMAKE_C_FLAGS "${CMAKE_C_FLAGS} -fexceptions" )  
set(CMAKE_CXX_STANDARD 14)   #设置C++标准为C++14,常用
set(CMAKE_CXX_STANDARD_REQUIRED ON)  # 确保编译器必须支持C++14，否则会报错
set(CMAKE_CXX_EXTENSIONS OFF)   #禁用编译器的扩展特性，确保代码的可移植性
set(CMAKE_CXX_FLAGS "${CMAKE_CXX_FLAGS} -std=c++14 -pthread -std=c++0x -std=c++14 -fexceptions") #添加编译器标志：

message("Current CPU archtecture: ${CMAKE_SYSTEM_PROCESSOR}") #打印当前CPU架构信息。
if(CMAKE_SYSTEM_PROCESSOR MATCHES "(x86)|(X86)|(amd64)|(AMD64)" )  
  include(ProcessorCount)
  ProcessorCount(N)            #ProcessorCount: 检测系统中的CPU核心数
  message("Processer number:  ${N}") 
  if(N GREATER 4)
    add_definitions(-DMP_EN)
    add_definitions(-DMP_PROC_NUM=3)
    message("core for MP: 3")
  elseif(N GREATER 3)
    add_definitions(-DMP_EN)
    add_definitions(-DMP_PROC_NUM=2)
    message("core for MP: 2")
  else()
    add_definitions(-DMP_PROC_NUM=1)
  endif()
else()
  add_definitions(-DMP_PROC_NUM=1)
endif()

find_package(OpenMP QUIET)  #检测系统中是否安装了OpenMP库
set(CMAKE_CXX_FLAGS "${CMAKE_CXX_FLAGS} ${OpenMP_CXX_FLAGS}")
set(CMAKE_C_FLAGS "${CMAKE_C_FLAGS}   ${OpenMP_C_FLAGS}")

#查找依赖库
find_package(catkin REQUIRED COMPONENTS
  geometry_msgs
  nav_msgs
  sensor_msgs
  roscpp
  rospy
  std_msgs
  pcl_ros
  tf
  #livox_ros_driver
  message_generation
  eigen_conversions
  
)

find_package(Eigen3 REQUIRED)
#find_package(PCL 1.8 REQUIRED)
find_package(PCL REQUIRED)
find_package( Sophus REQUIRED )

find_package( GTSAMCMakeTools )
find_package(GTSAM REQUIRED QUIET)
find_package (GeographicLib REQUIRED)

message(Eigen: ${EIGEN3_INCLUDE_DIR})

#包含目录
include_directories(
	${catkin_INCLUDE_DIRS} 
  ${EIGEN3_INCLUDE_DIR}
  ${PCL_INCLUDE_DIRS}
  ${PYTHON_INCLUDE_DIRS}
  ${Sophus_INCLUDE_DIRS}
  ${GTSAM_INCLUDE_DIR}
  ${GeographicLib_INCLUDE_DIRS}
  include)

#消息生成
add_message_files(
  FILES
  Pose6D.msg
  rtk_pos_raw.msg
  rtk_heading_raw.msg
)

#服务生成
add_service_files(
  DIRECTORY srv
  FILES
  save_map.srv
)

#指定服务和消息的依赖关系
generate_messages(
 DEPENDENCIES
 geometry_msgs
)

#包配置
catkin_package(    #定义ROS包的依赖关系和安装规则
  CATKIN_DEPENDS geometry_msgs nav_msgs roscpp rospy std_msgs message_runtime  #指定运行时依赖的ROS包
  DEPENDS EIGEN3 PCL GTSAM   #编译时依赖的系统库
  INCLUDE_DIRS  #指定需要安装的头文件文件
)
#添加可执行文件
add_executable(fastlio_mapping src/laserMapping.cpp include/ikd-Tree/ikd_Tree.cpp src/preprocess.cpp)
target_link_libraries(fastlio_mapping ${catkin_LIBRARIES} ${PCL_LIBRARIES} ${PYTHON_LIBRARIES} ${Sophus_LIBRARIES} fmt gtsam ${GeographicLib_LIBRARIES}) 
target_include_directories(fastlio_mapping PRIVATE ${PYTHON_INCLUDE_DIRS})

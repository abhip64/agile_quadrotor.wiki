The code is built in a modularized manner making it possible to add new maneuvers to the existing setup without altering the main body of code. The basic idea of the code structure is shown in the figure given below.
<p align="center">
<img src="https://github.com/abhip64/agile_quadrotor/blob/master/auxiliary_files/pictures/maneuver_code_stucture.png"/>
</p>

The [trajectoryPublisher.cpp](https://github.com/abhip64/agile_quadrotor/blob/master/maneuvers/src/trajectoryPublisher.cpp) file acts as the hub file which takes the trajectory data from the specific maneuver and publishes it. This file needs minimal changes when a new maneuver is added. The maneuvers which are shown in the above figure are given in [circle_maneuver.cpp](https://github.com/abhip64/agile_quadrotor/blob/master/maneuvers/src/circle_maneuver.cpp), slit_maneuver.cpp and flip_maneuver.cpp. These publicly inherit from [trajectory_class.h](https://github.com/abhip64/agile_quadrotor/blob/master/maneuvers/include/trajectory_class.h) file. Depending on the parameter specified in [maneuver_param.yaml](https://github.com/abhip64/agile_quadrotor/blob/master/maneuvers/config/maneuver_param.yaml) file the specific maneuver class is allocated memory in [trajectoryPublisher.cpp](https://github.com/abhip64/agile_quadrotor/blob/master/maneuvers/src/trajectoryPublisher.cpp) file as shown in the below code snippet. The below code shows the memory allocation for the [circle_traverse](https://github.com/abhip64/agile_quadrotor/blob/77ce67b7447e6b7a9ae89a010b1765b55c34e07a/maneuvers/include/maneuvers/circle_maneuver.h#L9) class defined in [circle_maneuver.h](https://github.com/abhip64/agile_quadrotor/blob/master/maneuvers/include/circle_maneuver.h). 

```cpp
  switch (maneuver_type_select)
  {
    case 0:
    {
      maneuver_select = std::make_shared<circle_traverse>(nh_);
      break;
    }

    default:
    { 
      ROS_ERROR("INVALID MANEUVER SELECTED FOR EXECUTION");
      break;
    }
  }
```
***
All of the files that implement maneuvers have a specific structure. When new maneuvers are added this basic structure should be followed as it is needed for the communication between [trajectoryPublisher.cpp](https://github.com/abhip64/agile_quadrotor/blob/master/maneuvers/src/trajectoryPublisher.cpp) and files which implement the maneuvers. Some of the important functions that are common across all the maneuvers will be discussed here. Here the functions will be defined for a general maneuver with the class name as maneuver_name. As mentioned in the above section, maneuver_name should also publicly inherit from [trajectory_class.h](https://github.com/abhip64/agile_quadrotor/blob/master/maneuvers/include/trajectory_class.h).
```cpp
maneuver_name::maneuver_name(const ros::NodeHandle& nh): nh_(nh)
{
}
```
The constructor has the task of reading essential variables from the parameter server.
***
```cpp
int maneuver_name::maneuver_init()
{
}
```
The maneuver_init() function performs the necessary tasks to initialize the trajectory generation for the specific maneuver. The output of this function should be the the total time for which the maneuver is performed. 
***
```cpp
void maneuver_name::trajectory_generator(double time)
{
}
```
The trajectory_generator() function is used to generate and store the desired trajectory position, velocity, acceleration, angular velocity and yaw reference  to faithfully follow the trajectory. The input to the function is the time after the starting of the trajectory generation service. 
***
```cpp
Eigen::Vector3d maneuver_name::get_target_pos()
{
  return target_position;
}
```
The get_target_pos() function returns the latest value of the desired position.
***
```cpp
Eigen::Vector3d maneuver_name::get_target_vel()
{
  return target_velocity;
}
```
The get_target_vel() function returns the latest value of the desired velocity.
***
```cpp
Eigen::Vector3d maneuver_name::get_target_acc()
{
  return target_acceleration;
}
```
The get_target_acc() function returns the latest value of the desired acceleration.
***
```cpp
Eigen::Vector3d maneuver_name::get_target_angvel()
{
  return target_angvel;
}
```
The get_target_angvel() function returns the latest value of the desired angular velocity.
***
```cpp
double maneuver_name::get_target_yaw()
{
  return target_yaw;
}
```
The get_target_yaw() function returns the latest value of the desired yaw.
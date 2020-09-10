The code is built in a modularized manner making it possible to add new maneuvers to the existing setup without altering the main body of code. 
![test](https://github.com/abhip64/Agile-Quadrotor/blob/master/Untitled%20Diagram.png)

***

```cpp
maneuver_name::maneuver_name(const ros::NodeHandle& nh): nh_(nh)
{
}
```
The constructor has the task of reading essential variables from the parameter server.

```cpp
int maneuver_name::maneuver_init()
{
}
```
The maneuver_init() function performs the necessary tasks to initialize the trajectory generation for the specific maneuver. The output of this function should be the the total time for which the maneuver is performed. 

```cpp
void maneuver_name::trajectory_generator(double time)
{
}
```
The trajectory_generator() function is used to generate and store the desired trajectory position, velocity, acceleration, angular velocity and yaw reference  to faithfully follow the trajectory. The input to the function is the time after the starting of the trajectory generation service. 

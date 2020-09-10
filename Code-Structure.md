The code is built in a modularized manner making it possible to add new maneuvers to the existing setup without altering the main body of code. 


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

```cpp
Eigen::Vector3d maneuver_name::calculate_trajectory_angvel()
{
  Eigen::Vector3d acc, jerk, h, zb, w, xc, yb, xb;

  float m = 0.95;

  Eigen::Vector3d g;

  g << 0, 0, 9.8;
  
  acc  = target_acceleration + g;
  jerk = target_jerk;
  
  double u = acc.norm();

  zb = acc/u;

////////////NEEDS UPDATE//////////////////////// 
  xc << 1,0,0;
///////////////////////////////////////////////

  yb = zb.cross(xc) / (zb.cross(xc)).norm();
  xb = yb.cross(zb) / (yb.cross(zb)).norm();

  h = (m/u)*(jerk - (zb.dot(jerk))*zb);

  w(0) = -h.dot(yb);

  w(1) = h.dot(xb);

  w(2) = 0;

  return w;
}
```

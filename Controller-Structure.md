I will describe the basic functions that are required for every new controller that has to be implemented. The code will be explained using the controller class name "non_lin_controller".

```cpp
non_lin_controller::non_lin_controller(const ros::NodeHandle& nh): nh_(nh){}
```
The constructor does the functions of reading the values of essential variables from the parameter server and declaration and initialisation of variables of the class.
***
```cpp
Eigen::Vector4d non_lin_controller::calculate_control_fb(Eigen::Vector3d& pos_error, Eigen::Vector3d& vel_error, Eigen::Vector3d& w, Eigen::Vector3d& wd, Eigen::Vector3d& targetAcc_, double& mavYaw_, Eigen::Vector4d& mavAtt_, Eigen::Vector4d& q_des){}
```
This is the function that gets called by the main quadrotor simulation code(quad_sim.cpp). The code takes the trajectory targets/errors as inputs and returns the control inputs (angular velocity and thrust) as output. The control law can be given in this function.
 
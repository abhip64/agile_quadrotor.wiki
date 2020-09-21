## Controller Parameters
Controller parameters are provided in the configuration file in the given [link](https://github.com/abhip64/Agile-Quadrotor/blob/master/quadrotor_sim/config/control_param.yaml). The major parameters for this controller:
* Kp_x - Proportional gain for trajectory tracking along x axis 
* Kp_y - Proportional gain for trajectory tracking along y axis
* Kp_z - Proportional gain for trajectory tracking along z axis
* Kv_x - Derivative gain for trajectory tracking along x axis
* Kv_y - Derivative gain for trajectory tracking along y axis
* Kv_z - Derivative gain for trajectory tracking along z axis
* Kr - Proportional gain for error in rotation matrix
* Kw - Proportional gain for error in angular velocity

***
## Control Law
The details on the working of the controller can be found in the paper "[Minimum snap trajectory generation and control for quadrotors](https://ieeexplore.ieee.org/document/5980409)".
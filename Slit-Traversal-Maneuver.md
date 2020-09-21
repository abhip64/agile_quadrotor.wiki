The main objective of the slit traversal maneuver is to generate trajectories that take the quadrotor through narrow gaps and spaces without causing damage to the hardware. As mentioned in the introduction of this wiki, this trajectory has great potential in the event of a search and rescue operation. In the scenario of urban search and rescue, the quadrotor might need to enter a semi-collapsed building to carry out mapping or for searching of survivors. In the absence of a large enough entry point, the quadrotor may need to make use of gaps in the walls or windows which might be inclined with respect to the ground. Such gaps cannot be traversed without the quadrotor moving significantly away from its equilibrium state with the quadrotor having to match the angle of the gap for effective traversal. In the context of a wilderness search and rescue, the capability of a quadrotor to perform slit traversal maneuvers enables it to perform quick and agile motions through dense vegetation.  
The slit traversal maneuver has been actively tackled in literature. Inspiration for this project has come after watching the works of .
From going through the works available in literature it is understood that the major challenge in slit traversal is in the generation of a smooth, time-optimal trajectory that takes the quadrotor through the slit without colliding with it. Here I have made use of [mav_trajectory_generation](https://github.com/ethz-asl/mav_trajectory_generation) package from Autonomous Systems Lab, ETH Zurich to generate suitable trajectories. The package simplifies the task of trajectory generation. 

***
## Trajectory Parameters
The trajectory parameters for slit traversal is given the configuration file in the given [link](https://github.com/abhip64/Agile-Quadrotor/blob/master/maneuvers/config/maneuver_param.yaml). The parameters pertaining to slit traversal maneuver are:
* slit_roll - Roll angle of the slit fixed at a specific point in space
* slit_pitch - Pitch angle of the slit fixed at a specific point in space
* slit_pos_x - X coordinate of the position of the slit with respect to the ground frame
* slit_pos_y - Y coordinate of the position of the slit with respect to the ground frame
* slit_pos_z - Z coordinate of the position of the slit with respect to the ground frame

***
## Trajectory Generation

Quadrotor is a fourth order system i.e. the control inputs depend on the fourth order of position. So in order to ensure that the control inputs are smooth, the generated trajectory has to be smooth upto the 4th derivative of position(snap). In order to generate a snap minimum trajectory using a polynomial, the polynomial should be of 7th order. Those who want a detailed explanation on this can refer to the following videos : 
* https://www.youtube.com/watch?v=wMcklB5vzZc&list=PLblGgzWkqSqM7IWsgjDetdzZDS1NbkTnd&index=33
* https://www.youtube.com/watch?v=RIXmWih2nDo&list=PLblGgzWkqSqM7IWsgjDetdzZDS1NbkTnd&index=34
* https://www.youtube.com/watch?v=DwjADpRjoQE&list=PLblGgzWkqSqM7IWsgjDetdzZDS1NbkTnd&index=35

As mentioned before, [mav_trajectory_generation](https://github.com/ethz-asl/mav_trajectory_generation) package has been used for generating snap continuous trajectories for slit traversal. More details on the usage of the package have been provided in their github repo.  

In the current setup of the problem, the slit to be traversed is placed at a specific point in space. The accurate position and orientation of the slit are available. The objective is to generate a trajectory that takes the quadrotor through the slit. For this, a snap continous trajectory with three waypoints is generated. The declaration of the waypoints are shown in the code snippet given [below](https://github.com/abhip64/Agile-Quadrotor/blob/366af2343886398a6c2ec207c19e1d30de63c5a7/maneuvers/src/slit_maneuver.cpp#L53).

```cpp
  //The trajectory to pass through the slit involves the definition of three waypoints. The first waypoint
  //is the position at which the quadrotor is present immediately after takeoff. The second is the center
  //of the slit. THe third waypoint is a convienently choosen point to bring the quadrotor to rest. Trajectory
  //generation is carried out using the mav_trajectory_generation package
  mav_trajectory_generation::Vertex::Vector vertices;

  //Number of dimensions that need to be considered for each waypoint e.g. Dimension of 3 requires the definition
  //of the waypoint derivatives along X, Y and Z.
  const int dimension = 3;

  //Defintion of three waypoints
  mav_trajectory_generation::Vertex start(dimension), middle(dimension), end(dimension);

  //The starting point of the trajectory. This is the position that the quadrotor is at immediately after
  //takeoff. The velocity of the quadrotor at this position is 0.
  start.makeStartOrEnd(init_pos, derivative_to_optimize);
  start.addConstraint(mav_trajectory_generation::derivative_order::VELOCITY, init_vel);
  vertices.push_back(start);
```
 The first waypoint(start vertex) is the position of the quadrotor immediately after takeoff. At this point the velocity of the quadrotor is zero.

***

```cpp
  //The second waypoint passes through the center of the slit. But in order to pass through the gap the quadrotor
  //must make its bady plane perpendicular to the slit plane. To achieve this the acceleration direction at 
  //the second waypoint is suitably defined. The desired acceleration at this point is rotated to make it 
  //perpendicular to the midplane of the slit perpendicular to it.
  Eigen::Matrix3d R;

  R << 1, 0                   , 0                ,
       0, cos(slit_roll*M_PI/180.0), -sin(slit_roll*M_PI/180.0),
       0, sin(slit_roll*M_PI/180.0), cos(slit_roll*M_PI/180.0) ;

  Eigen::Vector3d slit_acc = R*g_ - g_;

  middle.addConstraint(mav_trajectory_generation::derivative_order::POSITION, slit_pos);
  middle.addConstraint(mav_trajectory_generation::derivative_order::ACCELERATION, slit_acc);
  vertices.push_back(middle);
```
 The second waypoint(middle vertex) corresponds to the mid-point of the slit. For the quadrotor to pass through the slit the plane of the quadrotor should be perpendicular to the plane of the slit. To ensure this the acceleration vector at the point of slit traversal has to be oriented perpendicular to the plane passing through the midpoint of the slit and perpendicular to it. 

***

```cpp
  //The last waypoint has been determined using trial and error to obtain the best performance for
  //slit traversal. The objectove is to bring the quadrotor to rest in a smooth manner.
  Eigen::Vector3d final_vel(0.0,0.0,0.0);
  Eigen::Vector3d final_pos(8.0,0.0,10.0);

  end.makeStartOrEnd(final_pos, derivative_to_optimize); 
  end.addConstraint(mav_trajectory_generation::derivative_order::VELOCITY, final_vel);
  vertices.push_back(end);
```
The third waypoint(end vertex) is selected for bringing the quadrotor to a stop smoothly. This waypoint has been obtained through trial and error to ensure best performance. 
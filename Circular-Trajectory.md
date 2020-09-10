Circular trajectory would be the most straightforward maneuver that can be executed, but it does have the capability to take the quadrotor to extreme operating flight regimes. A quadrotor executing a circular maneuver requiring high centripetal forces needs significant amount of roll and pitch angles to generate those forces. Not only the physical magnitude of these angles but also the rate at which these angles change can be significant. As such executing fast and tight circular maneuvers may not have any practical applications but it can serve as an important test for the agility and maneuverability of a quadrotor. 
## Trajectory Parameters
The parameter file for the circular trajectory is given in [link](https://github.com/abhip64/Agile-Quadrotor/blob/0339b993d59925aa67d84c90f0dd4de97cd635e8/maneuvers/config/maneuver_select.cpp). The major parameters pertaining to circular motion are:
* circle_radius - Radius of the Circular trajectory
* circle_angvel - Angular velocity along the trajectory
* circle_rev    - Number of revolutions of the circle to be executed
* circle_height - Height at which the circular trajectory has to be executed

***

## Trajectory Generation
The code snippet for circular trajectory generation is in the given [link](https://github.com/abhip64/Agile-Quadrotor/blob/0339b993d59925aa67d84c90f0dd4de97cd635e8/maneuvers/src/circle_maneuver.cpp#L47). 
```cpp
void circle_traverse::trajectory_generator(double time)
{
  //Circular trajectory generation is quite straightforward and is done using the parametric equation of the circle.
  target_position     << circle_radius*sin(circle_ang_velocity*time), circle_radius*cos(circle_ang_velocity*time), circle_height;
  
  //The velocity, acceleration and jerk along the trajectory can be appropriately obtained by differentiating the 
  //parametric equation for position of the circle. 
  
  target_velocity     << cos(circle_ang_velocity*time), -sin(circle_ang_velocity*time), 0;
  target_velocity     *= circle_radius*circle_ang_velocity;

  target_acceleration << sin(circle_ang_velocity*time), cos(circle_ang_velocity*time), 0;
  target_acceleration *= -circle_radius*circle_ang_velocity*circle_ang_velocity;

  target_jerk          = -target_velocity*circle_ang_velocity*circle_ang_velocity;

  //The method of calculation of the angular velocity is described in detail in the github wiki. 
  target_angvel        = calculate_trajectory_angvel();

  //Yaw is calculated to ensure that the quadrotor always aligns itself to the direction of motion. The front of
  //the quadrotor is 90 degree offset from the 0 degree yaw direction of the controller. Thus an additional
  //offset term is required.  
  target_yaw           = atan2(target_position(1),target_position(0)) - M_PI/2.0;
}

```
The method for trajectory generation is quite straightforward. The function takes the time from the start of the trajectory generation service as its input and uses the parametric equation, radius and angular velocity of the circle to determine the target position. The parametric equation for the circle is given by:
<p align="center">
<img src="https://latex.codecogs.com/png.latex?\large&space;(x,y)&space;=&space;(rsin(\omega&space;t),&space;rcos(\omega&space;t))" title="\large (x,y) = (rsin(\omega t), rcos(\omega t))" />  
</p>
where r is the radius of the circle, <img src="https://latex.codecogs.com/png.latex?\omega" title="\omega" /> is the angular velocity and t is the input time. The height of the circular trajectory from the ground is fixed and is determined from the parameter file.
The target velocity, acceleration and jerk along the trajectory is determined by differentiating the parametric equation appropriately. 
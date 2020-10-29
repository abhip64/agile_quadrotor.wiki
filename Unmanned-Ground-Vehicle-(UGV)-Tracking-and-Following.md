The objective of this maneuver is to track a UGV and follow the vehicle at a specified height. This maneuver can have practical applications for closely following a target ground vehicle. The major application of the algorithm that I can think of would be in the perspective of a heterogeneous cooperative swarm consisting of a single UGV and multiple UAV's. The UGV can serve as a mother ship from which the UAV's can take off. The UGV can also serve as a hub for charging or battery replacement of the UAV's. Heteregeneous swarm of UGV and UAV's could potentially solve some of the major issues associated with a homogeneous swarm. UGV's have mobility limitations and need large amount of time for carrying out surveillance of a given area. But they can be made bulky and can be made to house enough energy for extending the duration of the mission. Whereas a UAV can traverse over large patches of rough terrain with relative ease and can carry out mapping and surveillance operations at a much faster pace. But they suffer from the fundamental limitation of shortage of onboard energy. A cooperative UAV-UGV swarm could solve the issue where the fast-paced mapping/surveillance can be carried out by the UAV and enough energy for extending the mission duration can be provided by the UGV.  
***
## Trajectory Parameters
The parameter file for the circular trajectory is given in [link](https://github.com/abhip64/agile_quadrotor/blob/master/maneuvers/config/maneuver_param.yaml). The major parameters pertaining to this maneuver are:
* ugv_follow_velocity - The mean velocity used for the calculation of the intersection time between the quadrotor and UGV. Increasing this value will cause the quadrotor to catch up to the UGV at a faster rate. A faster rate of approach can lead to instability.
* hover_height - The height at which the quadrotor follows the UGV. 
* ugv_land_init - This parameter can be set for initiating landing manuever on the UGV. If set to 1 then landing is attempted. If set to 0 then the quadrotor follows the UGV at the hover_height.

***
## Trajectory Generation

The UGV tracking and following code implemented has a very simple structure. The tracking implemented here is uncooperative i.e. the UGV does not slow down for the approaching UAV. Such a situation can be plausible when there are multiple UAV's operating out of a single UGV and slowing down for each landing UAV could slow down the mission. Now lets discuss some aspects of the algorithm in detail. An overall idea of the algorithm is given in the picture given below.  
<p align="center">
<img src="https://github.com/abhip64/agile_quadrotor/blob/master/auxiliary_files/pictures/ugv_ros_overview.png"/>
</p>
The maneuver is divided into two phases. In phase 1, the UAV tries to catch up to the UGV. For this the UAV has to have an idea of the rough position of the UGV. The UGV publishes/broadcasts its rough position. This data is fed into a Kalman Filter onboard the UAV, which is used to predict the position, velocity, acceleration and attitude of the vehicle. Using this data, the UAV determines an interception trajectory with the UGV which is continually updated taking into account the variations of motion of the UGV. Phase 1 algorithm is illustrated in the picture given below.  
<p align="center">
<img src="https://github.com/abhip64/agile_quadrotor/blob/master/auxiliary_files/pictures/Phase_2_algo.png"/>
</p>
 The UAV has an onboard camera. Once the UAV's camera view encompasses the UGV and the April Tag fixed to the top of the UGV is visible, position of the tag in the camera frame is obtained using apriltag_ros package. Thus now the Kalman filter has two position data on which it can work on i.e. the rough position data published by the UGV and the position data obtained from the apriltag package with higher confidence. Phase 2 is initiated when the UAV comes within a specified distance of the ground vehicle. Then the UAV starts tracking the vehicle at a fixed distance from the ground. If there are sudden changes in the position of the UGV and the camera loses track of the vehicle then the manuever falls back to phase 1 and the interception trajectories are further calculated. Phase 2 algorithm is illustrated in the picture given below.
<p align="center">
<img src="https://github.com/abhip64/agile_quadrotor/blob/master/auxiliary_files/pictures/Phase_2_algo.png"/>
</p>
Camera pipeline is shown in the picture given below.
<p align="center">
<img src="https://github.com/abhip64/agile_quadrotor/blob/master/auxiliary_files/pictures/ros_camera_pipeline.jpg" width="600" height="150"/>
</p>

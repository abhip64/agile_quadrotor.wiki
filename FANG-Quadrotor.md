## Major Specifications
* **Mass** - 0.95kg
* **Expected Hover Flight Time** - 9min
* **Thrust to Weight Ratio** - 6:1
***

## Components

### Low Level Flight Controller
Low-Level controller/autopilot deals with the task of controlling the attitude, position and
trajectory of a quadrotor. It can also take higher-level trajectory commands from a companion
computer. **Pixhawk 2.4.8** controller is chosen due to its availability, low cost, high
usage for research and large user base. Moreover, Pixhawk and its associated codebase is
open-source allowing for required modifications. 
### High Level Flight Controller
In order to gain situational awareness for obstacle avoidance and for accurate positional
tracking additional camera based systems have to be added. The low level controller does
not have sufficient computational capability to carry out image processing. An additional higher level computer has to be added to provide higher level control inputs to the lower level
controller based on the inputs from the camera device. Based on the processing capability and the price, **NVIDIA Jetson Nano** has been selected. Features of **NVidia Jetson Nano** are:
* It has a 128 core GPU which is capable of providing hardware acceleration to image processing. 
* Most depth mapping camera provides support for making use of the NVIDIA GPU for
accelerating workflow. 
* It is also capable of running multiple neural networks in parallel for
applications like image classification, object detection, segmentation, and speech processing.

### Motors
Outrunner type Brushless DC Motor(BLDC) is most commonly used for multirotors due to
their smaller size, higher torque, durability, lower costs. **T-Motor F40 PRO III** has been
selected for this project.

### Electronic Flight Controller (ESC)
The basic function of an ESC is to control the speed of motors based on the PWM signal
that autopilots send. For this project, the selected ESC is the **Emax Formula 32**. Features of the ESC are:
* Can sustain maximum current of 45A and burst current of 55A
* It supports DSHot1200 protocol

### Indoor Positioning System
Quadrotors with trajectory tracking or waypoint navigation objectives need a way to determine
it’s position; either globally (latitude, longitude and altitude) or with respect to a local reference
frame. Most quadrotors in use today have GPS, which enables them to determine their position
in a global frame. In the current project, the use of GPS for localization is not possible. GPS cannot be used for
indoor localization due to the following problems :
* GPS signals can get reflected from buildings, walls, roofs, and trees. This can cause
signals to travel extra distance leading to an error in distance calculation. This results in
a phenomenon called multipath interference
* GPS constitutes UHF band of signals of frequency 1575.42 MHz. There are more
potential sources of UHF interference indoors  

Computer vision systems coupled with IMU odometry is the most ideal for localization in the setup of the current problem. For urban and wilderness search and
rescue mission it is not feasible to have an external reference like an infrared emitter, external set of camera etc for providing an absolute reference. All the required
localization systems have to be placed onboard. Moreover, commercially available external localization systems are very costly and will not be within the budget of my project.
Based on the requirements **Intel Realsense T265** was chosen. The features of the obtained camera were:
* **T265** uses inputs from dual fisheye cameras (OV9282), and an IMU
(BMI055) along with processing capabilities from the Movidius MA215x ASIC in order to provide the host system 6DoF poses
* Availability of onboard processing. Thus does not make use of processing power of onboard computer
* The camera has a very high field of view of 173deg, making it highly effective in
tracking features without losing track of them.
* It has a global shutter making it suitable for applications involving quick robot
motion.
* The camera can provide pose output even under the case of partial occlusion.
* It has the capability to distinguish its motion from the motion of objects in its field
of view.
* Both the camera outputs can be accessed and can be used for other image processing
tasks.
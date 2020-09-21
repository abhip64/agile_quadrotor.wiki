ROS installation is done by following the steps given in http://wiki.ros.org/kinetic/Installation/Ubuntu.
I have chosen ROS Kinetic for installation and the same is given in the steps below as it is the recommended version for Ubuntu 16.04.
If you have a different version of Ubuntu please check the recommended ROS version. 
 It would be best practice to follow the latest steps that are given in the ROS wiki as the security key can get updated. When using the steps given in ROS wiki make sure to install the **Desktop-Full Install** option.

```shell
sudo sh -c 'echo "deb http://packages.ros.org/ros/ubuntu $(lsb_release -sc) main" > /etc/apt/sources.list.d/ros-latest.list'

sudo apt-key adv --keyserver 'hkp://keyserver.ubuntu.com:80' --recv-key C1CF6E31E6BADE8868B172B4F42ED6FBAB17C654

curl -sSL 'http://keyserver.ubuntu.com/pks/lookup?op=get&search=0xC1CF6E31E6BADE8868B172B4F42ED6FBAB17C654' | sudo apt-key add -

sudo apt-get update

sudo apt-get install ros-kinetic-desktop-full
```
It is to be noted that carrying out **Desktop-Full Install** also installs the default Gazebo version 7.0.0 which comes along with ROS Kinetic. No need to separately install Gazebo.

```shell
echo "source /opt/ros/kinetic/setup.bash" >> ~/.bashrc
source ~/.bashrc
```

```shell
sudo apt install python-rosdep python-rosinstall python-rosinstall-generator python-wstool build-essential

sudo apt install python-rosdep

sudo rosdep init

rosdep update
```

Now for setting up Catkin build environment for building the ROS package, the installation instructions are taken from https://catkin-tools.readthedocs.io/en/latest/installing.html.

```shell
sudo sh -c 'echo "deb http://packages.ros.org/ros/ubuntu `lsb_release -sc` main" > /etc/apt/sources.list.d/ros-latest.list'

wget http://packages.ros.org/ros.key -O - | sudo apt-key add -

sudo apt-get update

sudo apt-get install python-catkin-tools
```

For setting up the catkin work environment

```shell
mkdir -p ~/catkin_ws/src
cd ~/catkin_ws
catkin build
```

If catkin build successfully completes then catkin environment has been built. After that add the below line to your bashrc file.

```shell
source ~/catkin_ws/devel/setup.bash
```

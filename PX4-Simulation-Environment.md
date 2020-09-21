PX4 Software in the Loop Simulation Environment implemented in Gazebo is a great tool for implementing and testing out various new control/trajectory generation algorithms without the fear of damaging any hardware. There are several great online tutorials availbale explaining the installation of the PX4 SITL in Ubuntu. Some of the tutorials that I followed are https://darienmt.com/autonomous-flight/2018/11/18/installing-px4-sitl-gazebo.html, https://dev.px4.io/v1.9.0/en/setup/dev_env_linux.html, https://dev.px4.io/v1.9.0/en/setup/building_px4.html, https://github.com/PX4/sitl_gazebo, https://github.com/mavlink/mavros/blob/master/mavros/README.md etc. In the PX4 official site scripts are provided which automate the installation. But those scripts include installation of ROS and Gazebo too. It would be much easier if you can manipulate the scripts according to your own needs. I will outline the steps that I have used for installation.

```shell
sudo usermod -a - G dialout $USER
sudo apt-get remove modemmanager
```
```shell
sudo apt-get install genromfs exiftool
sudo apt-get install python-argparse python-empy
```
```shell
pip install --upgrade pip
pip install pandas jinja2 pyserial cerberus
pip install pyulog
pip install numpy toml
```
In the home directory

```shell
wget http://www.eprosima.com/index.php/component/ars/repository/eprosima-fast-rtps/eprosima-fast-rtps-1-5-0/eprosima_fastrtps-1-5-0-linux-tar-gz -O eprosima_fastrtps-1-5-0-linux.tar.gz
tar -xzf eprosima_fastrtps-1-5-0-linux.tar.gz eProsima_FastRTPS-1.5.0-Linux/
tar -xzf eprosima_fastrtps-1-5-0-linux.tar.gz requiredcomponents
tar -xzf requiredcomponents/eProsima_FastCDR-1.0.7-Linux.tar.gz
```

```shell
cd eProsima_FastCDR-1.0.7-Linux; ./configure --libdir=/usr/lib; make -j2; sudo make install
cd ..
cd eProsima_FastRTPS-1.5.0-Linux; ./configure --libdir=/usr/lib; make -j2; sudo make install
cd ..
rm -rf requiredcomponents eprosima_fastrtps-1-5-0-linux.tar.gz
```
```shell
sudo apt-get install libprotobuf-dev libprotoc-dev protobuf-compiler libeigen3-dev libxml2-utils python-rospkg python-jinja2
sudo apt-get install libgstreamer-plugins-base1.0-dev gstreamer1.0-plugins-bad gstreamer1.0-plugins-base gstreamer1.0-plugins-good gstreamer1.0-plugins-ugly -y
sudo apt-get install ros-kinetic-mavros ros-kinetic-mavros-extras
```

```shell
wget https://raw.githubusercontent.com/mavlink/mavros/master/mavros/scripts/install_geographiclib_datasets.sh
./install_geographiclib_datasets.sh
```
Now finally cloning the PX4 firmware. I have used PX4 V1.9.0 for installation.
```shell
mkdir -p ~/src
cd ~/src
git clone https://github.com/PX4/Firmware.git
cd Firmware
git tag -l
git checkout v1.9.0
make px4_sitl_default gazebo
```
If the compilation happens without any error then the installation is successful. Otherwise determine the packages which are mentioned as missing and install them and try again.  
In order to get PX4 working along with ROS add the following lines to your bashrc file. Do ensure that the paths match to the location where 
you have installed PX4.
```shell
source ~/src/Firmware/Tools/setup_gazebo.bash ~/src/Firmware ~/src/Firmware/px4_sitl_default
export ROS_PACKAGE_PATH=$ROS_PACKAGE_PATH:~/src/Firmware
export ROS_PACKAGE_PATH=$ROS_PACKAGE_PATH:~/src/Firmware/Tools/sitl_gazebo
```



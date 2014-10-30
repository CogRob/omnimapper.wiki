## Dependencies

### GTSAM

**Version 3.0.0**

GTSAM can be obtained from [this website](https://collab.cc.gatech.edu/borg/gtsam/).  Download it and extract the files.  Set it up with the following:

* `mkdir build`
* `cd build`
* `cmake ..`
* `make -j4`
* `sudo make install`

### PCL

**Version 1.7, or see below**

PCL is available on [github](https://github.com/PointCloudLibrary/pcl/tree/pcl-1.7.1).  Installation instructions are available at [pointclouds.org](www.pointclouds.org) .  Organized edges are only available in the master branch.  [This fork](https://github.com/atrevor/pcl) includes some additional features for planar landmarks.  You will need to build it against GTSAM's version of Eigen, which has some custom patches.

* `git clone https://github.com/PointCloudLibrary/pcl.git`
* `git checkout tags/pcl-1.7.1`
* `cd pcl`
* `mkdir build`
* `cd build`

_Modify to reflect the path to your gtsam directory:_
* `cmake -DEIGEN_INCLUDE_DIR="~/software/gtsam-3.0.0/gtsam/3rdparty/Eigen" ..`
* `make -j4`

### Additional Packages

Google Perf Tools
`sudo apt-get install libgoogle-perftools-dev`

### Build OmniMapper

You can now build this package.

* `mkdir build`
* `cd build`
* `cmake -DEIGEN_INCLUDE_DIR="~/software/gtsam-3.0.0/gtsam/3rdparty/Eigen" ..`
* `make -j4`

### ROS

**Version: Hydro**

### pcl_conversions

You'll need the pcl_conversions package from [https://github.com/ros-perception/pcl_conversions/tree/hydro-devel](https://github.com/ros-perception/pcl_conversions/tree/hydro-devel)


### OmniMapper ROS

Add the omnimapper/ros directory to your ROS_PACKAGE_PATH:
`export ROS_PACKAGE_PATH=/home/user/omnimapper/ros/:${ROS_PACKAGE_PATH}`

`roscd omnimapper_ros`

`rosmake`

You should now be ready to run!
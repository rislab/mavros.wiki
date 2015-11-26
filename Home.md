To build this package, you'll need a ROS package that exports the c_library headers from mavlink.
 
1. In the same sandbox, pull the external/mavlink repo and checkout the feature/point_to_custom_mavlink branch  
2. Install catkin tools <https://catkin-tools.readthedocs.org/en/latest/installing.html>  
3. Set the config options  
    `catkin config --install`  
    `catkin config --cmake-args -DMAVLINK_DIALECT=cmu_mavlink`  
4. Build!  
    `catkin build`
The purpose of this project is to generate a set of standardized ROS messages suitable for diverse underwater applications.

### Related packages

We have a small (and growing) set of packages that are already using the proposed messages:

* acoustic_msgs/Dvl.msg
  * Fork of WHOI's Gazebo plugin:  
  * Fork of WHOI's rviz plugin: 

* acoustic_msgs/SonarImage.msg:
  * Driver for a Blueprint Oculus M1200d: 
  * NPS's sonar simulation Gazebo plugin:
  * utility node for converting a SonarImage into an Image (for visualization with rqt): 

* acoustic_msgs/SonarRanges.msg
  * =( None yet, but a fork of WHOI's Kongsberg and Norbit drivers would be simple given how closely the proposed message is derived from the definitions in ds_msgs.


### Telecon notes
* [2021-03-04](20210304_telecon)
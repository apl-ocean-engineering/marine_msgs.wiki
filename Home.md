The purpose of this project is to generate a set of standardized ROS messages suitable for diverse underwater applications.

### Related packages

We have a small (and growing) set of packages that are already using the proposed messages:

* acoustic_msgs/Dvl.msg
  * Fork of WHOI's Gazebo plugin:  https://gitlab.com/apl-ocean-engineering/ds_sim/-/tree/hydrographic_msgs (use hydrographic_msgs branch)
  * rviz plugin forked/extracted from WHOI's repo: https://gitlab.com/apl-ocean-engineering/dvl_rviz_plugins

* acoustic_msgs/SonarImage.msg:
  * Driver for a Blueprint Oculus M1200d: https://gitlab.com/apl-ocean-engineering/oculus_sonar_ros
  * NPS's forward looking sonar Gazebo plugin: https://github.com/Field-Robotics-Lab/dave/wiki/Multibeam-Forward-Looking-Sonar
  * utility node for converting a SonarImage into a sensor_msgs/Image (for visualization with rqt): https://github.com/apl-ocean-engineering/libdraw_sonar

* acoustic_msgs/SonarRanges.msg
  * =( None yet, but a fork of WHOI's Kongsberg and Norbit drivers would be simple given how closely the proposed message is derived from the definitions in ds_msgs.


### Telecon notes
* [2021-03-04](20210304_telecon)
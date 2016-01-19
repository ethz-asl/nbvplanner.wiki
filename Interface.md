The planner is called via a service. To embed the planner in your own c++ project add the following snipplet:

```cpp
#include <ros/ros.h>
#include <nbvplanner/nbvp_srv.h>

...

int iteration = 0;
while (ros::ok()) {
  nbvplanner::nbvp_srv planSrv;
  planSrv.request.header.stamp = ros::Time::now();
  planSrv.request.header.seq = iteration;
  planSrv.request.header.frame_id = ros::this_node::getNamespace();
  if (ros::service::call("nbvplanner", planSrv)) {

      ...

      // Process the computed path in planSrv.response.path to make
      // the robot track it

      ...

      iteration++;
    }
  } else {
    ROS_WARN_THROTTLE(1, "Planner not reachable");
    ros::Duration(1.0).sleep();
  }
}
```

#### Subscribed Topics
* `disparity` ([stereo_msgs/DisparityImage](http://docs.ros.org/api/stereo_msgs/html/msg/DisparityImage.html)) - disparity image to subscribe to.
* `pointcloud` ([sensor_msgs/PointCloud2](http://docs.ros.org/api/sensor_msgs/html/msg/PointCloud2.html)) - pointcloud to subscribe to.
* `pointcloud_throttled` ([sensor_msgs/PointCloud2](http://docs.ros.org/api/sensor_msgs/html/msg/PointCloud2.html)) - pointcloud to subscribe to, throtteling with time constant defined by the parameter *pcl_throttle*.
* `cam0/camera_info` ([sensor_msgs/CameraInfo](http://docs.ros.org/api/sensor_msgs/html/msg/CameraInfo.html)) - left camera info.
* `cam1/camera_info` ([sensor_msgs/CameraInfo](http://docs.ros.org/api/sensor_msgs/html/msg/CameraInfo.html)) - right camera info.
* `pose` ([geometry_msgs/PoseStamped](http://docs.ros.org/api/geometry_msgs/html/msg/PoseStamped.html)) - vehicle pose.
* `peer_pose_1` ([geometry_msgs/PoseStamped](http://docs.ros.org/api/geometry_msgs/html/msg/PoseStamped.html)) - vehicle pose of peer agent 1 (if applicable).
* `peer_pose_2` ([geometry_msgs/PoseStamped](http://docs.ros.org/api/geometry_msgs/html/msg/PoseStamped.html)) - vehicle pose of peer agent 2 (if applicable).
* `peer_pose_3` ([geometry_msgs/PoseStamped](http://docs.ros.org/api/geometry_msgs/html/msg/PoseStamped.html)) - vehicle pose of peer agent 3 (if applicable).
* `/evasionSegment` ([multiagent_collision_check::Segment](https://github.com/ethz-asl/nbvp_planning/blob/master/multiagent_collision_check/msg/Segment.msg)) - path segments of peer agents for collision avoidance (never needs remaping).

#### Published Topics
* `octomap_occupied` ([visualization_msgs/MarkerArray](http://docs.ros.org/api/visualization_msgs/html/msg/MarkerArray.html)) - marker array showing occupied octomap cells, colored by z.
* `octomap_free` ([visualization_msgs/MarkerArray](http://docs.ros.org/api/visualization_msgs/html/msg/MarkerArray.html)) - marker array showing free octomap cells, colored by z.
* `octomap_full` ([octomap_msgs/Octomap](http://docs.ros.org/indigo/api/octomap_msgs/html/msg/Octomap.html)) - octomap with full probabilities.
* `octomap_binary` ([octomap_msgs/Octomap](http://docs.ros.org/indigo/api/octomap_msgs/html/msg/Octomap.html)) - octomap with binary occupancy - free or occupied, taken by max likelihood of each node.
* `inspectionPath` ([visualization_msgs/Marker](http://docs.ros.org/api/visualization_msgs/html/msg/Marker.html)) - visualization markers for display in rviz.

#### Services
* `reset_map` ([std_srvs/Empty](http://docs.ros.org/indigo/api/std_srvs/html/srv/Empty.html)) - clear the map.
* `publish_all` ([std_srvs/Empty](http://docs.ros.org/indigo/api/std_srvs/html/srv/Empty.html)) - publish all the topics in the above section.
* `get_map` ([octomap_msgs/GetOctomap](http://docs.ros.org/indigo/api/octomap_msgs/html/srv/GetOctomap.html)) - returns binary octomap message.
* `save_map` ([volumetric_msgs/SaveMap](https://github.com/ethz-asl/volumetric_mapping/blob/master/volumetric_msgs/srv/SaveMap.srv)) - save map to the specified `file_path`.
* `load_map` ([volumetric_msgs/LoadMap](https://github.com/ethz-asl/volumetric_mapping/blob/master/volumetric_msgs/srv/LoadMap.srv)) - load map from the specified `file_path`.
* `nbvplanner` ([nbvplanner/nbvp_srv](https://github.com/ethz-asl/nbvp_planning/blob/master/nbvplanner/srv/nbvp_srv.srv)) - plan the next step.

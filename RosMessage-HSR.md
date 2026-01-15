# ROS 2 Messages for Controlling HSR

An operated robot is Toyota HSR.  
https://github.com/ToyotaResearchInstitute/hsr_description  
https://github.com/ToyotaResearchInstitute/hsr_meshes  

Operate the robot by subscribing and publishing ROS 2 topics in the table below.

| No | Topic Name | Direction | Message Type | Description |
|:--:| ------------------- |:------:| --------------- | -------|
| 1  | /hsrb/command_ve<br>locity | ROS ⇒ | geometry_msgs/<br>Twist | To move Base (base_footprint) of Robot |
| 2  | /hsrb/head_trajector<br>y_controller/command | ROS ⇒ | trajectory_msgs/<br>JointTrajectory | To move Head <br>(head_pan_joint, head_tilt_joint) |
| 3  | /hsrb/arm_trajectory<br>_controller/command | ROS ⇒ | trajectory_msgs/<br>JointTrajectory | To move Arm <br>(arm_lift_joint, arm_flex_joint, arm_roll_joint,<br> wrist_flex_joint, wrist_roll_joint) |
| 4  | /hsrb/gripper_controller/command | ROS ⇒ | trajectory_msgs/<br>JointTrajectory | To move Gripper <br>(hand_l_proximal_joint, hand_r_proximal_joint) |
| 5  | /hsrb/joint_states | SIGVerse ⇒ | sensor_msgs/<br>JointState | State of joints |
| 6  | /hsrb/base_scan | SIGVerse ⇒ | sensor_msgs/<br>LaserScan | Value of Laser range sensor |
| 7  | /hsrb/head_rgbd_sens<br>or/rgb/image_raw | SIGVerse ⇒ | sensor_msgs/<br>Image | Image of Xtion rgb camera |
| 8  | /hsrb/head_rgbd_sens<br>or/rgb/camera_info | SIGVerse ⇒ | sensor_msgs/<br>CameraInfo | CameraInfo of Xtion rgb camera |
| 9  | /hsrb/head_rgbd_sens<br>or/depth_registered/<br>image_raw | SIGVerse ⇒ | sensor_msgs/<br>Image | Image of Xtion depth camera |
| 10 | /hsrb/head_rgbd_sens<br>or/depth_registered/<br>camera_info | SIGVerse ⇒ | sensor_msgs/<br>CameraInfo | CameraInfo of Xtion depth camera |
| 11 | /hsrb/head_center_ca<br>mera/image_raw | SIGVerse ⇒ | sensor_msgs/<br>Image | Image of the head camera |
| 12 | /hsrb/head_center_ca<br>mera/camera_info | SIGVerse ⇒ | sensor_msgs/<br>CameraInfo | CameraInfo of the head camera |
| 13 | /hsrb/hand_camera/im<br>age_raw | SIGVerse ⇒ | sensor_msgs/<br>Image | Image of the hand camera |
| 14 | /hsrb/hand_camera/ca<br>mera_info | SIGVerse ⇒ | sensor_msgs/<br>CameraInfo | CameraInfo of the hand camera |
| 15 | /hsrb/head_l_stereo_ca<br>mera/image_rect_color | SIGVerse ⇒ | sensor_msgs/<br>Image | Image of the left stereo camera |
| 16 | /hsrb/head_l_stereo_ca<br>mera/camera_info | SIGVerse ⇒ | sensor_msgs/<br>CameraInfo | CameraInfo of the left stereo camera |
| 17 | /hsrb/head_r_stereo_ca<br>mera/image_rect_color | SIGVerse ⇒ | sensor_msgs/<br>Image | Image of the right stereo camera |
| 18 | /hsrb/head_r_stereo_ca<br>mera/camera_info | SIGVerse ⇒ | sensor_msgs/<br>CameraInfo | CameraInfo of the right stereo camera |

**Note:** SIGVerse ⇒: SIGVerse to User's ROS Node, ROS ⇒: User's ROS Node to SIGVerse

Furthermore, the TF information of robots is distributed at a regular interval.

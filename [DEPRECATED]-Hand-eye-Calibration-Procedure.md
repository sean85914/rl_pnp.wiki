* Hardware
  * Unload the gripper and equip the calibration board

* Software
  * roslaunch arm_operation ur5_real.launch robot_ip:=192.168.50.11 tool_length:=0.0
  * roslaunch realsense2_ros rs_rgbd.launch camera:=camera
  * roslaunch apriltags_ros cali_cam1.launch
  * roslaunch hand_eye_calibration fake_tcp_publisher.launch
  * rosrun hand_eye_calibration static_hand_eye_calibration _file_name:=[filename]
  * rosrun hand_eye_calibration get_transform src/hand_eye_calibration/data/[filename].txt

Put the result translation and package://robot_description/urdf/system.urdf.xacro (origin under `joint` with parent `base_link` and child `camera1_link`)

For validation, 
* roslaunch arm_operation ur5_real.launch robot_ip:=192.168.50.11 tool_length:=0.0
* roslaunch apriltags_ros cali_validation.launch
* roslaunch hand_eye_calibration fake_tcp_publisher.launch
* rosrun tf tf_echo fake_tcp tag_0
If the result is good enough, you will see that two frames are close, i.e., translation near zero and quaternion near (0, 0, 0, 1)

To combine the robot arm, use
* roscd hand_eye_calibration/src & python test_calibration.py
In this node, it will subscribe clicked_point, which is published by rviz, after user input (primitive, theta), it will try to make TCP reach the clicked point, you can use this interface to check your calibration result. More importantly, you can use this interface to `fine tune` your camera. For example, you clicked one the center of the object while the TCP try to reach the corner, you can adjust the pose of your camera to make the small red sphere reach will your TCP really reached.
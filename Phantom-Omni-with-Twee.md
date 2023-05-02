### To launch
```bash
roslaunch omni_common omni_twee.launch
```

### Publications
 * /phantom/button [omni_msgs/OmniButtonEvent]
 * /phantom/joint_states [sensor_msgs/JointState]
 * /phantom/pose [geometry_msgs/PoseStamped]
 * /phantom/state [omni_msgs/OmniState]
 * /phantom/twee [omni_msgs/Twee]
 * /rosout [rosgraph_msgs/Log]

### Twee message
int32 twee_button<br>
int32 twee_angle<br>
int32 twee_opening

* twee_angle is between 42 (min) and 60 (max). 
* twee_opening is between 0 and 100. 
Note: Angle is only updated when twee_button = 0.



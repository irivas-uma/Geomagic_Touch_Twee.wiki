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
int32 twee_angle

Notas: twee_angle está entre 42 (mínimo) y 60 (máximo)
El ángulo solo se actualiza cuando no se presiona el botón. 

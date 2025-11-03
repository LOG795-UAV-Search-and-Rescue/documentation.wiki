
# ROS2 Integration (Optional)

This page explains how to optionally integrate the drone and rover localization system into **ROS2** for visualization, logging, and advanced robotics workflows.

> ROS2 is **not required** for this project's base functionality. This page is for advanced users who want to visualize odometry in RViz or integrate autonomy stacks.*

---

## Overview

Component | Function
---|---
VOXL Drone | Sends VIO-based pose over UDP
Jetson Rover | Can also transmit pose or receive commands
Laptop/ROS2 Machine | Receives pose → Publishes to `/odom` in ROS2

---

## ROS2 Requirements

Install ROS2 Humble or Foxy on your machine.

**Ubuntu 22.04 (recommended)**:

```bash
sudo apt update && sudo apt install ros-humble-desktop
```

Source ROS2:

```bash
source /opt/ros/humble/setup.bash
```

---

## UDP Receiver → ROS2 Odometry Publisher

Create a ROS2 workspace:

```bash
mkdir -p ~/voxl_ros_ws/src
cd ~/voxl_ros_ws
```

Create package:

```bash
ros2 pkg create voxl_odometry --build-type python --dependencies rclpy nav_msgs geometry_msgs
```

---

### Node: `udp_to_odom.py`

Place in `voxl_odometry/voxl_odometry/udp_to_odom.py`:

```python
import socket
import rclpy
from rclpy.node import Node
from nav_msgs.msg import Odometry
from geometry_msgs.msg import Pose, Point, Quaternion

UDP_PORT = 5005

class OdomNode(Node):
    def __init__(self):
        super().__init__('voxl_udp_odom')
        self.sub = socket.socket(socket.AF_INET, socket.SOCK_DGRAM)
        self.sub.bind(("0.0.0.0", UDP_PORT))
        self.pub = self.create_publisher(Odometry, "/odom", 10)
        self.timer = self.create_timer(0.01, self.read_udp)

    def read_udp(self):
        try:
            data, _ = self.sub.recvfrom(1024)
            parts = data.decode().strip().split(',')
            ts, x, y, q, reset = parts[:5]

            msg = Odometry()
            msg.header.stamp = self.get_clock().now().to_msg()
            msg.header.frame_id = "map"

            msg.pose.pose.position = Point(float(x), float(y), 0.0)
            msg.pose.pose.orientation = Quaternion(w=1.0)  # 2D, no rotation used

            self.pub.publish(msg)
        except:
            pass

def main():
    rclpy.init()
    node = OdomNode()
    rclpy.spin(node)
    node.destroy_node()
    rclpy.shutdown()

if __name__ == "__main__":
    main()
```

---

## Build & Run

Build:

```bash
cd ~/voxl_ros_ws
colcon build
source install/setup.bash
```

Run the node:

```bash
ros2 run voxl_odometry udp_to_odom
```

---

## Visualize in RViz2

```bash
rviz2
```

Add display:

Odometry  
Axes  
Path *(optional)*  

Set **Fixed Frame** → `map`

---

## Final Result

You will see:

- Drone position updating live in RViz  
- Reset events handled smoothly  
- Path trail following movement  

---

## Notes

- ROS2 integration allows expansion into autonomy (Nav2, SLAM, etc.)
- Can be extended to publish rover pose as well
- Add smoothing filters like EKF2 if needed

---

## Next Steps

Feature | Status
---|---
RViz visualization | 
Rover odom bridge | Optional
Nav2 integration | Future
Multi-agent mapping | Stretch goal

---


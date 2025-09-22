# ROS 2 — Lecture 2 Notes



## Table of contents

1. [Publisher/Subscriber code](#publishersubscriber-code)
2. [Node commands](#node-commands)
3. [Renaming nodes at runtime](#renaming-nodes-at-runtime)
4. [Symlink install (fast dev mode)](#symlink-install-fast-dev-mode)
5. [rqt and rqt\_graph](#rqt-and-rqt_graph)
6. [ROS 2 Topics](#ros-2-topics)
7. [Commands cheat sheet](#commands-cheat-sheet)
8. [Revision summary](#revision-summary)

---

## Publisher/Subscriber code

### Subscriber — `smartphone.py`

```python
import rclpy
from rclpy.node import Node
from example_interfaces.msg import String

class SmartPhoneNode(Node):
    def __init__(self):
        super().__init__("smartphone")
        self.subscription_ = self.create_subscription(
            String,
            "robot_news",
            self.callback_robot_news,
            10
        )

    def callback_robot_news(self, msg: String):
        self.get_logger().info(msg.data)

def main(args=None):
    rclpy.init(args=args)
    node = SmartPhoneNode()
    rclpy.spin(node)
    rclpy.shutdown()

if __name__ == "__main__":
    main()
```

### Publisher — `robot_news_station.py`

```python
#usr/bin/env python3
import rclpy
from rclpy.node import Node
from example_interfaces.msg import String

class RobotNewsStation(Node):
    def __init__(self):
        super().__init__("robot_news_station")
        self.publisher_ = self.create_publisher(String, "robot_news", 10)
        self.timer_ = self.create_timer(0.5, self.publish_news)
        self.get_logger().info("Robot news station is started")

    def publish_news(self):
        msg = String()
        msg.data = "Hello"
        self.publisher_.publish(msg)

def main(args=None):
    rclpy.init(args=args)
    node = RobotNewsStation()
    rclpy.spin(node)
    rclpy.shutdown()

if __name__ == "__main__":
    main()
```

---

## Node commands

* Autocomplete options: `ros2 <TAB><TAB>`
* List nodes:

  ```bash
  ros2 node list
  ```
* Node info:

  ```bash
  ros2 node info <node_name>
  ```

---

## Renaming nodes at runtime

Avoid running multiple nodes with the same name (causes conflicts). Use remapping:

```bash
ros2 run <package> <node_executable> --ros-args -r __node:=<new_name>
```

or

```bash
ros2 run <package> <node_executable> --ros-args --remap __node:=<new_name>
```

---

## Symlink install (fast dev mode)

```bash
colcon build --packages-select my_py_pkg --symlink-install
```

* Allows changes in Python files under `src/` to take effect immediately (no rebuild required).
* Make sure the Python script is executable:

  ```bash
  chmod +x my_first_node.py
  ```
* ⚠️ This mode can have bugs. Safe option: rebuild with `colcon build`.

---

## rqt and rqt\_graph

* `rqt_graph` provides a visual graph of running nodes, publishers, and subscribers.

Run:

```bash
rqt_graph
```

---

## ROS 2 Topics

* **Definition:** Named bus where nodes exchange messages.
* **Properties:**

  * Unidirectional (publisher → subscriber).
  * Publishers only know they publish to a topic, subscribers only know they listen.
  * Each topic has a message type.
  * Language-agnostic (C++/Python interop).
  * A node can have multiple publishers and subscribers for different topics.

### Inspecting message types

```bash
ros2 interface show example_interfaces/msg/String
```

Output:

```text
string data
```

* `example_interfaces` → package
* `String` → message definition

### Topic commands

* List topics:

  ```bash
  ros2 topic list
  ```
* Echo a topic:

  ```bash
  ros2 topic echo /<topic_name>
  ```

---

## Commands cheat sheet

```text
# Node commands
ros2 node list
ros2 node info <node_name>

# Remap node name at runtime
ros2 run my_py_pkg py_node --ros-args -r __node:=new_name

# Build with symlink install
colcon build --packages-select my_py_pkg --symlink-install

# rqt graph
rqt_graph

# Topic commands
ros2 topic list
ros2 topic echo /robot_news
ros2 interface show example_interfaces/msg/String
```

---

## Revision summary

* Nodes must have unique names → remap with `--ros-args`.
* Symlink install speeds up Python dev, but has caveats.
* `rqt_graph` = quick visualization tool.
* Topics are the backbone of communication in ROS 2.
* Use `ros2 topic echo` to debug publishers without writing a subscriber.

---

*Day 2 — Notes taken on 03/09/2025*


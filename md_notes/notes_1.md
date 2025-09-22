# ROS 2 — Lecture 1 Notes

## Table of contents

1. [Overview](#overview)
2. [Packages](#packages)
3. [Nodes](#nodes)
4. [rcl / rclcpp / rclpy](#rcl--rclcpp--rclpy)
5. [Python node — example & packaging](#python-node--example--packaging)
6. [C++ node — example & CMakeLists](#c-node--example--cmakelists)
7. [Build & Run — colcon / ros2 run](#build--run---colcon--ros2-run)
8. [Quick commands cheat sheet](#quick-commands-cheat-sheet)
9. [Revision checklist](#revision-checklist)
10. [Mermaid flowchart (visual)](#mermaid-flowchart-visual)
11. [Notes / tips & common pitfalls](#notes--tips--common-pitfalls)

---

## Overview

* **ROS 2** organizes code into *packages* which contain *nodes* (executable units).
* Nodes communicate via **Topics, Services, Actions, and Parameters**.
---

## Packages

* **Definition:** Basic unit of organization in ROS 2. Contains code, resources, tests, and metadata.
* **Purpose:** Reusable, versionable, and shareable blocks of functionality.
* **Common build types:** `ament_cmake` (C++), `ament_python` (Python).

### Create a package

```bash
# C++ package
ros2 pkg create my_cpp_pkg --build-type ament_cmake --dependencies rclcpp

# Python package
ros2 pkg create my_py_pkg  --build-type ament_python --dependencies rclpy
```

### Build the workspace

```bash
colcon build
```

### Build a specific package

```bash
colcon build --packages-select my_py_pkg
```

---

## Nodes

* **Definition:** A node is a smallest executable that performs a single responsibility.
* **Design:** One responsibility per node. Keep nodes small and composable.
* **Graph:** Nodes form a runtime graph and communicate.
* **Naming:** Each node must have a unique name in the graph — **two nodes cannot share the same name**.

Communication tools:

* **Topics** — publish/subscribe stream of messages
* **Services** — request/response
* **Actions** — long-running goals with feedback/result
* **Parameters** — runtime configurable values

---

## rcl / rclcpp / rclpy

* **rcl:** Low-level ROS client library (C). Bridges to middleware (DDS).
* **rclcpp:** C++ client library built on `rcl`.
* **rclpy:** Python client library built on `rcl`.

Use `rclcpp` for C++ nodes and `rclpy` for Python nodes. Both call `rcl` under the hood.

---

## Python node — example & packaging

### Example: `my_first_node.py`

```python
#!/usr/bin/env python3

import rclpy
from rclpy.node import Node

class MyNode(Node):
    def __init__(self):
        super().__init__("py_test")   # Node name
        self.counter_ = 0
        self.get_logger().info("Hello World")
        self.create_timer(1.0, self.timer_callback)

    def timer_callback(self):
        self.get_logger().info("Hello " + str(self.counter_))
        self.counter_ += 1


def main(args=None):
    rclpy.init(args=args)
    node = MyNode()
    rclpy.spin(node)
    rclpy.shutdown()

if __name__ == "__main__":
    main()
```

### `setup.py` (minimal entry point)

```python
from setuptools import setup

package_name = 'my_py_pkg'

setup(
    name=package_name,
    version='0.0.0',
    packages=[package_name],
    install_requires=['setuptools'],
    zip_safe=True,
    maintainer='you',
    maintainer_email='you@example.com',
    description='My python ROS2 package',
    license='Apache-2.0',
    tests_require=['pytest'],
    entry_points={
        'console_scripts': [
            'py_node = my_py_pkg.my_first_node:main'
        ],
    },
)
```

### Run

```bash
# build workspace
colcon build --packages-select my_py_pkg
# run node
ros2 run my_py_pkg py_node
```

---

## C++ node — example & CMakeLists

### Example: `src/my_first_node.cpp`

```cpp
#include "rclcpp/rclcpp.hpp"

class MyNode : public rclcpp::Node
{
public:
    MyNode() : Node("cpp_test"), counter_(0)
    {
        RCLCPP_INFO(this->get_logger(), "Node started!");
        timer_ = this->create_wall_timer(
            std::chrono::seconds(1),
            std::bind(&MyNode::timerCallback, this));
    }

private:
    void timerCallback()
    {
        RCLCPP_INFO(this->get_logger(), "Hello %d", counter_);
        counter_++;
    }

    rclcpp::TimerBase::SharedPtr timer_;
    int counter_;
};

int main(int argc, char **argv)
{
    rclcpp::init(argc, argv);
    auto node = std::make_shared<MyNode>();
    rclcpp::spin(node);
    rclcpp::shutdown();
    return 0;
}
```

### `CMakeLists.txt` (minimal)

```cmake
cmake_minimum_required(VERSION 3.8)
project(my_cpp_pkg)

if(CMAKE_COMPILER_IS_GNUCXX OR CMAKE_CXX_COMPILER_ID MATCHES "Clang")
  add_compile_options(-Wall -Wextra -Wpedantic)
endif()

find_package(ament_cmake REQUIRED)
find_package(rclcpp REQUIRED)

add_executable(cpp_node src/my_first_node.cpp)
ament_target_dependencies(cpp_node rclcpp)

install(TARGETS
  cpp_node
  DESTINATION lib/${PROJECT_NAME}
)

ament_package()
```

### Run

```bash
colcon build --packages-select my_cpp_pkg
ros2 run my_cpp_pkg cpp_node
```

---

## Build & Run — colcon / ros2 run

* Build entire workspace: `colcon build`
* Selective build: `colcon build --packages-select <pkg>`
* Run: `ros2 run <package_name> <executable_name>`

  * For Python, `executable_name` is the `console_scripts` entry (e.g. `py_node`).
  * For C++, `executable_name` is the `add_executable` target name (e.g. `cpp_node`).

---

## Quick commands cheat sheet

```text
# Create
ros2 pkg create my_py_pkg --build-type ament_python --dependencies rclpy

# Build
colcon build
colcon build --packages-select my_py_pkg

# Source overlay
source install/setup.bash

# Run
ros2 run my_py_pkg py_node
ros2 run my_cpp_pkg cpp_node

# List packages
ros2 pkg list | grep my_py_pkg

# Node listing
ros2 node list
ros2 node info /py_test

# Topic list
ros2 topic list
ros2 topic echo /topic_name
```

---

## Revision checklist

* [ ] Can create a package (C++ and Python)
* [ ] Understand the role of `setup.py` entry points for Python
* [ ] Write a simple C++ node with a timer and logger
* [ ] Build with `colcon` and run with `ros2 run`
* [ ] Know difference between `rcl`, `rclcpp`, and `rclpy`
* [ ] Remember unique node names requirement

---

## Notes / tips & common pitfalls

* Always **source** the `install/setup.bash` of your workspace after building to populate `ROS_DOMAIN_ID`, `PYTHONPATH`, and executables into your shell: `source install/setup.bash`.
* If you change `setup.py` or `CMakeLists.txt`, rebuild the affected package and re-source.
* Node name collisions: use unique node names or namespace nodes to avoid collisions.
* Debugging: use `ros2 node list`, `ros2 topic list`, `ros2 topic echo`, and `ros2 node info`.
* For rapid testing, use `ros2 run` and `ros2 topic pub` from another terminal.



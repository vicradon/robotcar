# robotcar

A gamepad-driven four-wheeled robot I built in 2022 on **ROS Noetic**, with a Raspberry Pi 4 as the onboard computer and an Arduino Uno running as a ROS node through `rosserial` to drive the motors. It started as a two-wheel chassis, grew into a 4WD platform, and later gained a 2D LiDAR for mapping. SLAM was developed in simulation, and a port to ROS 2 was in progress.

![4WD build with LiDAR](docs/images/03-4wd-lidar-motor-shield.png)

## Architecture

The ROS master runs on a laptop. The laptop reads the gamepad and launches the robot's nodes on the Raspberry Pi over Wi-Fi. The Pi turns gamepad input into a compact direction message and forwards it over USB serial to the Arduino, which drives the four motors and publishes wheel encoder ticks back to ROS.

```mermaid
flowchart LR
    GP[PS3 controller] -->|USB| JOY

    subgraph PC["Laptop (robotpc) · ROS master"]
        JOY["joy_node<br/>/joy"]
        RVIZ[RViz]
    end

    subgraph PI["Raspberry Pi 4 · ROS Noetic"]
        SIMP["joy_simplify.py<br/>/joy → /dpad"]
        SER["rosserial serial_node<br/>/dev/ttyACM0 @ 57600"]
        LID["LiDAR driver<br/>/scan"]
    end

    subgraph ARD["Arduino Uno + Adafruit Motor Shield"]
        FW["rosserial firmware<br/>sub /dpad · pub /left_tick, /right_tick"]
    end

    JOY -- Wi-Fi --> SIMP
    SIMP --> SER
    SER <-->|USB serial| FW
    FW --> M["4 × TT gearmotors"]
    ENC[Wheel encoders] --> FW
    LIDAR[2D LiDAR] -->|USB| LID
    LID -. Wi-Fi .-> RVIZ
```

### Wiring

![Wiring diagram](docs/wiring.svg)

Pi 4, Uno and gearmotor artwork from the [Fritzing parts library](https://github.com/fritzing/fritzing-parts) (CC BY-SA 3.0). LiDAR, motor shield and battery are photos of this robot; the controller is a product photo.

## Hardware

| Part | Used for |
|---|---|
| Raspberry Pi 4 | Onboard computer running ROS Noetic nodes |
| Arduino Uno | Real-time motor control and encoder reading, as a `rosserial` node |
| Adafruit Motor Shield v1 (2× L293D) | Drives four motors independently (final build) |
| L298N dual H-bridge motor driver | Drove the motors directly from the Pi's GPIO (earlier build) |
| 4 × yellow TT hobby gearmotors with wheels | Drive |
| 2D LiDAR (Slamtec RPLIDAR) | Laser scans for mapping, added later |
| Wheel encoder sensors | Left and right wheel ticks for odometry |
| LiPo battery pack | Motor power |
| Acrylic 2WD and 4WD chassis kits | Frame |
| PS3 controller (USB) | Teleoperation |

## How it evolved

| Stage | Build | Control |
|---|---|---|
| 1 | ![Two-wheel chassis](docs/images/01-two-wheel-chassis.png) | Two-wheel chassis with a caster (three wheels) |
| 2 | ![4WD with L298N](docs/images/02-4wd-l298n-raspberry-pi.png) | 4WD chassis, L298N driven from the Pi's GPIO by [`scripts/motors.py`](scripts/motors.py), with left and right motor pairs |
| 3 | ![4WD with LiDAR](docs/images/03-4wd-lidar-motor-shield.png) | Arduino Uno with the Adafruit Motor Shield as a `rosserial` node ([`robotcar-sketches/src/main.cpp`](robotcar-sketches/src/main.cpp)), wheel encoders, and a 2D LiDAR |

Moving motor control from the Pi to the Arduino kept the real-time work (PWM, encoder reads) on a microcontroller and left the Pi free for ROS and the LiDAR.

## ROS interface

| Topic | Type | Publisher → subscriber |
|---|---|---|
| `/joy` | `sensor_msgs/Joy` | `joy_node` → `joy_simplify.py` |
| `/dpad` | `robotcar/DPad` (`int32[] data`) | `joy_simplify.py` → Arduino |
| `/left_tick`, `/right_tick` | `std_msgs/Int32` | Arduino → odometry |
| `/scan` | `sensor_msgs/LaserScan` | LiDAR driver → SLAM / RViz |

`DPad.data` holds seven buttons in a fixed order: forward, right, backward, left, accelerate, decelerate, brake. The firmware turns them into motor commands, steering by stopping the wheels on one side, and changes speed in steps of 5 within the 0 to 255 PWM range.

## Simulation (SLAM in RViz)

Mapping was developed in simulation rather than on the physical car. The [TurtleBot3](https://emanual.robotis.com/docs/en/platform/turtlebot3/simulation/) Burger is a good stand-in: like this car, it is a small differential-drive robot with a 2D LiDAR. Gazebo simulates the robot and its world, `gmapping` builds the map, and RViz shows the laser scans and the map as it grows.

```bash
sudo apt install ros-noetic-turtlebot3 ros-noetic-turtlebot3-simulations ros-noetic-slam-gmapping
export TURTLEBOT3_MODEL=burger

roslaunch turtlebot3_gazebo turtlebot3_world.launch              # simulated robot and world
roslaunch turtlebot3_slam turtlebot3_slam.launch slam_methods:=gmapping   # SLAM + RViz
roslaunch turtlebot3_teleop turtlebot3_teleop_key.launch          # drive it around
```

## Running on the robot

1. Build the workspace on both the laptop and the Pi:
   ```bash
   cd ~/catkin_ws/src && git clone https://github.com/vicradon/robotcar.git
   cd ~/catkin_ws && catkin_make
   ```
2. Flash the Arduino firmware with PlatformIO from `robotcar-sketches/`, after generating the `rosserial` Arduino library so the `robotcar/DPad` header exists.
3. Point the Pi at the laptop's ROS master (see [`setup/setup.sh`](setup/setup.sh), `ROS_MASTER_URI=http://robotpc:11311`) and set the Pi's address in [`launch/main.launch`](launch/main.launch).
4. Plug in the gamepad, then on the laptop:
   ```bash
   roscore &
   roslaunch robotcar main.launch
   ```

## Repository layout

```
launch/main.launch        joy_node on the laptop, joy_simplify + rosserial on the Pi
msg/DPad.msg              compact gamepad message
scripts/joy_simplify.py   /joy → /dpad
scripts/motors.py         earlier L298N driver over Pi GPIO
robotcar-sketches/        PlatformIO project for the Arduino firmware
setup/setup.sh            env loader for remote launch on the Pi
```

## Status

- Built and driven by gamepad on ROS Noetic (2022).
- SLAM with `gmapping` was done in simulation only.
- A port to ROS 2 was started but not finished.

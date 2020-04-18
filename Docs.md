## Table of Contents
- [Robot Characteristics](#Robot-Characteristics)
- [Subscribers](#Subscribers)
- [Services](#Services)
- [Publishers](#Publishers)

# Robot Characteristics

The robot base is 0.4m long and 0.2m wide.

The robot is [Ackermann steered](https://en.wikipedia.org/wiki/Ackermann_steering_geometry). Each axle is 0.26m in length and the distance between axles is 0.3m. The center of the pair of axles is the center of the robot.

# Subscribers

## Control

You can control the robot by publishing to `/sim/control` using the [`swc_msgs/Control.msg`](https://github.com/SoonerRobotics/SCR-SWC-20/blob/master/swc_ws/src/swc_msgs/msg/Control.msg) message.

# Services

## Waypoints

You can request the list of waypoints (as GPS coordinates) at `/sim/waypoints` using the [`swc_msgs/Waypoints.srv`](https://github.com/SoonerRobotics/SCR-SWC-20/blob/master/swc_ws/src/swc_msgs/srv/Waypoints.srv) message.

# Publishers

## GPS

The GPS is published to `/sim/gps` and uses the [`swc_msgs/Gps.msg`](https://github.com/SoonerRobotics/SCR-SWC-20/blob/master/swc_ws/src/swc_msgs/msg/Gps.msg) message. The GPS sensor is located at the center of the back axle. It is updated at ~10 Hz.

## IMU

The IMU is published to `/sim/imu` and uses the [`sensor_msgs/Imu.msg`](http://docs.ros.org/api/sensor_msgs/html/msg/Imu.html) message. The IMU sensor is located at the center of the back axle. It is updated at ~25 Hz.

## LIDAR

The LIDAR is published to `/scan` and uses the [`sensor_msgs/LaserScan.msg`](http://docs.ros.org/melodic/api/sensor_msgs/html/msg/LaserScan.html) message. The LIDAR is located at the center of the front axle. It is updated at ~10 Hz.

The ranges array starts with the LIDAR distance in front of the robot and continues CCW. There are 360 total samples. The minimum distance is 0.12m and the max is 10m.

## Camera

The Camera is published to `/sim/image/compressed` and uses the [`sensor_msgs/Image.msg`](http://docs.ros.org/melodic/api/sensor_msgs/html/msg/Image.html) message. The Camera is located at the center of the front axle. It is updated at ~60 Hz (can depend on your computer's performance).

## Velocity

Velocity updates are published to `/sim/velocity` and uses the [`std_msgs/Float32`](http://docs.ros.org/melodic/api/std_msgs/html/msg/Float32.html) message type.

## Bump Sensor

The robot is equipped with a bump sensor on the front of the chassis. The bump sensor's status is published on `/sim/bumper` and uses the [`std_msgs/Bool`](http://docs.ros.org/melodic/api/std_msgs/html/msg/Bool.html) message type.

A message with `true` is sent when the bumper is pressed in. A message with `false` is sent when the bumper is relaxed.
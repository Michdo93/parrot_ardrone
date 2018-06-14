# Parrot Ardrone

Parrot Ardrone on Gazebo 9

## How to test

1. Clone the `master` branch
2. `$ roslaunch drone_construct test.launch`
3. `$ rostopic pub /drone/takeoff std_msgs/Empty "{}"`
4. `$ rosrun image_view image_view image:=/drone/front_camera/image_raw`
5. `$ rosrun teleop_twist_keyboard teleop_twist_keyboard.py`


## Web Joystick using Robot Webtools(ROS) and Flask server

***

#### Dependencies
* Python: tornado, mongo-python-driver, Flask, [flaskcompress](https://github.com/colour-science/flask-compress)
* ROS - rosauth, [rosbridge_suite](https://github.com/RobotWebTools/rosbridge_suite)

#### How to do it
* Source your preferred workspace and run the ```rosbridge_websocket.launch``` of ```rosbridge_server``` package
    * This acts as a bridge between the website & ROS master and you will be able to use any feature of ROS in that workspace.
* We now have to host a web server which provides a backend for our joystick template
    * Python Flask is an awesome tool for hosting small server and is easy to use
    * `roslibjs` has almost all features that `rospy` has, enabling us to create a UI for remotely operating our bot

#### Links
* `roslibjs` tutorials - http://wiki.ros.org/roslibjs 
*  Our project - https://github.com/Team-Anveshak/caesar2020/tree/master/misc_features/rosjs_joystick
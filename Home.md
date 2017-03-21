# MTU - EE5900 - Intro to Robotics - Project 6 Team 1
## Problem requirements
- Create a launch file to run locally on the Jackal that will bring up the PS3 Eye camera so that it publishes a color image.
- Choose an object that is uniform in color. A bright, non-neutral, color will work best. 
- Write a subscriber node that takes in the image from the image publisher above and identifies the object. My suggestion is to use color thresholding in HSV space. We may use this codePreview the documentView in a new window as a starting point. Other approaches may be attempted if we like.
- Develop a control law for tracking the object via the threshold mask.
- The controller should be to center the object within the camera's field of view.
- The controller should attempt remain the same approximate distance from the object.
- Same in this case refers to the size relative to the size at the start of the control loop.
- Your controller must include a hysteresis/thresholding element ensuring that visual feedback results in smooth movement/tracking of the object.
- Upon pressing the "circle" button on the PS3 controller the should begin tracking your object. Tracking should stop when the "X" button is pressed.

## Our approach
- PS3 Eye Camera is used to publish a colour image. Launch Camera node from Jackal.
- track.py runs from PC using rosrun. track.py separates desired colour object out of the image. Try to select any colour that stands out from background or unique in the room.
- We selected Pink colour circle shape printed on paper. Image recognizes properly with good lighting on the paper. If lights are on ceiling, it is preferred to elevate paper printed surface a little towards ceiling which makes light fall on paper.
- As object we move the object, x position and depth values are calculated as errors from initial position and jackal moves accordingly to adjust the object to centre of reference frame.
- Launch file [usb-cam](https://github.com/suryakiran-kanna/sturdy-octo-tribble/blob/master/lab_six_ws/src/obj_track/launch/usb_cam-test.launch) - Launch in Jackal to launch camera sensors. Doesn't make image processing or jackal move.
- Launch file [track](https://github.com/suryakiran-kanna/sturdy-octo-tribble/blob/master/lab_six_ws/src/obj_track/launch/track.launch) - Follows pink color ball


## Development steps

Connect to jackal-3 through ssh and launch usb cam node
```
$ ssh rsestudent@jackal4  (password:rsestudent)
$ cd sturdy-octo-tribble/lab_six_ws
$ catkin_make
$ source devel/setup.bash
$ roslaunch obj_track usb-cam_test.launch
``` 

After cloning this repository into local workspace, follow these steps
```
$ cd lab_six_ws
$ catkin_make
$ source devel/setup.bash
$ source remote-jackal.sh
$ rosrun obj_track track.launch
```


# Kobuki controller how to
**Description:** This tutorial expands on [Implement your own controller for Kobuki
](http://wiki.ros.org/kobuki/Tutorials/Write%20your%20own%20controller%20for%20Kobuki).

**Keywords:** kobuki, controller, nodelet, apps

**Tutorial Level:** ADVANCED

# Overview
This tutorial will teach you to modify the [kobuki_controller_tutorial](http://wiki.ros.org/kobuki_controller_tutorial), by making a sound and a led of the Kobuki turn red when the bumper is pressed.  Therefore, it assumes that you completed that tutorial first.

# Modifiying the controller

## Creating a new package
First, to make sure that all changes are understood and correctly made, we will not modify the original code, but will rather create a new package and reuse (i.e. copy paste) that which remains the same.

Assuming that you already have a [workspace](http://wiki.ros.org/catkin/Tutorials/create_a_workspace), create a [new package](http://wiki.ros.org/catkin/Tutorials/CreatingPackage) with:

    $ catkin_create_pkg kobuki_noisy_controller_tutorial roscpp yocs_controllers std_msgs kobuki_msgs nodelet


Observe that this is the very same line you used to create kobuki_controller_tutorial.  Also notice that [yocs_controllers](http://wiki.ros.org/yocs_controllers) is package created by Yujin.

## Renaming the classes
Now you will have to rename all clases in the sample.  This will be particularly helpful if you installed all Kobuki's packages, because the kobuki_controller_tutorial is included.  If you keep the original names, your ROS installation may continue to execute the installed demo instead of your version or a strange mixture of both.  If you do not change the names and notice that your changes are not reflected the way you expect, this could be the cause.

Let's begin with the nodelet, since this is the actual entry point to your controller.  Copy the file `nodelet.cpp` to `bump_blink_sound_nodelet.cpp` inside the src folder of the package.  Change the name of the class `BumpBlinkControllerNodelet` to `BumpBlinkSoundControllerNodelet`.  The result should look like this:


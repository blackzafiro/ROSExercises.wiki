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


Observe that this is the very same line you used to create kobuki_controller_tutorial.  Also notice that [yocs_controllers](http://wiki.ros.org/yocs_controllers) is a package created by Yujin.

## Renaming files and classes
Now you will have to rename all clases in the sample.  This will be particularly helpful if you installed all Kobuki's packages, because the kobuki_controller_tutorial is included.  If you keep the original names, your ROS installation may continue to execute the installed demo instead of your version or a strange mixture of both.  If you do not change the names and notice that your changes are not reflected the way you expect, this could be the cause.

### Nodelet
Let's begin with the nodelet, since this is the actual entry point to your controller.  Copy the file `nodelet.cpp` to `bump_blink_sound_nodelet.cpp` inside the src folder of the package.  This class declares and defines the actual nodelet, which is implemented by extending `nodelet::Nodelet`.

The nodelet has controller object which will actually do the job.  The controller is declared in `bump_blink_controller.hpp` and will now be declared in `bump_blink_sound_controller.hpp`.  For this reason, you will have to change the include directives in `bump_blink_sound_nodelet.cpp` so that they look like this:

```c++
#include <nodelet/nodelet.h>
#include <pluginlib/class_list_macros.h>
#include "kobuki_noisy_controller/bump_blink_sound_controller.hpp"
```

Now change the name of the class `BumpBlinkControllerNodelet` to `BumpBlinkSoundControllerNodelet`.  The result should look like this:

```c++
namespace kobuki
{

class BumpBlinkSoundControllerNodelet : public nodelet::Nodelet
{
public:
  BumpBlinkSoundControllerNodelet(){};
  ~BumpBlinkSoundControllerNodelet(){}

  virtual void onInit()
  {
    ...

    NODELET_INFO_STREAM("Initialising nodelet with changes... [" << name << "]");
    controller_.reset(new BumpBlinkSoundController(nh, name));

    // Initialises the controller
    if (controller_->init())
    {
      NODELET_INFO_STREAM("Nodelet initialised with changes. [" << name << "]");
    }
    else
    ...
  }
private:
  boost::shared_ptr<BumpBlinkSoundController> controller_;
};

} // namespace kobuki

PLUGINLIB_EXPORT_CLASS(kobuki::BumpBlinkSoundControllerNodelet,
                       nodelet::Nodelet);
```

If you want to see the whole modified file, it is [here](https://github.com/blackzafiro/ROSExercises/blob/master/src/kobuki_noisy_controller/src/bump_blink_sound_nodelet.cpp).

### Controller
The controller will be used by the nodelet to actually control the Kobuki.  It was implemented entirely in a header file called `bump_blink_controller.hpp`, inside `include/kobuki_controller_tutorial`.  We will now copy that code to `include/kobuki_noisy_controller/bump_blink_sound_controller.hpp`.

The preprocessing wards of the header must be renamed:

```c++
#ifndef BUMP_BLINK_SOUND_CONTROLLER_HPP_
#define BUMP_BLINK_SOUND_CONTROLLER_HPP_
...
#endif /* BUMP_BLINK_SOUND_CONTROLLER_HPP_ */
```
Also every mention to `BumpBlinkController` will be changed to `BumpBlinkSoundController`

Apart from that come the interesting bits.  We will be using sound from the Kobuki, and it is controller by its own message type.  Among the includes, we must add this.
```c++
#include <kobuki_msgs/BumperEvent.h>
#include <kobuki_msgs/Led.h>
#include <kobuki_msgs/Sound.h>
```
Among the attributes of the class, we must add an object that will publish sound messages:
```c++
private:
  ros::NodeHandle nh_;
  std::string name_;
  ros::Subscriber enable_controller_subscriber_, disable_controller_subscriber_;
  ros::Subscriber bumper_event_subscriber_;
  ros::Publisher blink_publisher_;
  ros::Publisher error_sound_publisher_;
```
We will initialize it in a similar way to the bliking led.  Observe that the same node handle is used to create both publishers, only the type of messages and parameters for them, change.
```c++
bool init()
  {
    ...
    blink_publisher_ = nh_.advertise< kobuki_msgs::Led >("commands/led1", 10);
    error_sound_publisher_ = nh_.advertise< kobuki_msgs::Sound >("commands/sound", 4);
    return true;
  };
```
Finally, we modify the function that gets called when the bumper is pressed
```c++
void BumpBlinkSoundController::bumperEventCB(const kobuki_msgs::BumperEventConstPtr msg)
{
  if (this->getState()) // check, if the controller is active
  {
    // Preparing LED message
    kobuki_msgs::LedPtr led_msg_ptr;
    kobuki_msgs::SoundPtr sound_msg_ptr;
    led_msg_ptr.reset(new kobuki_msgs::Led());
    sound_msg_ptr.reset(new kobuki_msgs::Sound());

    if (msg->state == kobuki_msgs::BumperEvent::PRESSED)
    {
      ROS_INFO_STREAM("Bumper pressed. Turning LED on and cry. [" << name_ << "]");
      led_msg_ptr->value = kobuki_msgs::Led::RED; //kobuki_msgs::Led::GREEN;
      blink_publisher_.publish(led_msg_ptr);
      sound_msg_ptr->value = kobuki_msgs::Sound::ERROR;
      error_sound_publisher_.publish(sound_msg_ptr);
    }
    else // kobuki_msgs::BumperEvent::RELEASED
    {
      ROS_INFO_STREAM("Bumper released. Turning LED off. [" << name_ << "]");
      led_msg_ptr->value = kobuki_msgs::Led::BLACK;
      blink_publisher_.publish(led_msg_ptr);
      sound_msg_ptr->value = kobuki_msgs::Sound::OFF;
      error_sound_publisher_.publish(sound_msg_ptr);
    }
  }
};
```

### Compile the package

First, the `CMakeLists.txt` file must be modified with the new information about our package.  Specifically, we must specify we are creating a library.  Make sure the following code is at its proper place in the file.

```cmake
catkin_package(
  INCLUDE_DIRS include
  LIBRARIES bump_blink_sound_controller_nodelet
  CATKIN_DEPENDS kobuki_msgs nodelet roscpp std_msgs yocs_controllers
)
```
Take note of the name we give to the library, because we will need to configure the nodelet on launch.

The package include directory must be mentioned as well, so that cmake can find the controller's header.
```cmake
include_directories(
  include
  ${catkin_INCLUDE_DIRS}
)
```

Now we add the source file of the nodelet, other dependencies and add it to the library:
```cmake
add_library(bump_blink_sound_controller_nodelet
  src/bump_blink_sound_nodelet.cpp
)
add_dependencies(bump_blink_sound_controller_nodelet ${catkin_EXPORTED_TARGETS})
target_link_libraries(bump_blink_sound_controller_nodelet ${catkin_LIBRARIES})
```

Finally, from the workspace directory we can compile.

```
catkin_make --pkg kobuki_noisy_controller
```
# Bringing up HLP-R Platform Walkthrough

This walks through the launch files for the HLP-R platform with the several working components that are now being used across several labs. This is in no way comprehensive, but gives a starting point to bring up the full platform with several different robot capabilities. Currently, only the subset of components that seemed to be used across all labs are in this launch file. Later on, we can discuss how to elevate packages that start to get used frequently in several labs.

## Launch files

There are two launch files in `hlpr_bringup` that will be referenced throughout this tutorial: `start_robot_services.launch` and `customize_start_robot_services.launch`. The base launch file that folks should be super careful about modifying is `start_robot_services.launch`. This launch file actually calls all of the different components, whereas `customize_start_robot_services.launch` is an example of how to turn on and off flags for your custom project/needs.

You will want to make a **copy** of `customize_start_robot_services.launch` and put this where you would like to have bringup scripts for your project. The idea is that you will modify the different flags in the `customize_start_robot_services.launch` file to turn on/off different components. For example, you can turn on the jaco drivers, but turn off moveit. Or turn on speech rec with a speech gui.

## Components and their Flags
The different flags are listed below with descriptions. The default value is indicated in (parenthesis).

### Robot Specific
These flags are specifically to modify different robot urdfs. If you are using the generic vector URDF, then set all of these to false
  * `poli_urdf` (`false`): Sets the URDF to be Poli specific
  * `prentice_urdf` (`false`): Sets the URDF to be Prentice specific (currently not used)

### General
  * `verbose` (`false`): global flag for some nodes that are more verbose when printing
  * `sim` (`true`): global flag that indicates that we are in simulation

### Navigation
  * `navigation` (`true`):
  * `nav_map` (`simulation_room`):
  * `nav_rviz` (`true`):

### Arm and Gripper Drivers
  * `jaco_arm` (`true`):
  * `gripper_actions` (`false`):

### Moveit package related
  * `jaco_moveit` (`false`)
  * `use_octomap` (`false`)
  * `jaco_moveit_wrapper` (`false`)
  * `jaco_primitive_actions` (`false`)
  * `jaco_common_actions` (`false`)

### Speech internal listener
  * `speech` (`true`):
  * `speech_config_file` (`$(find hlpr_speech_recognition)/config/speech.yaml`):
  * `speech_yaml_list` (`$(find hlpr_speech_recognition)/data/kps.yaml`):

### Speech external input (mic or gui)
  * `speech_gui` (`true`)
  * `speech_dict_path` (`$(find hlpr_speech_recognition)/data/kps.dic`)
  * `speech_kps_path` (`$(find hlpr_speech_recognition)/data/kps.txt`)

### Lookat service
  * `lookat` (`true`):
  * `lookat_eef_service` (`false`):
  * `lookat_waypoint_server` (`false`):



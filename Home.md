# crazyflies_wiki

This wiki serves as a resource for students and researchers at the LARICS Laboratory, providing information about the Crazyflie bundle we use. It includes an overview of student projects involving Crazyflies and detailed instructions on how to use the lab equipment.
In addition to hardware-related information, the wiki also provides two Dockerfiles with all the necessary software:
* [docker](https://github.com/larics/docker_files/tree/master/ros2/ros2-humble/crazyflies-sitl) containing CrazySim Software-In-The-Loop (SITL) and the Crazyswarm2 ROS 2 package. It is based on Ubuntu 22.04 and ROS 2 Humble, with an optional ROS 1 bridge.
* [docker](https://github.com/larics/docker_files/tree/master/ros2/ros2-jazzy/crazyflies) featuring the latest Crazyflie firmware, `cfclient`, and the Crazyswarm2 ROS 2 package for communicating with or deploying code to real Crazyflies. It is based on Ubuntu 24.04 and ROS 2 Jazzy.

The Wiki is not meant to replace original sources of information but rather to gather all the issues we've encountered and how they were resolved, and provide easier navigation and redirection to other important sources. If you notice any issues with the information on this page, find any mistakes, or want to suggest a solution, feel free to open an issue or start a discussion. If you’re feeling shy, you can also send an email to marijana.peti@fer.hr :)

Good sources of information are:
* [bitcraze discussion page](https://github.com/orgs/bitcraze/discussions) on GitHub
* [bitcraze documentation page](https://www.bitcraze.io/documentation/start/)
* [crazyswarm 2](https://imrclab.github.io/crazyswarm2/) ROS 2 package page
* [CrazySim](https://github.com/gtfactslab/CrazySim) and issue page

# student projects
* Formation changes (choreography) in different localization systems: loco positioning and optitrack - [video](https://drive.google.com/file/d/1X7wxpTr6UWC7u07TG_94RDFFTxObwAZJ/view?usp=drive_link)
* Consensus based formation control (Multi Robot Systems course - project) - [video](https://drive.google.com/file/d/1bUUvR3n9ycTwL_q5He12KLTkmonYxPoD/view?usp=drive_link)
* Inspection trajectory for a small UAV - [video](https://drive.google.com/file/d/1bkZak1GkqrQqVgJr9ZSTZfkT-LOBZrXg/view?usp=drive_link)
* Navigation of the UAV in 3D space using semantics - [video-simulation](link to video), [video-experiments](https://drive.google.com/file/d/1_y6wa3R1WU3Mc677C_vTZbM9OicKFszF/view?usp=drive_link) <!-- TODO: add link to video -->
* Crazyflie following the reference point - <!-- TODO: add link to video -->
* Crazyflie repeating the movement - <!-- TODO: add link to video -->


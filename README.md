# Robotics Lab - Classwork 0

## Overview
This repository contains the first Classwork for the Robotics Lab course. The work focuses on setting up the required folder structure and Docker environment, as well as managing the project using Git and GitHub.
The following folder structure was created:
```text
settembre_rl26/
├── docker_scripts/
    ├── ...
├── src/
    ├── ...
└── README.md
```

## Prerequisites
Before configuring the project, you must have Docker installed. 

Additionally, if you do not have superuser privileges, it is useful to run the following commands in the terminal to avoid having to use `sudo` every time.
```sh
sudo groupadd docker
sudo usermod -aG docker $USER
newgrp docker
```

## Docker Setup
Clone this repo
```sh
$ git clone https://github.com/RoboticsLab2026/ros2_docker_scripts.git
```
Open a terminal inside the /settembre_rl26 repo and make all the bash files executable:
```sh
$ chmod +x docker_scripts/*.sh
```

To build the docker image, you can use:
```sh
$ ./docker_scripts/docker_build_image.sh
```

To start the container 
```sh
$ ./docker_scripts/docker_run_container.sh
```
### Please Note
Due to issues I encountered with the graphics card and display permissions on my setup, the docker_run_container.sh script has been modified to automatically pass host GPU hardware permissions (/dev/dri) and configure X11/Wayland display forwarding. This provides 3D hardware acceleration and prevents GUI rendering crashes in simulation environments like Gazebo and Ignition Gazebo.


Once the container is running, open another terminal and attach an additional terminal to the running container using:
```sh
$ ./docker_scripts/docker_connect.sh.
```

To verify that the Docker environment and workspace have been configured correctly, a test file is created inside the src directory:
```sh
$ touch /home/user/ros2_ws/src/test_persistence.txt
```

After creating the file, the Docker sessions can be closed using:
```sh
$ exit
```

The file test_persistence.txt should then be visible in the src directory of the project on the host machine. This confirms that the src directory is correctly shared between the Docker container and the host system and that file persistence is working correctly.


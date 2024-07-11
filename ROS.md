# ROS

## share

### IDE

```shell
sudo apt install qtcreator
```



### RTW (RosTeamWorkspace)

```shell
git clone https://github.com/StoglRobotics/ros_team_workspace.git
source ros_team_workspace/setup.bash
setup-auto-sourcing 
```

https://rtw.stoglrobotics.de/master/tutorials/quick-start.html

#### 指令的別名 

- 切換工作區 source 

`source ~/ws_ros2/install/setup.bash` 別名 `_ws_ros2`

- 編譯 colcon build 

`colcon build --symlink-install` 別名 `cb`

`colcon build --symlink-install --packages-select my_pkg ` 別名 `cb my_pkg`

- 目錄 

進入ROS工作區的根目錄。 `cd $ROS_WS` 別名 `rosd`

進入ROS工作區的src目錄。`cd $ROS_WS/src` 別名 `rosds`



https://rtw.stoglrobotics.de/master/use-cases/ros_workspaces/aliases.html#building-packages-in-workspace

### Package Create

```shell
git clone https://github.com/HowardWhile/ros2-qt-package-creator.git
source ros2-qt-package-creator/setup.bash
```

```shell
_ws_ros2
rosds
create-new-ros-qt-widget-package my_ros_ui demo
create-new-ros-qt-console-package my_ros_cmd demo
```



- 
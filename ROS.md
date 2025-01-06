# ROS

## Isaac ROS



### cuMotion

簡化run_dev.sh的指令`_ws_isaac_ros`

```shell
alias _ws_isaac_ros='cd ${ISAAC_ROS_WS}/src/isaac_ros_common && ./scripts/run_dev.sh -b'
```

重開docker需要重新設定的環境指令

```shell
_ws_isaac_ros
```

```shell
rosdep update && rosdep install --from-paths ${ISAAC_ROS_WS}/src/isaac_ros_cumotion/isaac_ros_cumotion --ignore-src -y
```



終端機1 cumotion planner

```shell
_ws_isaac_ros
```

```shell
rosdep update && rosdep install --from-paths ${ISAAC_ROS_WS}/src/isaac_ros_cumotion/isaac_ros_cumotion --ignore-src -y
. install/setup.bash
ros2 run isaac_ros_cumotion cumotion_planner_node --ros-args \
-p robot:=$(ros2 pkg prefix --share fanuc_description)/urdf/fanuc.xrdf \
-p urdf_path:=$(ros2 pkg prefix --share fanuc_description)/urdf/fanuc.urdf
```



終端機2 moveit

```shell
_ws_isaac_ros
```

```shell
. install/setup.bash
ros2 launch fanuc_moveit_config demo.launch.py ros2_control_hardware_type:=isaac
```



終端機3 gui

```shell
_ws_ros
ros2 run fanuc_gui task_manager
```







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
# Trajectory Planner

A university project: a ROS (catkin) package in Python that plans a path for a
mobile robot on an occupancy-grid map. Set a start pose and a goal in RViz and
the planner publishes the trajectory as markers.

## What's in it

| Path | What |
| --- | --- |
| `src/trajectory_planner.py` | ROS node: subscribes to `map`, `initialpose` and `goal`, publishes `trajectory` |
| `src/planners/` | A* and breadth-first search |
| `src/robot.py`, `src/state.py`, `src/move.py`, `src/map.py` | Robot footprint, search states, allowed moves, map helpers |
| `launch/` | Test map, test environment, static planning, RViz |
| `maps/` | Test maps (`.pgm`/`.gif` with `.yaml`) |

## Run it

Inside a catkin workspace (ROS 1, Python 2.7):

```bash
catkin_make
roslaunch trajectory_planner_py static_planning.launch
roslaunch trajectory_planner_py rviz_trajectory_planner.launch
```

Then set the start pose and the goal in RViz.

This is an old study project and does not reflect current work.

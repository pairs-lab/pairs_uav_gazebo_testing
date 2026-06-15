# pairs_uav_gazebo_testing

Test-harness package for running automated integration tests of the PAIRS UAV
stack inside the Gazebo simulator. It extends the generic PAIRS UAV testing
library with Gazebo-specific helpers — spawning drones through the PAIRS drone
spawner, moving simulated models, and setting the simulation real-time factor —
so test cases can bring up a UAV in Gazebo and assert on its behaviour. It is a
developer/CI tool, not part of the flight stack itself.

## Contents

- `PairsUavGazeboTesting_TestGeneric` — a C++ test library providing the
  `UAVHandler` and `TestGeneric` base classes (extending `pairs_uav_testing`)
  with Gazebo hooks: drone spawning, model-state control, and real-time-factor
  control.
- `launch/gazebo_simulator.launch` — convenience launch that brings up the
  PAIRS Gazebo simulation (headless by default) for a chosen world.

## Install (ROS 1 Noetic)

```bash
sudo apt install ros-noetic-pairs-uav-gazebo-testing
```

## Usage

Bring up the Gazebo simulation backend used by the tests:

```bash
roslaunch pairs_uav_gazebo_testing gazebo_simulator.launch world_name:=grass_plane
```

Then link `PairsUavGazeboTesting_TestGeneric` into your own rostest executables
to build Gazebo-backed integration tests.

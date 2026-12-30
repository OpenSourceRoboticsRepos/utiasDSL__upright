# CLAUDE.md

## What this is
`upright`: model predictive control of a mobile manipulator (Ridgeback base + UR10 arm, "Thing") that carries objects on a
tray without grasping them (the waiter's problem). Code of two papers by Heins and Schoellig:
- RA-L 2023, "Keep It Upright" (arXiv 2305.17484): tag `heins-ral23-submission`, configs `upright_cmd/config/ral23`.
- RA-L 2025, "Robust Nonprehensile Object Transportation with Uncertain Inertial Parameters" (arXiv 2411.07079):
  `upright_robust`, tag `heins-ral24-submission`.

## Packages
- `upright_core`: contacts, friction cones, support areas, config parsing, logging (C++ with pybind11, Python).
- `upright_control`: the MPC (OCS2 SQP solver with HPIPM, CppAD libraries generated at run time in `/tmp/ocs2`).
- `upright_sim`: PyBullet simulator of the robot and the balanced objects. `upright_assets`: xacro and meshes.
- `upright_cmd`: configs and scripts; `scripts/simulations/mpc_sim.py --config <yaml> --log <name>` is the main entry.
- `upright_ros_interface`: nodes for the real robot (not built in the Docker image).
Configurations are YAML files that include each other by ROS package and path (`docs/configuration.md` on `main`).

## Build and run without Docker
ROS Noetic, `mobile_manipulation_central`, the `upright` branch of `utiasDSL/ocs2`, then `catkin build` (see README).

## Docker (replication)
- `Dockerfile`: Noetic, CPU only. Checks out the **RA-L 2023 tag** of this repository and dependency commits of its date.
- `docker/run_demo.sh`: the eight simulations of Sec. VII and the evaluation; prints `[demo] RESULT: PASS|FAIL`.
- `docker/run_sim.py`: runs the unchanged `mpc_sim.py` without display and without the interactive shell.
- `docker/evaluate.py`: compares the logs with Fig. 5 and 6 (`docker/paper_fig5_fig6.csv`) and the wedge numbers.
```
docker build -t osrr/utiasdsl__upright:demo .
docker run --rm --cpus=2 --memory=24g osrr/utiasdsl__upright:demo
# other configurations, table only
docker run --rm -e UPRIGHT_CONFIGS="ral23/experiments/freespace/robust/robust_cups_point1" osrr/utiasdsl__upright:demo
```
The simulation waits for the controller: a policy is computed every 10 ms of simulated time, whatever it takes.
Configurations with dynamic obstacles (`sudden_obstacle`, `projectile`) do not work in this image: `appendModel()` of
Pinocchio 3.3 (apt) puts the obstacle joint after the robot joints, 2.6.20 before them, and the code expects the latter.

<!-- osrr-prebuilt-image -->
- Prebuilt image (instead of building): the fork's GitHub Actions workflow (`.github/workflows/osrr-docker.yml`)
  builds this Dockerfile on every push to `osrr-replication` and publishes it as a public package (linux/amd64):
  `docker pull ghcr.io/opensourceroboticsrepos/utiasdsl__upright:demo`
  `docker tag ghcr.io/opensourceroboticsrepos/utiasdsl__upright:demo osrr/utiasdsl__upright:demo`
  then use the same `docker run` command as above. The demo itself still runs locally (data/GPU as noted above).

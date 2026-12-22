# 7DGCG

Code of "Efficient 7-DoF Grasp for Target-Driven Object in Dense Cluttered Scenes" (ICRA 2025): parallel-jaw
grasps (pose and opening) for one target object from a single RGB-D view, without learning or object models.
Input: a scene point cloud and the 2D box of the target.

## Architecture

- `scripts/7dgcg_offline.py`: two bundled scenes (`data/points_bag/object2`), box by mouse, Open3D view.
- `scripts/7dgcg_online.py`: ROS 1 node; needs `rm_msgs` (messages in `msg/`), a detector and a camera.
- `scripts/load_pc.py`: box to 3D regions: attention region (collision check) and sampling region.
- `scripts/gripper.py`: `GraspSampler.sample_grasps2`: normals, 40 farthest-point key points, local frame from
  the normals, 12 rotations, `translation_hand1` (shift and opening), `check_points_collision`, score.
- `cfg/7Dgrasp.yaml`, `cfg/robotiq_85/params.yaml`: method and gripper parameters.

## Docker (added by the replication)

- `docker build -t 7dgcg . && docker run --rm 7dgcg`: headless, CPU only, about 1 minute.
- `docker/demo.py` runs the offline script unmodified (mouse and viewer replaced), then 20 seeds per scene, and
  checks each grasp again on the full-resolution cloud. Options: `--objects all`, `--seeds N`, `--limit N`,
  `--box SCENE X1,Y1,X2,Y2`. `GCG_RESULTS` sets the output folder (PNG pictures, `grasps.csv`).
- No test suite upstream. The thresholds of the demo are the replication's own, not the paper's.

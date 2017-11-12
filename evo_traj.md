`evo_traj` is the main tool to do house-keeping stuff with multiple trajectories, such as:

* displaying some infos
* plotting
* verifying that the data is valid 
* exporting to other formats
* applying transformations

etc.

## Basics

`evo_traj` can open as many trajectories as you want. In case of a text based trajectory format (`tum`, `euroc`, `kitti` - see also the [formats chapter](Formats.md)) you give the trajectory files as arguments, for example:
```
evo_traj tum traj_1.txt traj_2.txt traj_3.txt
```
(here, you could also use glob notation on a UNIX-like system: `evo_traj tum traj_*`)

In case of a ROS bagfile, you give the `.bag` file path followed by the names of the `geometry_msgs/PoseStamped` topics you want to use:
```
evo_traj bag ROS_example.bag groundtruth ORB-SLAM S-PTAM
```
You can also use the `--all_topics` option to load all trajectories inside the bagfile.

A reference trajectory can be marked with `--ref`:
```
evo_traj bag ROS_example.bag ORB-SLAM S-PTAM --ref groundtruth
```
You *have* to do this if you want to use the alignment features (`-a / --align`, `-s / --correct_scale` or `--n_to_align`).

## Check trajectory data

By default, `evo_traj` prints out a few infos about the trajectories that you feed into it in this format:
```
name:   groundtruth
infos
        duration (s)    889.01894474
        nr. of poses    12765
        path length (m) 304.206897009
        pos_end (m)     [ -3.32159757  -4.64051651  32.7839329 ]
        pos_start (m)   [-0.00489994 -0.01775981 -0.01375532]
        t_end (s)       1502793459.3
        t_start (s)     1502792570.28
```

You can get more detailed output with the `--full_check` flag. This performs some math and logic checks - e.g. if the quaternions have unit norm or if the timestamps are ascending. Some speed values are shown as well (except for `kitti` where we don't have timestamps).
```
name:   groundtruth
infos
        duration (s)    889.01894474
        nr. of poses    12765
        path length (m) 304.206897009
        pos_end (m)     [ -3.32159757  -4.64051651  32.7839329 ]
        pos_start (m)   [-0.00489994 -0.01775981 -0.01375532]
        t_end (s)       1502793459.3
        t_start (s)     1502792570.28
checks
        SE(3) conform   yes
        array shapes    ok
        nr. of stamps   ok
        quaternions     ok
        timestamps      ok
stats
        v_avg (km/h)    1.411572
        v_avg (m/s)     0.392103
        v_max (km/h)    3.038775
        v_max (m/s)     0.844104
        v_min (km/h)    0.001567
        v_min (m/s)     0.000435
```

***Tip:***: *On UNIX-like systems, pipe the output to `less` to get a more comfortable view. If you don't want any output except warnings and errors, use `--silent`.*
These built-in command line apps let you evaluate estimated trajectories against a reference (ground truth):

* `evo_ape`
* `evo_rpe`
* `evo_rpe-for-each`

Conceptually, the command syntax is as follows:
```
command format reference-trajectory estimated-trajectory [options] 
```

where `format` indicates one of the supported trajectory formats - see [here](https://github.com/MichaelGrupp/evo/wiki/Formats) for more infos on the different formats.

In case of a ROS bagfile, the syntax is slightly different:
```
command bag bagfile-path reference-topic estimated-topic [options] 
```

For more details on the command line interfaces, use the `--help` flag - e.g. `evo_rpe euroc --help`. 

## Tutorials
A good start to get a feeling for the concepts behind the apps is the interactive [Jupyter notebook](http://jupyter.readthedocs.io/en/latest/install.html) `metrics_tutorial.ipynb` that you can find [here](https://github.com/MichaelGrupp/evo/tree/master/notebooks). 

Very simple Bash-script demos for the command line apps that show examples for different use cases are also provided in the repository, see [here](https://github.com/MichaelGrupp/evo/tree/master/test/demos).

## Alignment

You can use Umeyama alignment as a pre-processing step:
* `--align` or `-a` = SE(3) Umeyama alignment (rotation, translation)
* `--align --correct_scale` or `-as` = Sim(3) Umeyama alignment (rotation, translation, scale)
* `--correct_scale` or `-s` = scale alignment

Scale or Sim(3) alignment is usually required for monocular SLAM, where you usually have random scale. SE(3) alignment is useful for the absolute pose error (`evo_ape`) if you want to measure the shape similarity of trajectories as best as possible. The [alignment_demo.py](https://github.com/MichaelGrupp/evo/blob/master/doc/alignment_demo.py) script shows the different types of alignment with an example trajectory.

## `evo_ape`

Absolute pose error, often used as absolute trajectory error. Corresponding poses are directly compared between estimate and reference given a pose relation. Then, statistics for the whole trajectory are calculated. This is useful to test the global consistency of a trajectory.

## `evo_rpe`

Instead of a direct comparison of absolute poses, the relative pose error compares motions ("pose deltas"). This metric gives insights about the local accuracy, i.e. the drift. For example, the translational or rotational drift per meter can be evaluated:

`evo_rpe tum reference.txt estimate.txt --pose_relation angle_deg --delta 1 --delta_unit m`

Relative pose pairs are consecutive unless `--all_pairs` is specified. Then, overlapping relative pose pairs are used.

## `evo_rpe-for-each`

An extension of the relative pose error, similar to the odometry metric proposed by the KITTI benchmark. The relative pose error for each possible sub-sequence from multiple sub-sequence "bins" is calculated. For each bin (e.g. a certain path length delta), matching relative pose pairs are searched that deviate less than a corresponding relative tolerance from the bin. Run the [demo bash script](https://github.com/MichaelGrupp/evo/blob/master/test/demos/rpe-for-each_demo.sh) for an example.
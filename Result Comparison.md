# Result Comparison

The metric apps are designed to compare one trajectory to a reference. While this simplifies the usage, the comparison of different results is usually also interesting.

With evo, the result comparison is a separate step. This has the advantage that you can compare the results of a SLAM algorithm X to another algorithm Y without having to run the metrics all over again.

## `--save_results`

The workflow is that you run the metrics for each trajectory and save the results individually in files by specifying the `--save_results` argument in the metric app. Have a look at the [README.md](https://github.com/MichaelGrupp/evo#example-workflow) for an example.

The "result files" are zip files in a special [format](https://github.com/MichaelGrupp/evo/wiki/Formats#result-zip-files-for-evo_res) that can be read by `evo_res`.

## `evo_res`

You can load multiple of those result files with `evo_res` to compare the different results. To avoid wrong comparisons, it will warn you if thinks that you compare files thet were generate by different metrics (unless `--no_warnings` is specified).
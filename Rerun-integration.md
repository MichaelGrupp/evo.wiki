You can visualize also with [rerun](https://rerun.io/) as an alternative or addition to normal plotting.

This can be for example useful to replay trajectories to visualize in more detail what is happening over time in an evaluation.

You need to install the `rerun-sdk` in the Python environment where you have installed evo:
```sh
pip install rerun-sdk
```

Then you can use it by simply passing `--rerun` to your command.

https://github.com/user-attachments/assets/6d333d06-45c0-4dc9-97ac-6b10145c1b20

> ⚠️ rerun integration is still experimental and only supported in `evo_ape` and `evo_rpe` at the moment. You will need at least evo v1.32.0.

> See also the [related issue](https://github.com/MichaelGrupp/evo/issues/738).



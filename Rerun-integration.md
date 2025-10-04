You can visualize also with [rerun](https://rerun.io/) as an alternative or addition to normal plotting.

This can be for example useful to replay trajectories to visualize in more detail what is happening over time in an evaluation.

You need to install the `rerun-sdk` in the Python environment where you have installed evo:
```sh
pip install rerun-sdk
```

Then you can use it by simply passing `--rerun` to your command or by using the `evo.tools.rerun_bridge` module in custom code ([example](https://github.com/MichaelGrupp/evo/blob/master/contrib/rerun_example/rerun_example.py)).

https://github.com/user-attachments/assets/6d333d06-45c0-4dc9-97ac-6b10145c1b20

> ℹ️ Transform axis markers share the same setting for the default axis length with the normal plots ([see here](https://github.com/MichaelGrupp/evo/wiki/Plotting#coordinate-axis-markers)). You can adapt the length also independently in the Rerun viewer by changing the `axis_length` for the transform entities in the selection panel.

> ⚠️ rerun integration is still experimental and only supported in `evo_ape` and `evo_rpe` at the moment. You will need at least evo v1.32.0.

> See also the [related issue](https://github.com/MichaelGrupp/evo/issues/738).



You can configure custom sync workflows for the `--sync` argument beyond the built-in `all`, `force`, `partial`, `binaries` and `engine` options.

Create a `cliqueworkflows.json` file next to `CliqueSync.exe`, and define a key to array mapping of workflows running a list of actions. For example:

```json
{
    "custom": [
        "download_engine",
        "launch_project"
    ]
}
```

This will define a new "custom" sync workflow which can be run with `./CliqueSync --sync custom`, which downloads the engine and then launches the project.

Refer to the [actions Python script](https://github.com/ProjectBorealis/CliqueSync/blob/main/pbsync/actions.py) for available actions to use in a workflow.


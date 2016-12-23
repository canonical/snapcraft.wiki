This document contains a list of deprecation notices and recommendations.

# DN1
Snapcraft supports providing a list of files to include/exclude from two steps in the lifecycle: stage and prime. That's done with two keywords in the yaml, respectively: `stage` and `snap`. The `snap` keyword has now been deprecated and replaced with `prime`, corresponding to the actual lifecycle step to which it applies. All other functionality remains the same. Where you wrote:

```yaml
# ...
parts:
  foo:
    plugin: nil
    snap: [bar]
```

Now write:

```yaml
# ...
parts:
  foo:
    plugin: nil
    prime: [bar]
```

# DN2
Snapcraft originally supported only a single file for its project YAML: `snapcraft.yaml`, in the root of the project. Eventually this grew to support a hidden `.snapcraft.yaml` for those who didn't want to see it in the root of their project. Both of these locations are now deprecated in favor of a new location: `snap/snapcraft.yaml`. Snapcraft has begun using the `snap` directory as the container for the `snapcraft.yaml`, hooks, and plugins, and the entire directory is migrated into the final snap to enable rebuilds.
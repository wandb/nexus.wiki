# Background

The nexus project is a re-implementation of the wandb "internal process".   The goals are:
- Higher performance
- Robust testing
- More modular components to enable future capabilities and more rapid development

Additional background and context will be in the design doc (link here)

# Current status

The project is in developer phase.  Core functionality is missing or incomplete.  The current capability matrix is:

| Component / Functionality | Basic | Compatible | Optimized |
| -- | -- | -- | -- |
| history logging | ✅ | | |
| console logging | - | | |
| artifacts | - | | |
| file logging | ✅  | | |

# How to use nexus

## Install the packages

```shell
# You need the latest version of wandb from main as of June 20, 2023
pip install wandb@git+https://github.com/wandb/wandb.git
# Install the alpha version from pypi
pip install wandb-core-alpha
```

## Specify the nexus experiment
 
```python
import wandb
wandb.require(experiment="nexus")
run = wandb.init()
run.log(dict(this=1, that=2))
```

Alternatively you can enable the experiment with an environment variable:
```
WANDB_REQUIRE_NEXUS=true
```

# Release Plans

## wandb-core-alpha

The project will be released as [wandb-core-alpha](https://pypi.org/project/wandb-core-alpha/) until the development reaches certain compatibility milestones.
This package is expected to be abandoned once `wandb-core` is closer to release.

## wandb-core-nightly

Nightly releases will be started and maintained through development and continue after release

## wandb-core

This package will be released (first as pre-release versions) when compatibility and testing milestones are reached.   The package
will be a dependency of the `wandb` package and provide platform specific implementations.

# Project Plan

Development of the project will be in github at https://github.com/orgs/wandb/projects/10

# Developer Docs

Testing and development guidelines will be posted soon

# How to contribute

Join the slack channel [#sdk-dev-nexus](https://weightsandbiases.slack.com/archives/C05E09WB79V/p1687872254480559) and let the team know what you want to add.

# Timeline

1. Early milestones are to get the core capabilities more compatible with the existing python implementation.
2. Next focus is on the development and testing process
3. Following this, attention will be on full compatibility
4. Performance and completing testing will be next

There are additional projects that build on top of the nexus base which will be spun up during this development.

# FAQ

## Q. Why is this code in [wandb/nexus](http://github.com/wandb/nexus) and not in [wandb/wandb](http://github.com/wandb/wandb)

This is temporary during the development. Once compatibility and testing milestones are achieved, the code will be incorporated with the wandb/wandb project.
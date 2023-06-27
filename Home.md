Welcome to the nexus wiki!

Play along:
```shell
# You need the latest version of wandb from main as of June 20, 2023
pip install wandb@git+https://github.com/wandb/wandb.git
# Install the alpha version from pypi
pip install wandb-core-alpha
```

```python
import wandb
wandb.require(experiment="nexus")
run = wandb.init()
run.log(dict(this=1, that=2))
```
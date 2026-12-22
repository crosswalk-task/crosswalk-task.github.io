# Code

## Setup

Generate a conda environment for running code in `.ipynb` files.

```bash
conda env create -f train_env.yml
```

## Training Logs

Check TensorBoard at [localhost:6006](http://localhost:6006/) while running the code below:

```bash
conda activate train-env
tensorboard --logdir=./tb_logs --port=6006
```

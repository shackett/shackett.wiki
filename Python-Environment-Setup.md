## Conda Environments

```bash
conda create -n py36 python=3.6 anaconda pip ipykernel
```

## Jupyter notebook setup

[decent overview](https://towardsdatascience.com/how-to-set-up-anaconda-and-jupyter-notebook-the-right-way-de3b7623ea4a)

### Create a jupyter host conda environment

```bash
conda create -n notebook python=3.7
conda activate notebook
conda install -c conda-forge -y notebook
conda install -c conda-forge -y nb_conda_kernels
conda install -c conda-forge -y jupyter_contrib_nbextensions
```

### Add jupyter support for other environments

```bash
conda create -n tf-1.15 tensorflow-gpu==1.15 pip ipykernel
```
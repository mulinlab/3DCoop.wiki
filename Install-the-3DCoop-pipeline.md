The environment of 3DCoop is built using conda and bioconda. Please make sure the conda has been installed and configured. The [bioconda installation page](https://bioconda.github.io/user/install.html) can be referred for conda installation and bioconda channels setting up.

Then, you can install 3DCoop:

```bash
cd ~
git clone https://github.com/mulinlab/3DCoop
cd 3DCoop
bash conda.sh
```

A conda environment named `3DCoop` has been created. To use 3DCoop pipeline, this environment should be activated by:

```shell
conda activate 3DCoop
# or
source activate 3DCoop
```

The corresponding deactivate command is:

```shell
conda deactivate 3DCoop
# or
source deactivate 3DCoop
```

If you encounter problems during conda installation or 3DCoop environment setting up, please refer to the [FAQ for conda](./conda_FAQ.md).
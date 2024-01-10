# Setup

To ensure reproducability and consistency, a virtual enviroment and conda are installed.
For MacOS: https://docs.conda.io/projects/conda/en/latest/user-guide/install/macos.html, make sure to install the proper version for your chip (x86 or M1). 
After installation you may
 use the file provided in this repo (which can be found here: [environment.yml](https://github.com/geco-bern/earthnet-minicuber/blob/main/environment.yml) as your conda environment.

You can then call the following command to configure an environment called `mlenv`.


``` 
# run on terminal
conda env create -f environment.yml
```

To activate this environment call:

```
# run on terminal
conda activate mc
```
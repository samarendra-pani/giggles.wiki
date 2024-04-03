# Installation

Giggles can be installed directly from the source using pip. For developer installation, it is recommended to install Giggles in an environment (python virtual environment or conda environment).

## User Installation

This globally installs Giggles and allows command line usage.

```sh
git clone https://github.com/samarendra-pani/giggles.git
cd giggles
pip install -e .
```

## Developer Installation

### Conda Environment Installation (Recommended)

Giggles can be installed in a developmental environment using the following commands:

```sh
git clone https://github.com/samarendra-pani/giggles.git
conda create -n giggles-dev python=3.10
conda activate giggles-dev
cd giggles
pip install -e .
```

To use Giggles, user needs to activate the conda environment.
```sh
conda activate giggles-dev
```

To exit the conda environment, you can use `conda deactivate` or `conda activate base`.

Remove the conda environment to uninstall the local development version.

### Python Virtual Environment Installation

Giggles can be installed in a developmental environment using the following commands:

```sh
git clone https://github.com/samarendra-pani/giggles.git
cd giggles
python -m venv venv
source venv/bin/activate
pip install -e .
```

To use Giggles, user needs to activate the python virtual environment environment.
```sh
cd giggles
source venv/bin/activate
```

To exit the python virtual environment, you can use `deactivate`.

Remove the folder `venv` to remove the local development version
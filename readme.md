# Reproducibility Guide

This document provides instructions for downloading the repository, installing the required dependencies, and running the code.

## 1. Clone the repository

```bash
git clone https://github.com/samuel-shilling/Predictive_modelling.git
```


## 2. Navigate to the directory and install the dependencies and virtual environment 

Note, this virtual environment includes several big packages such as Redback which may need to be installed individually

Also, this environment includes lots of packages not needed for this project as it was carried over from another project, which is why I recommend installing all this into a new standalone environment which is specific to this concept demo

```bash
cd Predictive_modelling
conda env create -f environment.yml
conda activate venv_first
```

## 3. There are two projects to experiment with - I'd suggest starting with the roman_extrapolations/260924A_demo/ one

Run the code as follows:

```bash
cd  roman_extrapolations
python 260924A_demo/src.py
```

Within this project is also /wider_sample/ which is similar to the /260924A_demo/ but runs over the wider sample

## 4. The other project folder /predictive_modelling_GRB260924A/ introduces multiple jet models

You can move onto this once you have become familiar with the modelling code. There are different .py files for each jet model here, which doesn't need to be the case. You can do multiple jet structures in one file you just need to write code which selects the chosen jet model.


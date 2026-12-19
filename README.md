# Soil_moisture_and_H2_dynamics_in_heterogeneous_soils
Python code for the simulations in the paper "Combined impacts of soil heterogeneity and rainfall stochasticity on atmospheric hydrogen consumption" 

# Combined impacts of soil heterogeneity and rainfall stochasticity on atmospheric hydrogen consumption

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.XXXXXXX.svg)](https://doi.org/10.5281/zenodo.XXXXXXX)

This repository contains the Python code (Jupyter Notebook) used to perform the simulations and generate the results presented in the paper:

> **Nesta et al. (2027)** *Combined impacts of soil heterogeneity and rainfall stochasticity on atmospheric hydrogen consumption*. Environmental Research Letters. (Link/DOI dell'articolo quando disponibile)

## Overview
The code implements the model framework developed in the paper Nesta et al. 2027, whose aim is to study the soil moisture and soil hydrogen dynamics in horizontally-extended spatial domains. The model contains stochasticity related to the representation of rainfall events; therefore, each run produces slightly different but statistically consistent results. All figures discussed in the paper and its associated Supplementary Information file can be reproduced using this code.


*Note: No external datasets are required to run this code; all inputs/parameters are defined directly inside the notebook.*

## Repository Contents
* `code_of_the_paper`: Main notebook containing the simulation code, analyses, and figure generation.
* `requirements.txt`: List of required Python packages and versions.
* `LICENSE`: License under which the code is distributed.

## Requirements & Installation
The code was tested with **Python 3.13.9**. To install the required dependencies, run:

```bash
pip install -r requirements.txt

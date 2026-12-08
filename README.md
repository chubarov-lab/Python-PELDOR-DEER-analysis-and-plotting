# Python-PELDOR-DEER-analysis-and-plotting

Python scripts and tools for the processing, analysis, fitting, and visualization of pulsed electron-electron double resonance (PELDOR/DEER) data.
This repository contains a collection of Python scripts for analyzing experimental PELDOR/DEER measurements, processing time-domain data, performing mathematical fitting, and generating plots.

**Requirements** 

The scripts are written in Python and use common scientific Python libraries.
NumPy, SciPy, Matplotlib, Pandas
Additional dependencies may be required for specific scripts. See the corresponding Python files for details.

**Input Data** 
The scripts are designed to work with experimental PELDOR/DEER data or files from various analysis softwares.

**Repository Contents**

**Moddepth_vs_concentration_or_xy_plotting.ipynb**

A general-purpose script for plotting XY data with experimental uncertainties (error bars). Originally developed for plotting modulation depth as a function of concentration. Includes weighted linear regression, calculation of slope and intercept with their standard errors, R² and reduced chi-square (χ²red). Supports customizable plot formatting and figure export in vector PDF and high-resolution TIFF formats.

**License**

This project is licensed under the MIT License. See the LICENSE file for details.

**Author** Alexey Chubarov https://github.com/chubarov-lab

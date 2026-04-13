# Modelica Simulation Launcher

## Overview

This project provides a desktop interface to execute simulation models generated using OpenModelica. The application allows users to select a compiled executable and define simulation parameters.

## Features

* File browser for selecting simulation executable
* Input fields for start and stop time
* Executes simulation using GUI
* Input validation for safe execution

## Tech Stack

* Python 3
* PyQt6
* OpenModelica

## Usage

1. Install dependencies:
   python -m pip install PyQt6

2. Run the app:
   python app.py

3. Select the simulation executable

4. Enter valid time values:
   0 ≤ start < stop < 5

5. Click "Run Model"

## Output
<img width="1907" height="982" alt="Screenshot 2026-04-13 150659" src="https://github.com/user-attachments/assets/710e9cb5-e469-4754-801f-20730f5cbc61" />




The simulation generates result files (.mat) in the execution directory.

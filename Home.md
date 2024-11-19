# TEP project file and Directory Organization
This wiki provides an overview of where project files and directories are located.

## 1. Project Location

The project files are stored on the 'Gwyn' node of the cluster.

## 2. Main Project Directory

Path: `/home/DATA/datasets/SIS_teps_archive/`

## 3. Graphs and TEP Files

### Directories

a) `/home/DATA/datasets/SIS_teps_archive/N100/`

b) `/home/DATA/datasets/SIS_teps_archive/N500/`

c) `/home/DATA/datasets/SIS_teps_archive/N1000/`

**Description:** These directories contain the original graphs and TEP files.

## 4. Generated Networks

**Directory:** `/home/DATA/datasets/SIS_teps_archive/networks/`

**Description:** Contains networks generated from TEP files using statistical methods. Subdirectories include:

`test_nets/`: Contains networks generated from TEP files.

`train_nets/`: Contains artificial Erdos-Renyi networks for training purposes.

## 5. Results

**Directory:** `/home/DATA/datasets/SIS_teps_archive/results/`

**Description:** Contains results of measurements on original graphs and TEP-generated networks.

## 6. Source Files for TEP Generation

**Directory:** `/home/DATA/datasets/SIS_teps_archive/src/`

**Description:** Contains source files required for generating TEPs.

## 7. Deterministic Tourist Walk

**Directory:** `/home/DATA/datasets/SIS_teps_archive/TEP/`

**Description:** Contains source files for the Deterministic Tourist Walk method.
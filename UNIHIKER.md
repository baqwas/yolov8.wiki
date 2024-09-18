# Folder Preparations
It is prudent to create a virtual environment with its own sub-folder to develop and run Python scripts. This method insulates the rest of the platform from any detrimental effects ensuing from version conflicts with the packages. The first step in creating this virtual environment is to choose a virtual environment manager:
* venv
* conda
* other

## Create Virtual Environment
For the limited purposes of this exercise, we will rely on:
* conda to create the virtual environment
* pip to install the packages (as recommended by Ultralytics)

### Create a working directory
Change the working directory to the folder under which the yolov8 folder will reside. In this example, it is as follows:

`cd ~/projects`

Then create a directory:

`mkdir yolov8`

### Change working directory

`cd yolov8`

### Create a virtual environment

`conda create -n yolov8 python=3.11`

### Create a virtual environment

`conda activate myenv`

## Install Prerequisite Package(s)

`pip install ultralytics`

## Validate Installation

`
python
import ultralytics
exit()
`


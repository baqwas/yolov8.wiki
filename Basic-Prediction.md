## Introduction
Thess exercises are from the Ultralytics documentation. The only changes are:

* Retrieve all JPG files from a designated folder
 * for image processing use only
 * for video processing only a single file or source is used
* Choose an [inference engine](#supportedmodels) from Supported Models below

## Helper Functions
There are two helper functions in this exercise:
* Assemble a list of files from a folder
* Iterate through the list of supported models

## List of Files
The files for this exercise were adapted from the author's library. These files may be used under GNU License compliance. Of course, the user can use personal models that conform to the requirements of the exercise.

## Supported Models
The tests were limited to the following YOLOv8 models:
| Name    | Uses         | Role        |
| :-------| :------------| :-----------|
| yolov8s | smallest and fastest |  lower accuracy, limited object detection, sensitivity to data variations   |
| yolov8n | low-power (ARM, SBC, mobile) | smaller size, faster inference, reduced resources, moderate accuracy |
| yolov8m | medium-size balancing speed & accuracy | lower accuracy for small objects, computational resources higher  |
| yolov8x | extra large for the highest accuracy | large model size, slower inference, higher computational costs |

## Basic Scripts
There are three basic scripts in this section. These scripts were adapted from the Ultralytics starter code for _predict.py_:
- [demo_results_01.py](https://github.com/baqwas/yolov8/wiki/demo_results_01.py)
- [demo_results_02.py](https://github.com/baqwas/yolov8/wiki/demo_results_02.py)
- [demo_results_03.py](https://github.com/baqwas/yolov8/wiki/demo_results_03.py)

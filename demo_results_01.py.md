# Introduction
This script:
- processes **specified** files in a specified folder
- permits access to key models

# Preparation Steps
* Assign the name of the folder to a script variable, _sub_folder_
* Specify the names of the image files to be processed as list elements to a script variable, _images_
* Assign an index value to a model using a script variable, _selection_
* The models are named in a script variable, _pretrained_

Only file names listed in the script will be processed for object detection as images. These files are assumed to reside in a common folder which must be specified in the script too.

# Processing
* As a sanity check, validate that the image files exist; even if one file is missing, then further processing does not occur
* Inform the YOLO library on the chosen model
* Instantiate a **results** object with the list of images
* Iterate through the results generator for the following properties:

| Property | Description |
|----------|-------------|
| boxes | Boxes object for bounding box outputs |
| masks | Masks object for segmentation masks outputs |
| keypoints | Keypoints object for pose outputs |
| probs | Probs object for classification outputs |
| obb | Oriented boxes object for OBB outputs |

# Output
The results are shown in a display window with corresponding annotations. The annotated file is saved in the same folder where the input images reside. The prediction text is written to a text file for use in analysis later. Each image file will have a corresponding predicted text file.

## Image 1 - Boats

| Model | Image | Predictions |
|-------|-------|-------------|
| original | [original](https://github.com/baqwas/yolov8/blob/main/basic/images/boats.jpg) | n/a |
| yolov8l | [yolov8l](https://github.com/baqwas/yolov8/blob/main/basic/images/boats_yolov8l_00.jpg) | none |
| yolov8m | [yolov8m](https://github.com/baqwas/yolov8/blob/main/basic/images/boats_yolov8m_00.jpg) | boats: 2 |
| yolov8n | [yolov8n](https://github.com/baqwas/yolov8/blob/main/basic/images/boats_yolov8n_00.jpg) | boast: 20 |
| yolov8s | [yolov8s](https://github.com/baqwas/yolov8/blob/main/basic/images/boats_yolov8n_00.jpg) | boats: 4 |
| yolov8x | [yolov8x](https://github.com/baqwas/yolov8/blob/main/basic/images/boats_yolov8x_00.jpg) | none |

## Image 2 - Temple

| Model | Image | Predictions |
|-------|-------|-------------|
| original | [original]() | n/a |
| yolov8l | [yolov8l]() | persons: 6 |
| yolov8m | [yolov8m]() | persons: 6 |
| yolov8n | [yolov8n]() | persons: 3 |
| yolov8s | [yolov8s]() | persons: 4, chair: 1 |
| yolov8x | [yolov8x]() | persons: 5 |



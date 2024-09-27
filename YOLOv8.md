# Introduction
You Only Look Once (YOLO) is a phenomenal improvement in object detection using computer vision that is developed by Ultralytics. As the name implies, YOLO examines an object once and then efficiently presents its findings in a very fast manner. Its use in real-time applications is having a profound impact in many disciplines. The analogy to a faster camera that can spot and label objects is not far off the mark.

# Algorithm
YOLOv8 looks at the entire image in one operation and then proceeds to the examination of the content.

# Key Features
* Backbone Network
* Neck Architecture
* YOLO Head
* Training Techniques
* Model Variants
* Performance

# Backbone Network
The backbone network is the foundation for YOLOv8. It extracts hierarchical features from the input image to provide a comprehensive representation of the data. The backbone uses CSPDarknet53 which is a modified version of the Darknet architecture. This improves the learning capacity and efficiency during operation.

# Neck Architecture
This architecture combines multiscale information, which improves the model's ability to detect objects of varying sizes.

# YOLO Head
The Head uses the features extracted by the backbone network and neck architecture to provide predictions with metrics such as scores and probabilities for each anchor box associated with a grid cell.

# Training Techniques

# Models
The supported models are:


# Results
The attributes for the **results** object are:

| Method | Return Type | Description |
|--------|-------------|-------------|
| update() | None | Update the boxes, masks, and probs attributes of the Results object. |
| cpu() | Results | Return a copy of the Results object with all tensors on CPU memory. |
| numpy() | Results | Return a copy of the Results object with all tensors as numpy arrays. |
| cuda() | Results | Return a copy of the Results object with all tensors on GPU memory. |
| to() | Results | Return a copy of the Results object with tensors on the specified device and dtype. |
| new() | Results | Return a new Results object with the same image, path, and names. |
| plot() | numpy.ndarray | Plots the detection results. Returns a numpy array of the annotated image. |
| show() | None | Show annotated results to screen. |
| save() | None | Save annotated results to file. |
| verbose() | str | Return log string for each task. |
| save_txt() | None | Save predictions into a txt file. |
| save_crop() | None | Save cropped predictions to save_dir/cls/file_name.jpg. |
| tojson() | str | Convert the object to JSON format. |
  
# References
[YOLOv8 Algorithm](https://yolov8.org/what-is-yolov8-algorithm/)  
[Colab Tutorial](https://colab.research.google.com/github/ultralytics/ultralytics/blob/main/examples/tutorial.ipynb)
Welcome to the yolo2-steve wiki!

This is branched out of official darknet located at https://github.com/pjreddie/darknet. 

# Official Website
* https://pjreddie.com/darknet/yolo/#train-voc

# Training Tutorial
* https://timebutt.github.io/static/how-to-train-yolov2-to-detect-custom-objects/
* AlexeyAB darknet [tutorial](https://github.com/AlexeyAB/darknet#you-only-look-once-unified-real-time-object-detection-version-2). A good one on training, particular on [detect your custom objects](https://github.com/AlexeyAB/darknet#how-to-train-to-detect-your-custom-objects).

## Training tools
### [BBox](https://github.com/puzzledqs/BBox-Label-Tool) Labling Tool
A simple tool for labeling object bounding boxes in images, implemented with Python Tkinter.
### [convert.py](https://github.com/Guanghan/darknet/blob/master/scripts/convert.py)
Convert annotation to darknet format
### opencv camera calibration
scheng@steve-ibuypower-linux:~/sw/opencv/samples/build/cpp$  ./cpp-example-calibration -w=9 -h=6 -n=14
-w: number of chess board squares per row
-h: number of chess board squares per column
-n: number of frames for calibration
The output is saved at ./samples/build/cpp/out_camera_data.yml
Using webcam.
The source code is located at opencv/samples/cpp/calibration.cpp
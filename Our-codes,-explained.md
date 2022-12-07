![Animal counting ](https://user-images.githubusercontent.com/84253467/160001511-8045b7c8-1eb2-455b-bb31-baf47d9a4c86.jpg)

The flowchart above shows the algorithm of object_tracking.py. For efficiency in speed, we process the video twice. At the first stage, the original video is read and some frames are extracted. The number of extracted frames is determined by jump_frame variable. These frames are appended to a newly-created temporary video. This video is sent to YOLO for detection and labels are stored in objectTrackTemp folder. Then, these labels are read by our code and stored in a list called label_list during runtime. After that, the second stage begins and the original video is processed again. In every frame, we check if we are in detection mode or tracking mode. If we are in detection mode, an instance of class trackedObject is created for every detected box and a tracker is assigned to these boxes. Notice that if a box is too close to an existing object, it will be recognized as that object and instead of creating a new object for this box, only the coordinates of the existing object will be updated. If we are in tracking mode, the coordinates of every active object will be updated with the location given by the tracker. However, in this stage, an object can be deactivated by trackedObject.updateLoc method because of various reasons. These reasons might be the tracker losing the object, the tracker returning negative coordinates, or simply the object crossing the line. These operations are repeated while the video is still open. After we process every frame, our code will print the number of sheep and goats to screen, create an output video named result.mp4, and a JSON file with the name result.json.

How to run object_tracking.py
`python3 object_tracking.py object_tracking.py [-h] --video VIDEO [--yolo YOLO] --weights WEIGHTS
                          [--frame FRAME] [--verbose VERBOSE] [--line LINE]
  -h, --help  :  show help message and exit
  --video VIDEO, -v VIDEO  :  path to video with '/'
  --yolo YOLO, -y YOLO  :  path to local yolov5 repository
  --weights WEIGHTS, -w WEIGHTS : path to pt file
  --frame FRAME, -f FRAME  :  number of frames to jump while detecting, int
  --verbose VERBOSE, -ve VERBOSE  : whether to show debug messages and detections in real time or not, bool
  --line LINE, -l LINE :  Place of the yellow line on screen, float between 0.0 and 1.0

`

'<pre>usage:  python3 object_tracking.py [-h] --video VIDEO [--yolo YOLO] --weights WEIGHTS
                          [--frame FRAME] [--verbose VERBOSE] [--line LINE]

options:
  -h, --help  :  show help message and exit
  --video VIDEO, -v VIDEO   :  path to video with &apos;/&apos;
  --yolo YOLO, -y YOLO   :  path to local yolov5 repository
  --weights WEIGHTS, -w WEIGHTS   :  path to pt file
  --frame FRAME, -f FRAME  :  number of frames to jump while detecting, int, default 20
  --verbose VERBOSE, -ve VERBOSE  : whether to show debug messages and detections in real time or not, bool, default false
  --line LINE, -l LINE :  Place of the yellow line on screen, float between 0.0 and 1.0, default 0.75
</pre>'
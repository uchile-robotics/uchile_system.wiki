#bender_face_person

## Package Summary

[TOC]

## 1. Nodes

Todos los tópicos/servicios/parámetros de éste package llevan el namespace:
`/bender/perception/<node_name>/`.

### 1.1 Face Detection (face\_detector)
##### 1.1.1 Sensor
- Camera RGB
    * Webcam
        * Example : `roslaunch bender_sensors camera_right_eye.launch`
    * 3D sensor
        * Example : `roslaunch bender_sensors rgbd_head.launch`

##### 1.1.2 Launch
`roslaunch bender_face_person face_detector.launch`

##### 1.1.3 Subscribed Topics
- Parameter camera\_topic (sensor_msgs::Image)

##### 1.1.4 Services

- ~active (bender\_srvs/Onoff)
    * Input
        * bool select: subscribe/unsubscribe to the camera\_topic
    * Output
- ~set\_display (bender\_srvs/Onoff)
    * Input
        * bool select : open/close display window
    * Output
- ~face\_detection (bender\_srvs/ImageDetector)
    * Input
        * bool do\_EyesRot : if the eyes are detected, the images of the detected faces are rotated
    * Output
        * sensor\_msgs/Image image : Full image received
        * sensor\_msgs/Image[] faces : image of all detected faces
        * sensor\_msgs/RegionOfInterest[] BBoxes : Bounding boxes of all detected faces
        * geometry\_msgs/PoseStamped[] pose : Posestamped of all detected faces

##### 1.1.5 Parameters

- ~camera\_topic (string, default:"/bender/sensors/camera\_right\_eye/image_raw")
- ~display (bool, default:"true")
- ~scalefactor (float, default:"1.05")
- ~minNeighbors (int, default:"6")
- ~minSize (int, default:"30")
- ~fps (int, default:"25")


### 1.2 Face Recognition (face\_recognizer)

##### 1.2.1 Services

- ~add (bender\_srvs/FaceRecognition)
    * foo.
    * bar.

- ~read\_im\_db (bender\_srvs/FaceRecognition)
    * foo.
    * bar.

- ~recognize (bender\_srvs/FaceRecognition)
    * foo.
    * bar.

- ~read\_db (bender\_srvs/FaceRecognition)
    * foo.
    * bar.

- ~save\_db (bender\_srvs/FaceRecognition)
    * foo.
    * bar.

- ~recognize\_img (bender\_srvs/FaceRecognition)
    * foo.
    * bar.

##### 1.2.2 Service Clients

- /bender/vision/face\_detector/detect\_face (bender\_srvs/FaceInfo)
    * foo.
    * bar.

##### 1.2.3 Parameters

- ~cam\_name (string, default:"default\_camera")
    * foo.
    * bar.


### 1.3 Emotion Recognition (emotion_recognition)
##### 1.3.1 Sensor
- Camera RGB
    * Webcam
        * Example : `roslaunch bender_sensors camera_right_eye.launch`
    * 3D sensor
        * Example : `roslaunch bender_sensors rgbd_head.launch`

##### 1.3.2 Launch
`roslaunch bender_face_person emotion_recognition.launch`

##### 1.1.3 Subscribed Topics
- Parameter camera\_topic (sensor_msgs::Image)

##### 1.3.4 Services

- ~active (bender\_srvs/Onoff)
    * Input
        * bool select: subscribe/unsubscribe to the camera\_topic
    * Output
- ~emotion\_recognition (bender\_srvs/DetectState)
    * Input
    * Output
        * string state : detected emotion
        * float64 score : percentage of emotion

##### 1.3.3 Parameters

- ~camera\_topic (string, default:"/bender/sensors/camera\_right\_eye/image_raw")
- ~display (bool, default:"true")
- ~fps (int, default:"25")



## 2. Usage / Utilities

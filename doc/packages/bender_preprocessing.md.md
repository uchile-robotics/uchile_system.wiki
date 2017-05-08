#bender_preprocessing

## Package Summary

[TOC]

## 1. Nodes

Todos los tópicos/servicios/parámetros de éste package llevan el namespace:
`/bender/vision/<node_name>/`.

### 1.1 Face Detection/Recognition

#### 1.1.1 face\_detector

##### 1.1.1.1 Services

- ~detect\_face (bender\_srvs/FaceInfo)
    * foo.
    * bar.

##### 1.1.1.2 Service Clients

- /bender/sensors/<cam\_name\>/get\_image (bender\_srvs/ImageService)
    * foo.
    * bar.

##### 1.1.1.3 Parameters

- ~cam\_name (string, default:"default\_camera")
    * foo.
    * bar.


#### 1.1.2 face\_detector\_display

##### 1.1.2.1 Service Clients

- /bender/vision/face\_detector/detect\_face (bender\_srvs/FaceInfo)
    * foo.
    * bar.

#### 1.1.3 face\_recognizer

##### 1.1.3.1 Services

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

##### 1.1.3.2 Service Clients

- /bender/vision/face\_detector/detect\_face (bender\_srvs/FaceInfo)
    * foo.
    * bar.


### 1.2 Furniture Detection/Recognition

#### 1.2.1 door\_open\_detector

##### 1.2.1.1 Subscribed Topics

- /bender/sensors/kinect_waist/depth/image (sensor\_msgs/Image)
    * foo.
    * bar.

##### 1.2.1.2 Services

- ~is\_open (bender\_srvs/DoorDetector)
    * foo.
    * bar.

#### 1.2.2 table\_detector

##### 1.2.2.1 Published Topics

- ~margin\_cloud (sensor\_msgs/PointCloud2)
    * foo.
    * bar.

- ~margin\_segmentation (visualization\_msgs/Marker)
    * foo.
    * bar.

- ~table (visualization\_msgs/Marker)
    * foo.
    * bar.

- ~result (visualization\_msgs/Marker)
    * foo.
    * bar.

##### 1.2.2.2 Subscribed Topics

- <depth\_topic\> (sensor\_msgs/PointCloud2)
    * foo.
    * bar.

- /tf
    * foo.
    * bar.

##### 1.2.2.3 Services

- ~enable (bender\_srvs/Onoff)
    * foo.
    * bar.

- ~detection\_state (bender\_srvs/TableDetector)
    * foo.
    * bar.

##### 1.2.2.4 Parameters

- ~base\_frame (string, default:"/bender/base\_link")
    * foo.
    * bar.

- ~kinect\_frame (string, default:"/bender/sensors/kinect\_head\_link")
    * foo.
    * bar.

- ~depth\_frame (string, default:"/bender/sensors/kinect\_head\_depth\_optical\_frame")
    * foo.
    * bar.

- ~depth\_topic (string, default:"/bender/sensors/kinect\_head\_depth/points")
    * foo.
    * bar.

- ~ground\_th (double, default:0.0)
    * foo.
    * bar.

- ~margin\_depth (double, default:2.0)
    * foo.
    * bar.

- ~margin\_width (double, default:1.0)
    * foo.
    * bar.

- ~margin\_resolution (double, default:100)
    * foo.
    * bar.

- ~margin\_point\_th (int, default:10)
    * foo.
    * bar.

- ~total\_detections (int, default:50)
    * foo.
    * bar.

- ~min\_detection\_rate (double, default:70)
    * foo.
    * bar.


### 1.3 Person Tracking

#### 1.3.1 kinect_tracker

#### 1.3.2 kinect\_occlusion\_detector

#### 1.3.3 laser\_tracker



## 2. Usage / Utilities

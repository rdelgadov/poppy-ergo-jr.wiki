The markers used for camera primitives are the following:

Marker 1:

![Marker 1 from DICT6x6](https://i.imgur.com/e59xjxf.png)

Marker 2:

![Maker 2 from DICT6x6](https://i.imgur.com/Cd3Pn7z.png)

To work well with the primitive you have to print the markers with size 17cm. It's to important the size because is used to estimate the pose of the marker. 

To calibrate the camera you need to take many photos of a [chessboard](https://raw.githubusercontent.com/LongerVision/OpenCV_Examples/master/markers/pattern_chessboard.png) (9x6 is the inner corners) in different positions and angles. Save them in the poppy disk and then you can use the calibrate.py in a Jupyter notebook and give the path to solve the camera calibration.

Finally with the result.json file, you have to add the information of the intrinsec and distortion in poppy_ergo_jr.json like that:

```
 {
   "aruco_marker_detector": {
      "type": "ArucoMarkerDetector",
      "cameras": ["camera"],
      "freq": 1.0,
      "need_robot": true,
      "intrinsec":  [
        [
          645.5877048357886,
          0.0,
          320.23235836499487
        ],
        [
          0.0,
          643.757643097307,
          237.54018192336147
        ],
        [
          0.0,
          0.0,
          1.0
        ]
      ],
      "distortion": [
        [
          0.10453729927445746,
          -0.14094223830561747,
          -0.0003700058285920555,
          0.003832234861901677,
          -0.48573923647478395
        ]
      ]
 }
```


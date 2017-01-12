### Android Camera1, Camera2, Wearable 3개의 모델에 대한 UML

# 설명 
 - Client 는 Camera의 구분 없이 "AbstractCamera" 객체를 통하여 Camera Controll이 가능
 - Client 는 "CameraFactory" 를 통하여 Camera 객체에 대한 생성이 가능
 - Camera의 기능 확장이 용이함. (Zoom, Focus 등)
 - Camera의 모델 추가가 용이함.
 
![](https://github.com/kimtaesu/photofolio/blob/master/screenshot/Camera_UML.jpg)

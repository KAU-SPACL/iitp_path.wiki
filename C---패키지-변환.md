### Simulink 파일의 C++ ROS 패키지 변환

1. Matlab ROS 패키지 설치
2. ROS core 실행
```
MC = rosdevice('192.168.50.xxx, 'user', 'password');
MC.ROSFolder = 'opt/ros/melodic';
MC.CatkinWorkspace = '~/catkin_ws';
rosCore(MC)
rosinit(MC.DeviceAddress)
```
3. 빌드 및 배포   

![1](https://user-images.githubusercontent.com/41814103/113678717-e8b2ff00-96f9-11eb-96bf-671c28930ba5.PNG)
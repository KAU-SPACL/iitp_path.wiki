
## Simple Guidance
### ai_guidance_depth_hz50_200917

* 3차원 Grid 상의 좌표 배열로 나타나는 3D A*의 출력을 바탕으로 UAV의 동특성을 반영하지 않고 간단한 알고리즘을 적용해 setpoint를 계산하고 mavros를 통해 PX4 Firmware에 setpoint를 전달하는 모듈.
* 경로 계획 및 Setpoint 계산 과정에서 UAV의 동특성이 반영되지 않음에 따라 3D A* 뿐만 아니라 Holonomic point 모델을 사용하는 기타 경로 계획 알고리즘으로 얻어진 경로점들의 비행 시험을 빠르게 진행해볼 수 있음
![ai_guidance_dpth_hz50_200917](https://user-images.githubusercontent.com/41814103/113669376-a2a46e00-96ee-11eb-834e-614c59f4050a.png)
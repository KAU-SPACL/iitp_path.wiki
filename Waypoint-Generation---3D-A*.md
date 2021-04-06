
### waypoint_generation_ptHCloud_mapdata_filtering_final    
Pointcloud 데이터를 받아 빈 공간을 탐지 후 Waypoint를 자동으로 생성하는 부분과 생성된 Waypoint를 바탕으로 3D A* 경로 계획을 수행하는 부분으로 구분   

![waypoint_generation_ptCloud_mapdata_filtering_final](https://user-images.githubusercontent.com/41814103/113669415-b354e400-96ee-11eb-987f-e9fd88967925.png)

### Waypoint Generation
논문 : 
* 센서 선택의 제약을 줄이기 위해 Pointcloud를 입력으로 설정. 멀티 카메라 SLAM, 3D LiDAR SLAM 혹은 각종 mapping module의 pointcloud 출력을 입력으로 사용 가능.
* 빈 공간 감지 네트워크의 입력 크기 감소를 위해 Pointcloud를 2차원 이미지로 사영 후 빈 공간 감지.
* 감지된 빈 공간은 3차원 좌표로 변환되어 저장된 후 충돌 위험성과 기 탐색 여부를 확인하여 적절한 목표점 선정.
* 선정된 목표점은 3D A*로 넘겨져 경로 생성의 목표점으로 설정됨.

![Screenshot from 2021-04-06 16-26-07](https://user-images.githubusercontent.com/41814103/113674349-0fbb0200-96f5-11eb-979e-81fdea6f34c7.png)


### 3D A*
논문 : 
* 임의 설정된 Waypoint가 존재할 경우 해당 waypoint를 자율적으로 생성된 waypoint 보다 우선 탐색
* 사용자가 임의로 설정한 그리드 사이즈를 바탕으로 경로 탐색이 이뤄질 맵 그리드 및 그리드상 초기 지점, 이륙 지점의 좌표 설정
* Subcribe된 Pointcloud 데이터를 Scattering 하여 장애물로 설정

![Screenshot from 2021-04-06 16-27-33](https://user-images.githubusercontent.com/41814103/113674356-1184c580-96f5-11eb-8e52-ffd5a4defa73.png)
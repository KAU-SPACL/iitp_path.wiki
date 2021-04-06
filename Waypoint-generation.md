
### Waypoint Generation
논문 : 신재호; 고상호. 경로점 생성을 위한 딥러닝 기반 3 차원 포인트 클라우드에서의 빈 공간 검출 알고리즘. 한국항공우주학회 학술발표회 초록집, 2020, 204-205.
* 센서 선택의 제약을 줄이기 위해 Pointcloud를 입력으로 설정. 멀티 카메라 SLAM, 3D LiDAR SLAM 혹은 각종 mapping module의 pointcloud 출력을 입력으로 사용 가능.
* 빈 공간 감지 네트워크의 입력 크기 감소를 위해 Pointcloud를 2차원 이미지로 사영 후 빈 공간 감지.
* 감지된 빈 공간은 3차원 좌표로 변환되어 저장된 후 충돌 위험성과 기 탐색 여부를 확인하여 적절한 목표점 선정.
* 선정된 목표점은 3D A*로 넘겨져 경로 생성의 목표점으로 설정됨.

![Screenshot from 2021-04-06 16-26-07](https://user-images.githubusercontent.com/41814103/113674349-0fbb0200-96f5-11eb-979e-81fdea6f34c7.png)

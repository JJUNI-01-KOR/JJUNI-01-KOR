# 김찬중

ROS2로 로봇을 제어합니다. 실물 로봇의 자율주행과 도킹을 만들었고, Unity 디지털 트윈으로 공정을 시뮬레이션합니다.
스마트팩토리 로봇 제어 직무를 준비하고 있습니다.

<a href="https://icejoong.tistory.com"><img src="https://img.shields.io/badge/Blog-000000?style=for-the-badge&logo=tistory&logoColor=white" alt="블로그"></a> <a href="mailto:joong0731@naver.com"><img src="https://img.shields.io/badge/Email-1F6FEB?style=for-the-badge&logo=maildotru&logoColor=white" alt="메일 joong0731@naver.com"></a>

## 프로젝트

<table>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/JJUNI-01-KOR/factory-digital-twin-unity-ros2"><img src="assets/digital-twin.jpg" width="100%" alt="Unity 공장 화면과 RViz 화면"></a>
<h3><a href="https://github.com/JJUNI-01-KOR/factory-digital-twin-unity-ros2">방석 분류 라인 디지털 트윈</a></h3>
Unity 6 · ROS2 Humble · 4인 · 2026.10 ~ 11
<br><br>
로봇팔 3대와 AGV가 방석을 무게로 분류해 쌓고 운반합니다. Unity는 장비 동작만 하고 판단은 ROS2 노드가 합니다.
<br><br>
<b>맡은 것</b> Unity–ROS2 연동, 팔 집기·놓기(IK), 팔레타이징 노드
<br>
<b>해결한 문제</b> 팔이 움직이는 동안 비상정지가 늦게 전달되던 원인을 ROS-TCP-Endpoint의 실행기 스레드 수에서 찾아 고쳤습니다.
<br><br>
<a href="https://github.com/JJUNI-01-KOR/factory-digital-twin-unity-ros2#readme">시연 영상 보기</a>
</td>
<td width="50%" valign="top">
<a href="https://github.com/JJUNI-01-KOR/Turtlebot3-Guide-Robot"><img src="assets/guide-robot.jpg" width="100%" alt="TurtleBot3 방문자 안내 로봇"></a>
<h3><a href="https://github.com/JJUNI-01-KOR/Turtlebot3-Guide-Robot">방문자 안내 로봇</a></h3>
TurtleBot3 실물 · Nav2 · ArUco · 2인 · 2026.07 ~ 08
<br><br>
화면에서 목적지를 고르면 Nav2로 안내하고, 끝나면 ArUco 마커를 보고 충전 스테이션에 스스로 도킹합니다.
<br><br>
<b>맡은 것</b> 임무 상태 기계, 정밀 도킹, 음성 안내
<br>
<b>해결한 문제</b> 후방 초음파가 0.5 Hz로 들어와 장애물 정지에 8초가 걸리던 것을 9.5 Hz, 0.96초로 줄였습니다.
<br><br>
<a href="https://github.com/JJUNI-01-KOR/Turtlebot3-Guide-Robot/blob/main/docs/Demo_Video/Play_Demo.mp4">시연 영상 보기</a>
</td>
</tr>
</table>

## 경력·교육

| 기간 | 내용 |
|---|---|
| 2026.03 ~ 현재 | 메가존클라우드 부트캠프, Physical AI & Digital Twin 과정 (2026.12 수료 예정) |
| 2025.01 ~ 2025.05 | ㈜테스프 기업부설연구소 인턴: Raspberry Pi 4에서 ROS2, RGB-D/LiDAR 3D SLAM, Tello 드론 제어 |
| 2020.03 ~ 2026.02 | 경운대학교 항공소프트웨어공학 학사 |

## 기술

<table>
<tr><td width="110"><b>주로 쓰는 것</b></td><td>
<img src="https://img.shields.io/badge/ROS2_Humble-22314E?style=flat-square&logo=ros&logoColor=white" alt="ROS2 Humble">
<img src="https://img.shields.io/badge/Nav2-22314E?style=flat-square&logo=ros&logoColor=white" alt="Nav2">
<img src="https://img.shields.io/badge/slam__toolbox-22314E?style=flat-square&logo=ros&logoColor=white" alt="slam  toolbox">
<img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python">
<img src="https://img.shields.io/badge/OpenCV_(ArUco)-5C3EE8?style=flat-square&logo=opencv&logoColor=white" alt="OpenCV (ArUco)">
<img src="https://img.shields.io/badge/PyQt5-41CD52?style=flat-square&logo=qt&logoColor=white" alt="PyQt5">
<img src="https://img.shields.io/badge/Unity_6-000000?style=flat-square&logo=unity&logoColor=white" alt="Unity 6">
<img src="https://img.shields.io/badge/C%23-512BD4?style=flat-square" alt="C#">
</td></tr>
<tr><td><b>써 본 것</b></td><td>
<img src="https://img.shields.io/badge/C%2B%2B-00599C?style=flat-square&logo=cplusplus&logoColor=white" alt="C++">
<img src="https://img.shields.io/badge/RTAB--Map-22314E?style=flat-square&logo=ros&logoColor=white" alt="RTAB-Map">
<img src="https://img.shields.io/badge/TensorRT-76B900?style=flat-square&logo=nvidia&logoColor=white" alt="TensorRT">
</td></tr>
<tr><td><b>환경</b></td><td>
<img src="https://img.shields.io/badge/Ubuntu_22.04-E95420?style=flat-square&logo=ubuntu&logoColor=white" alt="Ubuntu 22.04">
<img src="https://img.shields.io/badge/Raspberry_Pi_4-A22846?style=flat-square&logo=raspberrypi&logoColor=white" alt="Raspberry Pi 4">
<img src="https://img.shields.io/badge/TurtleBot3-000000?style=flat-square&logo=ros&logoColor=22C3E6" alt="TurtleBot3">
</td></tr>
</table>

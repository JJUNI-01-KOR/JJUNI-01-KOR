# 김찬중

ROS2로 실물 로봇을 제어합니다. 협동로봇 FR5로 주문형 큐브 정렬·적재 시스템을, TurtleBot3로 안내·도킹 로봇을 만들었습니다.
로봇 제어 SW 직무를 준비하고 있습니다.

<a href="https://icejoong.tistory.com"><img src="https://img.shields.io/badge/Blog-000000?style=for-the-badge&logo=tistory&logoColor=white" alt="블로그"></a> <a href="mailto:joong0731@naver.com"><img src="https://img.shields.io/badge/Email-1F6FEB?style=for-the-badge&logo=maildotru&logoColor=white" alt="메일 joong0731@naver.com"></a>

## 프로젝트

<table>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/JJUNI-01-KOR/choco_main_project_FR5"><img src="assets/fr5-cell.jpg" width="100%" alt="협동로봇 FR5 작업 셀"></a>
<h3><a href="https://github.com/JJUNI-01-KOR/choco_main_project_FR5">비전 인식과 강화학습 기반 주문형 큐브 정렬·적재 로봇 시스템</a></h3>
협동로봇 Fairino FR5 · RealSense D435 · ROS2 · 3인 · 2026.11 ~ 12
<br><br>
색과 숫자를 주문하면 글자 큐브를 나열하고, 벨트로 온 색 큐브를 3층으로 쌓은 뒤 스스로 회수합니다. 주문 한 건을 사람 개입 없이 1052초에 끝냈습니다.
<br><br>
<b>맡은 것</b> 주문 상태 머신(task_manager), 벨트 끝 인식·보충, 탑 쌓기, 컨베이어 노드
<br>
<b>해결한 문제</b> 벨트 끝에서 뒤쪽 큐브를 잘못 골라 보정값이 168 mm까지 튀던 것을, 기준점에 가장 가까운 큐브를 고르게 바꿔 허용 범위(15 mm) 안으로 잡았습니다. 탑 2층이 5.6 mm 어긋나던 것을 기준값을 다시 재서 1 mm 안으로 줄였습니다.
<br><br>
<a href="https://youtu.be/Tf7NJavpxVw">시연 영상 보기</a> · <a href="https://github.com/JJUNI-01-KOR/choco_main_project_FR5#readme">자세히 보기</a>
</td>
<td width="50%" valign="top">
<a href="https://github.com/JJUNI-01-KOR/Turtlebot3-Guide-Robot"><img src="assets/guide-robot.jpg" width="100%" alt="TurtleBot3 방문자 안내 로봇"></a>
<h3><a href="https://github.com/JJUNI-01-KOR/Turtlebot3-Guide-Robot">방문자 안내 로봇</a></h3>
TurtleBot3 실물 · Nav2 · ArUco · 2인 · 2026.07 ~ 08
<br><br>
TFT 화면에서 목적지를 고르면 Nav2로 안내하고, 끝나면 스스로 돌아와 ArUco 마커를 보고 도킹합니다. 안내부터 도킹까지 사람 개입 없이 완주했습니다.
<br><br>
<b>맡은 것</b> 임무 상태 머신·안전정지, ArUco 정밀 도킹, TFT 화면
<br>
<b>해결한 문제</b> 후방 초음파가 0.5 Hz로 들어와 장애물 정지에 8초가 걸리던 것을 9.5 Hz, 0.96초로 줄였습니다.
<br><br>
<a href="https://github.com/JJUNI-01-KOR/Turtlebot3-Guide-Robot/blob/main/docs/Demo_Video/Play_Demo.mp4">시연 영상 보기</a>
</td>
</tr>
</table>

그 외: [방석 분류 라인 디지털 트윈](https://github.com/JJUNI-01-KOR/factory-digital-twin-unity-ros2) (Unity 6 · ROS2 · 4인 · 2026.10 ~ 11)

## 경력·교육

| 기간 | 내용 |
|---|---|
| 2026.03 ~ 2026.12 | 메가존클라우드 부트캠프, Physical AI 로봇 프로그래밍 + 디지털트윈 개발자 과정 (**최우수 수료**) |
| 2025.01 ~ 2025.05 | ㈜테스프 기업부설연구소 인턴: Raspberry Pi 4에서 ROS2, RGB-D/LiDAR 3D SLAM, Tello 드론 제어 |
| 2020.03 ~ 2026.02 | 경운대학교 항공소프트웨어공학 학사 |

## 기술

<table>
<tr><td width="110"><b>주로 쓰는 것</b></td><td>
<img src="https://img.shields.io/badge/ROS2_Humble-22314E?style=flat-square&logo=ros&logoColor=white" alt="ROS2 Humble">
<img src="https://img.shields.io/badge/Nav2-22314E?style=flat-square&logo=ros&logoColor=white" alt="Nav2">
<img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python">
<img src="https://img.shields.io/badge/OpenCV_(ArUco_%C2%B7_HSV)-5C3EE8?style=flat-square&logo=opencv&logoColor=white" alt="OpenCV (ArUco, HSV)">
<img src="https://img.shields.io/badge/RealSense_D435-0071C5?style=flat-square&logo=intel&logoColor=white" alt="RealSense D435">
<img src="https://img.shields.io/badge/Fairino_FR5-000000?style=flat-square" alt="Fairino FR5">
</td></tr>
<tr><td><b>써 본 것</b></td><td>
<img src="https://img.shields.io/badge/C%2B%2B-00599C?style=flat-square&logo=cplusplus&logoColor=white" alt="C++">
<img src="https://img.shields.io/badge/C%23-512BD4?style=flat-square" alt="C#">
<img src="https://img.shields.io/badge/Unity_6-000000?style=flat-square&logo=unity&logoColor=white" alt="Unity 6">
<img src="https://img.shields.io/badge/PyQt5-41CD52?style=flat-square&logo=qt&logoColor=white" alt="PyQt5">
<img src="https://img.shields.io/badge/slam__toolbox-22314E?style=flat-square&logo=ros&logoColor=white" alt="slam_toolbox">
<img src="https://img.shields.io/badge/RTAB--Map-22314E?style=flat-square&logo=ros&logoColor=white" alt="RTAB-Map">
<img src="https://img.shields.io/badge/TensorRT-76B900?style=flat-square&logo=nvidia&logoColor=white" alt="TensorRT">
</td></tr>
<tr><td><b>환경</b></td><td>
<img src="https://img.shields.io/badge/Ubuntu_22.04-E95420?style=flat-square&logo=ubuntu&logoColor=white" alt="Ubuntu 22.04">
<img src="https://img.shields.io/badge/Raspberry_Pi_4-A22846?style=flat-square&logo=raspberrypi&logoColor=white" alt="Raspberry Pi 4">
<img src="https://img.shields.io/badge/Arduino-00878F?style=flat-square&logo=arduino&logoColor=white" alt="Arduino">
<img src="https://img.shields.io/badge/Git_%C2%B7_GitHub-181717?style=flat-square&logo=github&logoColor=white" alt="Git, GitHub">
<img src="https://img.shields.io/badge/TurtleBot3-000000?style=flat-square&logo=ros&logoColor=22C3E6" alt="TurtleBot3">
</td></tr>
</table>

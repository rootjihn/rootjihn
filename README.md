<h1 align="center">Hi, I'm Jinwon Park 👋</h1>

<p align="center">
  <b>Embedded AI · Computer Vision · Control System Developer</b><br/>
  Python · C/C++ · JavaScript · Raspberry Pi · ESP32 · STM32 · YOLOv8 · OpenCV
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white"/>
  <img src="https://img.shields.io/badge/C++-00599C?style=flat-square&logo=cplusplus&logoColor=white"/>
  <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black"/>
  <img src="https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white"/>
  <img src="https://img.shields.io/badge/Raspberry%20Pi-A22846?style=flat-square&logo=raspberrypi&logoColor=white"/>
  <img src="https://img.shields.io/badge/ESP32-000000?style=flat-square"/>
  <img src="https://img.shields.io/badge/STM32-03234B?style=flat-square&logo=stmicroelectronics&logoColor=white"/>
  <img src="https://img.shields.io/badge/YOLOv8-111111?style=flat-square"/>
  <img src="https://img.shields.io/badge/OpenCV-5C3EE8?style=flat-square&logo=opencv&logoColor=white"/>
</p>

---

## About Me

전자공학 기반으로 임베디드 시스템, AI 비전, 하드웨어 제어 시스템을 학습하고 개발하고 있습니다.

단순히 모델을 실행하는 것보다,  
**AI 인식 결과를 실제 장치 제어와 연결하는 시스템**에 관심이 있습니다.

현재는 Raspberry Pi, ESP32, STM32 같은 보드와 Python/C++ 기반 제어 로직을 활용하여  
Computer Vision, LLM, Web Dashboard, Serial Communication이 결합된 프로젝트를 진행하고 있습니다.

---

## Main Tech Stack

### AI / Computer Vision
<p>
  <img src="https://img.shields.io/badge/YOLOv8-111111?style=flat-square"/>
  <img src="https://img.shields.io/badge/OpenCV-5C3EE8?style=flat-square&logo=opencv&logoColor=white"/>
  <img src="https://img.shields.io/badge/Ultralytics-111111?style=flat-square"/>
  <img src="https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white"/>
</p>

- YOLOv8 기반 객체 탐지
- Custom Dataset 학습 및 추론
- OpenCV 기반 실시간 영상 처리
- 객체 탐지 결과를 데이터로 가공

### Embedded / Hardware
<p>
  <img src="https://img.shields.io/badge/Raspberry%20Pi%205-A22846?style=flat-square&logo=raspberrypi&logoColor=white"/>
  <img src="https://img.shields.io/badge/ESP32-000000?style=flat-square"/>
  <img src="https://img.shields.io/badge/STM32-03234B?style=flat-square&logo=stmicroelectronics&logoColor=white"/>
  <img src="https://img.shields.io/badge/UART%20Serial-555555?style=flat-square"/>
</p>

- Raspberry Pi 기반 AI 추론 시스템 구성
- ESP32 기반 OLED 출력 및 하드웨어 제어
- STM32 보드와 Serial Communication 연동
- UART 기반 보드 간 데이터 송수신

### Backend / Web Dashboard
<p>
  <img src="https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white"/>
  <img src="https://img.shields.io/badge/Express-000000?style=flat-square&logo=express&logoColor=white"/>
  <img src="https://img.shields.io/badge/Socket.IO-010101?style=flat-square&logo=socketdotio&logoColor=white"/>
  <img src="https://img.shields.io/badge/Three.js-000000?style=flat-square&logo=threedotjs&logoColor=white"/>
  <img src="https://img.shields.io/badge/Chart.js-FF6384?style=flat-square&logo=chartdotjs&logoColor=white"/>
</p>

- Node.js / Express 기반 서버 구성
- Socket.IO 기반 실시간 상태 반영
- Three.js 기반 3D 시뮬레이션
- Chart.js 기반 데이터 시각화
- HTML/CSS/JavaScript 기반 대시보드 구현

### Languages
<p>
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white"/>
  <img src="https://img.shields.io/badge/C++-00599C?style=flat-square&logo=cplusplus&logoColor=white"/>
  <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black"/>
  <img src="https://img.shields.io/badge/Shell-4EAA25?style=flat-square&logo=gnubash&logoColor=white"/>
</p>

---

## Featured Projects

### AI Smart DoorLock System

Raspberry Pi 5와 ESP32를 UART Serial 통신으로 연결한 AI 안면 인식 스마트 도어락 시스템입니다.

- YOLOv8 Custom Dataset 기반 사용자 얼굴 인식
- Raspberry Pi 5에서 실시간 AI 추론 수행
- ESP32에서 OLED 출력 및 도어락 제어 로직 수행
- UART Serial 통신을 통한 보드 간 데이터 전달
- OpenCV 기반 프레임 처리 및 색상 보정

**Tech Stack**  
`Python` `C++` `Raspberry Pi 5` `ESP32` `YOLOv8` `OpenCV` `UART Serial`

---

### YOLOv8 Traffic Dashboard

YOLOv8 객체 탐지 모델을 활용하여 도로 내 차량을 탐지하고, 차선별 혼잡도를 웹 대시보드로 시각화한 프로젝트입니다.

- 도로 영상 기반 차량 객체 탐지
- 차선 영역 기준 차량 수 계산
- 혼잡도 데이터를 JSON 형태로 저장
- 웹 대시보드에서 분석 결과 시각화

**Tech Stack**  
`Python` `YOLOv8` `OpenCV` `NumPy` `HTML` `CSS` `JavaScript`

---

### LLM-STM Rocket Launch Simulation

자연어 명령, 웹 대시보드, STM32 하드웨어 연동을 결합한 로켓 발사 시뮬레이션 관제 시스템입니다.

- LLM을 통한 자연어 명령 해석
- ARM / LAUNCH / ABORT 상태 제어
- Socket.IO 기반 실시간 상태 반영
- Three.js 기반 3D 로켓 시뮬레이션
- STM32 보드와 Serial Communication 연동

**Tech Stack**  
`JavaScript` `Node.js` `Express` `Socket.IO` `Three.js` `Chart.js` `Ollama` `Python` `STM32`

---

### LLM-Modbus-Raspberry-Pi-Control-System

LLM과 Raspberry Pi 기반 제어 시스템을 연결하기 위한 프로젝트입니다.

- Python 기반 client/server 구조
- LLM 명령과 제어 시스템 연결 실험
- Raspberry Pi 환경에서의 제어 시스템 구성
- Modbus 기반 장치 제어 구조 학습

**Tech Stack**  
`Python` `Raspberry Pi` `Modbus` `Client-Server Architecture`

---

## What I'm Interested In

- Embedded AI System
- Computer Vision
- Hardware Control
- Serial Communication
- LLM-based Control Interface
- Web-based Monitoring Dashboard
- Raspberry Pi / ESP32 / STM32 Projects

---

## GitHub Stats

<p align="center">
  <img src="https://github-readme-stats.vercel.app/api?username=rootjihn&show_icons=true&theme=default" height="160"/>
  <img src="https://github-readme-stats.vercel.app/api/top-langs/?username=rootjihn&layout=compact&theme=default" height="160"/>
</p>

---

## Contact

<p>
  <a href="https://github.com/rootjihn">
    <img src="https://img.shields.io/badge/GitHub-rootjihn-181717?style=flat-square&logo=github"/>
  </a>
</p>

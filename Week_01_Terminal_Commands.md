# Week 01 터미널 명령어 정리

2026.11.30 ~ 2026.12.03

> Ubuntu 24.04 / Bash / ROS2 Jazzy 강의 기준. 실행 결과는 정상 실행 시의 예상 결과이며 실측값이 아니다. 예시 사용자 이름, IP, PID, 파일명은 실제 값으로 바꾼다. `{}`가 아닌 `<...>`로 표시한 자리표시자는 그대로 입력하지 않는다. 삭제·덮어쓰기·업그레이드 명령은 필요한 상황에서만 실행한다.

---

## DAY 01 (2026.11.30) — Physical AI와 Ubuntu 개발환경

### 네트워크 지연 측정 및 시스템 확인

출처: Day01 50, 55~60페이지

| 코드 | 실행 했을 때 | 목적 |
| --- | --- | --- |
| `ping -c 4 8.8.8.8` | 4회 응답을 요청하며 time=에 왕복 시간(ms)이 표시됨 | 네트워크 연결과 지연 측정 |
| `cat /etc/os-release` | VERSION_ID, VERSION_CODENAME 등 OS 정보 표시 | Ubuntu 버전 확인 |
| `df -h /` | 루트 파일시스템의 전체·사용·남은 용량 표시 | 업그레이드에 필요한 여유 공간(강의 기준 15GB) 확인 |
| `ls /opt/ros` | 설치된 ROS 배포판 폴더가 표시됨 | 기존 Humble 설치 여부 확인 |

### Ubuntu 업그레이드 (22.04에서 24.04로 올리는 경우)

출처: Day01 56~60페이지

| 코드 | 실행 했을 때 | 목적 |
| --- | --- | --- |
| `sudo apt remove -y '~nros-humble-*'` | 일치하는 Humble 패키지가 제거됨 | 기존 ROS2 Humble 정리 |
| `sudo apt autoremove -y` | 더 이상 필요하지 않은 자동 설치 패키지 제거 | 불필요한 의존성 정리 |
| `sudo rm -f /etc/apt/sources.list.d/ros2*` | 일치하는 ROS2 저장소 설정 파일 삭제 | 이전 배포판 저장소 정리 (삭제 대상 확인 필요) |
| `sudo apt update` | 패키지 목록을 최신 상태로 갱신 | 설치 및 업데이트 준비 |
| `sudo apt full-upgrade` | 의존성 변경을 포함하여 패키지 업데이트 | 현재 Ubuntu의 패키지를 최신 상태로 준비 |
| `sudo reboot` | 컴퓨터가 재부팅됨 | 업데이트 적용 후 다시 시작 |
| `sudo do-release-upgrade -c` | 업그레이드 가능한 Ubuntu 버전 표시 | 실제 변경 없이 24.04 업그레이드 가능 여부 확인 |
| `sudo apt install -y update-manager-core` | 업그레이드 관리 도구 설치 | 업그레이드 확인이 되지 않을 때 준비 |
| `sudo sed -i 's/^Prompt=.*/Prompt=lts/' /etc/update-manager/release-upgrades` | Prompt 설정이 lts로 변경됨 | LTS 버전으로 업그레이드하도록 설정 |
| `sudo do-release-upgrade` | 대화형 OS 업그레이드 시작 | Ubuntu 24.04로 변경 (백업·대상 버전 확인 후 실행) |

---

## DAY 02 (2026.12.01) — 실시간성과 ROS2

### 지터 측정 및 ROS2 환경 설정

출처: Day02 21~22, 40~42, 52~53페이지

| 코드 | 실행 했을 때 | 목적 |
| --- | --- | --- |
| `gnome-text-editor ~/jitter.py` | 텍스트 편집기에서 jitter.py가 열림 | 지터 측정용 Python 파일 작성 |
| `python3 ~/jitter.py` | 목표·최소·평균·최대 주기와 지터 표시 | 실행 간격의 변동 측정 (강의 스크립트 필요) |
| `source /opt/ros/jazzy/setup.bash` | 현재 셸에서 ROS2 관련 환경변수 설정 | ROS2 명령 및 패키지를 사용할 수 있게 준비 |
| `echo $ROS_DISTRO` | 정상 설정 시 jazzy 출력 | ROS2 배포판 확인 |
| `echo "source /opt/ros/jazzy/setup.bash" >> ~/.bashrc` | 설정 파일 끝에 ROS2 환경 로드 명령 추가 | 새 Bash 터미널에서 자동으로 ROS2 환경 적용 |
| `tail ~/.bashrc` | 설정 파일 마지막 10줄 출력 | ROS2 source 줄이 있는지 확인 |
| `nano ~/.bashrc` | 설정 파일을 편집기로 열기 | 잘못된 Humble 경로 등 수정 |
| `ros2 run demo_nodes_py talker` | 1초마다 메시지를 발행하고 출력 | ROS2 발행 노드 테스트 |
| `ros2 run demo_nodes_py listener` | talker의 메시지를 수신하고 출력 | ROS2 구독 노드 테스트 |

### Turtlesim 및 토픽 확인

출처: Day02 6, 42~51페이지

| 코드 | 실행 했을 때 | 목적 |
| --- | --- | --- |
| `ros2 run turtlesim turtlesim_node` | 거북이 시뮬레이터 창 실행 | 거북이 노드 실행 |
| `ros2 run turtlesim turtle_teleop_key` | 방향키 입력에 따라 거북이 움직임 | 키보드로 속도 명령 발행 |
| `ros2 node list` | /turtlesim, /teleop_turtle 등 노드 이름 표시 | 실행 중인 노드 확인 |
| `ros2 topic list` | /turtle1/cmd_vel, /turtle1/pose 등 표시 | 통신 토픽 확인 |
| `ros2 topic info /turtle1/cmd_vel` | 메시지 타입과 발행자·구독자 수 표시 | 속도 명령 토픽의 통신 구조 확인 |
| `rqt_graph` | 노드와 토픽의 연결이 그래프로 표시됨 | ROS2 구성도 시각화 |
| `ros2 topic hz /turtle1/pose` | average rate 약 62Hz와 간격 통계 표시 | 위치 토픽의 발행 빈도 측정 |
| `ros2 topic echo /turtle1/cmd_vel` | linear, angular 필드 등 메시지 내용 출력 | 실제 속도 명령 확인 |
| `ros2 topic hz /turtle1/cmd_vel` | 속도 명령이 발행될 때 빈도 표시 | 키 입력 여부에 따른 발행 빈도 확인 |
| `ros2 topic pub --rate 1 /turtle1/cmd_vel geometry_msgs/msg/Twist "{linear: {x: 1.0}, angular: {z: 1.0}}"` | 1Hz로 속도 명령을 보내 거북이가 원을 그림 | 터미널에서 직접 선속도와 각속도 제어 |
| `ros2 topic pub --rate 0.5 /turtle1/cmd_vel geometry_msgs/msg/Twist "{linear: {x: 1.0}, angular: {z: 1.0}}"` | 2초마다 명령을 발행하여 중간에 거북이가 정지할 수 있음 | 발행 주기와 약 1초 명령 타임아웃 비교 |
| `ros2 topic pub --help` | 발행 명령의 옵션과 사용법 출력 | --rate 등 옵션 확인 |
| `ros2 interface show geometry_msgs/msg/Twist` | Twist 메시지의 linear, angular 구조 표시 | 속도 메시지 필드 확인 |
| `ros2 topic info /cmd_vel` | 해당 토픽의 정보 표시 (존재하는 경우) | 잘못된 토픽에 구독자가 있는지 확인 |

### 로봇 패키지 설치 (선택)

출처: Day02 로봇 패키지 미리 설치 페이지

| 코드 | 실행 했을 때 | 목적 |
| --- | --- | --- |
| `sudo apt install -y ros-jazzy-turtlebot3 ros-jazzy-turtlebot3-simulations ros-jazzy-open-manipulator` | TurtleBot3, 시뮬레이션, OpenMANIPULATOR 패키지 설치 | 이후 로봇 실습 준비 |
| `ros2 pkg list \| grep -E "turtlebot3\|open_manipulator"` | 이름이 일치하는 ROS2 패키지 표시 | 패키지가 정상 설치되었는지 확인 |

---

## DAY 03 (2026.12.02) — 리눅스 구조와 터미널 명령어

### 파일시스템 및 경로

출처: Day03 17, 24, 47~48페이지

| 코드 | 실행 했을 때 | 목적 |
| --- | --- | --- |
| `pwd` | 현재 작업 폴더의 절대경로 출력 | 현재 위치 확인 |
| `ls` | 현재 폴더의 파일 및 폴더 목록 출력 | 파일 목록 확인 |
| `ls /` | 루트 디렉터리의 목록 출력 | 리눅스 최상위 구조 확인 |
| `ls ~` | 홈 폴더의 파일 및 폴더 표시 | 다운로드 폴더 이름 등 확인 |
| `ls -l` | 파일 종류, 권한, 소유자, 크기 등 표시 | 상세 정보 확인 |
| `ls -a` | 숨김 파일까지 출력 | .bashrc 같은 설정 파일 찾기 |
| `ls /opt/ros/jazzy` | Jazzy 설치 폴더의 내용 표시 | ROS2 설치 위치 확인 |
| `ls /dev \| wc -l` | /dev 목록의 줄 수 출력 | USB 연결 전후 장치 목록 개수 비교 |
| `sudo dmesg \| tail -n 5` | 커널의 최근 메시지 5줄 출력 | USB 연결 등 장치 이벤트 확인 |
| `ls -l /dev/tty0 /dev/ttyS0` | 문자 장치 유형 및 권한·그룹 표시 (장치 존재 시) | 장치 파일의 권한 구조 확인 |
| `cd /` | 최상위 디렉터리로 이동 | 루트 위치로 이동 |
| `cd /opt/ros` | ROS 설치 상위 폴더로 이동 | 절대경로 이동 |
| `cd ..` | 상위 폴더로 이동 | 한 단계 위로 이동 |
| `cd -` | 직전에 있던 폴더로 이동 | 이전 작업 위치로 돌아가기 |
| `cd ~` | 현재 사용자의 홈 폴더로 이동 | 홈으로 돌아가기 |

### 파일·폴더 생성, 복사, 이동, 삭제

출처: Day03 26, 50~51페이지

| 코드 | 실행 했을 때 | 목적 |
| --- | --- | --- |
| `mkdir practice` | practice 폴더 생성 | 연습 공간 만들기 |
| `cd practice` | practice 폴더로 이동 | 작업 위치 변경 |
| `mkdir -p a/b` | a와 그 하위 b 폴더를 한 번에 생성 | 중간 경로까지 생성 |
| `touch note.txt` | 파일이 없으면 빈 파일 생성, 있으면 시간 정보 갱신 | 파일 준비 |
| `cp note.txt copy.txt` | note.txt 내용을 copy.txt에 복사 | 파일 복제 |
| `cp -r <원본폴더> <대상폴더>` | 폴더와 하위 내용을 복사 | 디렉터리 전체 복제 (강의 옵션 예시) |
| `mv copy.txt a/` | copy.txt가 a 폴더로 이동 | 파일 이동 |
| `ls a` | a 폴더의 내용 출력 | 복사·이동 결과 확인 |
| `rm note.txt` | note.txt 삭제 (휴지통을 거치지 않음) | 불필요한 파일 제거 |
| `rm -r practice` | practice 폴더와 내부 파일 삭제 | 연습 폴더 제거 (경로 확인 필수) |

### 파일 내용 읽기·검색·출력 연결

출처: Day03 27~28, 40, 50~51, 63페이지

| 코드 | 실행 했을 때 | 목적 |
| --- | --- | --- |
| `cat a.log` | 파일 전체 내용 출력 | 짧은 로그 확인 |
| `less a.log` | 파일을 화면 단위로 표시 (q로 종료) | 긴 로그 읽기 |
| `head -n 5 a.log` | 처음 5줄 출력 | 파일 앞부분 확인 |
| `tail -n 5 a.log` | 마지막 5줄 출력 | 최근 로그 확인 |
| `tail -f a.log` | 새로 추가되는 줄을 계속 출력 (Ctrl+C로 종료) | 실시간 로그 감시 |
| `grep "ERROR" a.log` | ERROR를 포함한 줄 출력 | 오류 메시지 검색 |
| `grep -c "ERROR" logs/robot_day1.log` | ERROR를 포함한 줄 수 출력 | 오류 발생 줄 수 확인 |
| `grep -c "timeout" logs/robot_day1.log` | timeout을 포함한 줄 수 출력 | 특정 오류 유형의 빈도 확인 |
| `find ~ -name "*.log"` | 홈 폴더 하위에서 이름이 .log로 끝나는 항목 검색 | 로그 위치 찾기 |
| `ls /usr/bin` | 프로그램 파일 목록 출력 | 명령어 파일 확인 |
| `ls /usr/bin \| grep python` | python이 포함된 이름만 표시 | 파이프로 검색 결과 필터링 |
| `ls /usr/bin \| wc -l` | 출력 줄 수를 표시 | 목록 개수 계산 |
| `ls /usr/bin > list.txt` | 목록을 list.txt에 저장하며 기존 내용 덮어씀 | 명령 출력 파일로 저장 |
| `grep python list.txt` | 저장된 목록에서 python이 있는 줄 출력 | 기록된 파일 검색 |
| `rm list.txt` | list.txt 삭제 | 연습 파일 정리 |
| `echo hello > a.txt` | hello 한 줄을 파일에 저장하고 기존 내용 덮어씀 | 리다이렉션 > 동작 확인 |
| `echo hello >> a.txt` | 파일 끝에 hello 한 줄 추가 | 리다이렉션 >> 동작 확인 |
| `cat a.txt` | 저장한 내용 출력 | 덮어쓰기와 이어 쓰기 결과 비교 |

### 권한 및 관리자 명령

출처: Day03 30~32, 38~41, 63~64페이지

| 코드 | 실행 했을 때 | 목적 |
| --- | --- | --- |
| `echo 'echo hi' > run.sh` | echo hi 명령이 들어 있는 파일 생성 또는 덮어쓰기 | 실행 권한 연습 파일 만들기 |
| `ls -l run.sh` | run.sh의 권한 표시 | 실행 권한 x 확인 |
| `chmod +x run.sh` | 실행 권한 부여 | 스크립트 직접 실행 허용 |
| `./run.sh` | 연습 파일이면 hi 출력 (실행 권한 필요) | 현재 폴더의 스크립트 실행 |
| `chmod -x run.sh` | 실행 권한 제거 | 실행 권한 변경 비교 |
| `chmod --help` | chmod 옵션 및 사용법 출력 | 권한 변경 명령 학습 |
| `sudo chown $USER:$USER <파일>` | 지정 파일의 소유자와 그룹 변경 | 실수로 root 소유가 된 사용자 파일 복구 (그룹 확인 필요) |
| `sudo apt install <패키지명>` | 지정 패키지 설치 | 필요한 소프트웨어 설치 |
| `apt search <검색어>` | 검색어와 관련된 패키지 표시 | 패키지 이름 찾기 |
| `nano <파일명>` | 터미널 편집기 실행 | 텍스트 및 설정 파일 수정 |
| `man ls` | ls 매뉴얼 표시 (q로 종료) | 명령의 세부 옵션 확인 |
| `cp /etc/skel/.bashrc ~/` | 기본 .bashrc로 덮어씀 | 설정 파일을 실수로 덮어썼을 때 복구 (기존 설정 백업 후 ROS2 설정 재등록) |

### 프로세스와 백그라운드 실행

출처: Day03 17, 33~35, 54, 64~65페이지

| 코드 | 실행 했을 때 | 목적 |
| --- | --- | --- |
| `ps aux` | 실행 중인 프로세스의 PID 및 정보 표시 | 프로세스 목록 확인 |
| `ps aux \| head` | 프로세스 목록의 첫 10줄 출력 | PID와 목록 일부 확인 |
| `top` | CPU·메모리 사용량 등 실시간 표시 (q로 종료) | 시스템 자원 사용 상태 확인 |
| `ros2 run demo_nodes_py talker &` | talker가 백그라운드에서 실행됨 | 다른 명령을 동시에 입력하며 ROS2 실행 |
| `pgrep -af talker` | talker 관련 PID와 전체 명령줄 출력 | 종료할 프로세스 찾기 |
| `sleep 300 &` | 300초 대기 프로세스를 백그라운드 실행 | 프로세스 관리 연습 |
| `sleep 200 &` | 200초 대기 프로세스를 백그라운드 실행 | 같은 연습을 다른 시간값으로 반복 |
| `pgrep -af "sleep 300"` | 일치하는 대기 프로세스의 PID와 명령 표시 | 종료 대상 확인 |
| `kill <PID>` | 대상 프로세스에 종료 신호 전달 | 프로세스 종료 요청 |
| `kill -9 <PID>` | 대상 프로세스를 강제 종료 | 일반 종료가 실패한 경우 마지막 수단 |
| `pgrep --help` | pgrep 옵션 표시 | PID 검색 옵션 확인 |
| `man kill` | kill의 매뉴얼 표시 | 종료 신호의 의미 확인 |
| `ros2 run turtlesim turtlesim_node > ~/turtle_log.txt 2>&1 &` | 거북이 창이 열리고 표준 출력·오류가 파일에 기록됨 | ROS2 백그라운드 실행과 로그 저장 |
| `sleep 3; tail -n 3 ~/turtle_log.txt` | 3초 기다린 뒤 로그 마지막 3줄 표시 | 노드의 로그 출력 확인 |
| `pgrep -af turtlesim` | ros2 run 및 turtlesim_node 관련 PID 표시 | 거북이 관련 프로세스 확인 |
| `kill <PID1> <PID2>` | 확인한 두 프로세스에 종료 신호 전달 | 실습에서 실행한 거북이 노드 종료 |

### 환경변수

출처: Day03 36, 40, 51페이지

| 코드 | 실행 했을 때 | 목적 |
| --- | --- | --- |
| `echo $HOME` | 사용자의 홈 디렉터리 출력 | 홈 경로 확인 |
| `echo $PATH` | 실행 명령어를 찾는 디렉터리 목록 출력 | 명령 탐색 경로 확인 |
| `printenv \| grep ROS` | ROS가 포함된 환경변수만 표시 | ROS2 환경 확인 |
| `export MY_NAME=kim` | 현재 셸과 이후 실행하는 자식 프로세스에 환경변수 설정 | 일시적으로 설정값 지정 |
| `echo $MY_NAME` | 설정된 MY_NAME 값 출력 (없으면 빈 줄) | 환경변수 확인 |
| `echo 'export MY_NAME=kim' >> ~/.bashrc` | 설정 파일 끝에 export 명령 추가 | 새 Bash 터미널에서도 같은 설정 사용 |
| `source ~/.bashrc` | 현재 셸에서 설정 파일 실행 | 변경한 설정 즉시 적용 |
| `echo $L1_TEAM` | 현재 L1_TEAM 값 출력 | 실습 팀 환경변수 확인 |

### 리눅스 과제 및 거북이 그림 스크립트

출처: Day03 7~8, 48~55, 59~66페이지

| 코드 | 실행 했을 때 | 목적 |
| --- | --- | --- |
| `mv ~/Downloads/*_l1_linux.sh ~/` | 다운로드한 실습용 스크립트를 홈 폴더로 이동 | 과제 준비 |
| `bash make_l1_linux.sh` | ~/l1_linux와 실습 파일을 새로 생성 | 과제 환경 준비 (기존 연습 폴더 삭제·재생성에 주의) |
| `ls ~/l1_linux` | answers, data, deep, docs, logs, scripts, trash 등 표시 | 과제 환경 생성 확인 |
| `cd ~/l1_linux` | 실습 폴더로 이동 | 과제 시작 위치 통일 |
| `bash ~/check_l1_linux.sh` | 채점 결과 출력 | 10개 실습 문제 확인 |
| `python3 scripts/busy.py &` | busy.py를 백그라운드에서 실행 | PID 검색 및 종료 연습 |
| `ps aux \| grep busy` | busy 관련 프로세스 및 grep 자체가 표시될 수 있음 | 프로세스 검색 |
| `pgrep -f busy.py` | 명령줄에 busy.py가 포함된 PID 출력 | 실습 프로세스 찾기 |
| `pgrep -af busy` | busy 관련 PID와 명령 표시 | 종료 대상 재확인 |
| `ros2 run turtlesim turtlesim_node &` | 거북이 시뮬레이터 창을 백그라운드로 실행 | 그림 스크립트 실행 준비 |
| `mkdir -p ~/turtle_art` | 그림 실습 폴더 생성 | 스크립트 보관 공간 준비 |
| `mv ~/Downloads/turtle_art.sh ~/turtle_art/` | 다운로드한 그림 스크립트 이동 | 실습 파일 정리 |
| `cd ~/turtle_art` | 그림 실습 폴더로 이동 | 스크립트 작업 위치 설정 |
| `ls -l turtle_art.sh` | 스크립트 권한 표시 | 실행 권한 확인 |
| `chmod +x turtle_art.sh` | 스크립트에 실행 권한 부여 | 직접 실행할 수 있게 설정 |
| `./turtle_art.sh` | 실행 권한 및 거북이 노드가 있으면 집과 계단 그림 생성 | 제공된 그림 스크립트 실행 |
| `gnome-text-editor turtle_art.sh &` | 편집기를 백그라운드 실행 | 스크립트 내용 확인·수정 |
| `cp turtle_art.sh my_art.sh` | 원본을 my_art.sh로 복사 | 자신의 그림 스크립트 만들기 |
| `gnome-text-editor my_art.sh &` | my_art.sh를 편집기로 열기 | 나만의 거북이 그림 수정 |
| `./my_art.sh` | 수정한 그림 스크립트 실행 | 변경한 그림 확인 |
| `~/turtle_art/my_art.sh` | 홈 기준 경로로 그림 스크립트 직접 실행 | 다른 폴더에서도 그림 실행 |
| `chmod -x scripts/hello.sh` | hello.sh의 실행 권한 제거 | 직접 실행과 bash 실행 비교 |
| `./scripts/hello.sh` | 실행 권한이 없으면 Permission denied | 실행 권한의 필요성 확인 |
| `bash scripts/hello.sh` | 읽기 권한이 있으면 스크립트 실행 | bash가 파일을 읽어 실행하는 방식 확인 |
| `./summary.sh ../logs/robot_day1.log` | 완성된 스크립트라면 INFO/WARN/ERROR 개수 출력 | 로그 요약 자동화 (강의 심화 과제, 미완성 뼈대는 먼저 구현 필요) |

---

## DAY 04 (2026.12.03) — 원격 접속과 Git

### source 및 ROS2 환경변수 확인

출처: Day04 11~15, 28, 41~45페이지

| 코드 | 실행 했을 때 | 목적 |
| --- | --- | --- |
| `./test.sh` | 실행 권한이 있는 스크립트를 별도 실행 환경에서 실행 | 현재 셸의 변수 변경과 분리 |
| `bash test.sh` | 새 Bash 셸에서 스크립트 실행 | 스크립트 작업 수행 후 종료 |
| `source test.sh` | 현재 셸에서 명령 실행 | 변수와 현재 경로 변경을 유지 |
| `echo $MY_VAR` | 현재 셸의 MY_VAR 값 출력 | bash 실행과 source 실행 결과 비교 |
| `printenv ROS_DISTRO` | 설정되어 있으면 jazzy 출력 | ROS2 환경 확인 |
| `printenv \| grep -E "ROS\|AMENT"` | ROS 및 AMENT 관련 환경변수 출력 | ROS2 패키지 탐색 환경 확인 |
| `echo $PATH \| tr ':' '\n' \| grep ros` | PATH 중 ros가 포함된 경로를 한 줄씩 출력 | ROS2 실행 파일 탐색 경로 확인 |
| `printenv ROS_DOMAIN_ID` | 설정된 도메인 번호 출력 (미설정 시 출력 없음, 기본 0) | 현재 ROS2 통신 도메인 확인 |
| `export ROS_DOMAIN_ID=13` | 이 셸에서 이후 실행할 ROS2 프로그램의 도메인 설정 | 팀별 통신 구분 (3팀 예시) |
| `echo "export ROS_DOMAIN_ID=13" >> ~/.bashrc` | 팀 도메인 설정을 파일 끝에 추가 | 새 터미널에서 팀 번호 자동 설정 (중복 추가 주의) |
| `grep ROS_DOMAIN_ID ~/.bashrc` | 해당 설정이 들어간 줄 출력 | 중복 설정 확인 |
| `unset ROS_DOMAIN_ID` | 현재 셸에서 환경변수 제거 | 기본 도메인 설정으로 복귀 |
| `export ROS_DOMAIN_ID=99` | 현재 셸의 도메인을 99로 변경 | 다른 도메인에서 메시지가 수신되지 않는지 확인 |
| `tail -n 3 ~/.bashrc` | 설정 파일의 마지막 3줄 표시 | 설정이 끝에 한 번만 추가되었는지 확인 |

### 네트워크 및 SSH, SCP

출처: Day04 5, 17, 23~25, 39~40, 54~55, 64페이지

| 코드 | 실행 했을 때 | 목적 |
| --- | --- | --- |
| `hostname -I` | 내 컴퓨터에 할당된 IP 주소 출력 | 원격 접속에 사용할 IP 확인 |
| `hostname` | 현재 컴퓨터의 호스트 이름 출력 | 어느 컴퓨터에서 명령 중인지 확인 |
| `whoami` | 현재 로그인 사용자 이름 출력 | SSH 계정 확인 |
| `ping -c 3 192.168.0.23` | 상대 기기에 3회 응답 요청 및 왕복 시간 표시 | 네트워크 연결 확인 (IP는 예시) |
| `sudo apt install -y openssh-server` | SSH 서버 패키지 설치 | 다른 컴퓨터로부터 접속받을 준비 |
| `ss -tln \| grep ':22 '` | TCP 22번 포트의 LISTEN 행 표시 (대기 중인 경우) | SSH 서버 동작 확인 |
| `sudo systemctl start ssh` | SSH 서비스 시작 | 설치된 SSH 서버가 꺼져 있을 때 실행 |
| `ssh kim@192.168.0.23` | 인증 후 상대 컴퓨터의 셸에 연결 | 원격 컴퓨터에서 명령 실행 |
| `exit` | 현재 셸 또는 SSH 세션 종료 | 원격 접속 종료 |
| `scp note.txt kim@192.168.0.23:~/` | 내 파일을 상대 홈 폴더에 복사 | 원격 파일 전송 |
| `mkdir -p ~/from_partner && echo "hello from A" > ~/from_partner/note.txt` | 폴더 생성 성공 시 note.txt 작성 | SSH로 접속한 상대 PC에 실습 파일 생성 |
| `cat ~/from_partner/note.txt` | hello from A 출력 (실습 파일 존재 시) | 상대 PC에서 파일 생성 확인 |
| `scp <B사용자이름>@<B_IP>:~/from_partner/note.txt ~/note_from_b.txt` | 상대 파일을 내 홈 폴더에 다른 이름으로 복사 | 원격 파일 가져오기 |
| `cat ~/note_from_b.txt` | 가져온 파일 내용 출력 | 파일 전송 결과 확인 |
| `ssh-keygen -R <상대_IP>` | 지정 호스트의 기존 known_hosts 기록 제거 | 호스트 키 변경을 강사에게 확인한 뒤 이전 기록 정리 |
| `ssh-keygen -t ed25519` | Ed25519 공개키·개인키 쌍 생성 (기존 키 덮어쓰기 주의) | 키 기반 SSH 인증 준비 |
| `ssh-copy-id <B사용자이름>@<B_IP>` | 공개키를 상대 계정에 등록 | 공개키 기반 SSH 로그인 준비 |

### ROS2 원격 통신 및 그림 실습

출처: Day04 41~49, 58~63페이지

| 코드 | 실행 했을 때 | 목적 |
| --- | --- | --- |
| `export ROS_DOMAIN_ID=37` | 도메인 37 설정 | 개인 거북이 화면 구분 (출석 7번 예시) |
| `export ROS_DOMAIN_ID=42` | 도메인 42 설정 | 상대 화면의 도메인과 맞추기 (출석 12번 예시) |
| `scp ~/turtle_art/my_art.sh <짝사용자이름>@<짝_IP>:~/from_partner/` | 그림 스크립트를 상대 PC에 복사 | 상대 PC에서 그림 실행 준비 |
| `bash ~/from_partner/my_art.sh` | 상대 PC에서 그림 스크립트 실행 | SSH 방식으로 짝의 화면에 그리기 |
| `export ROS_DOMAIN_ID=50` | 공동 실습용 도메인 번호 설정 | 반 전체 공동 그림 통신 |
| `bash team_part.sh` | 같은 도메인의 거북이 화면에 팀원 그림 생성 | 팀 공동 그림 실습 |
| `ros2 service call /clear std_srvs/srv/Empty` | 거북이 화면의 그림 지우기 | 화면 담당자가 그림 초기화 |
| `ssh <화면담당사용자이름>@<화면담당_IP> "mkdir -p ~/team_art"` | 원격 세션에 머무르지 않고 상대 폴더 생성 | 팀 그림 파일 수집 공간 준비 |
| `scp team_part.sh <화면담당사용자이름>@<화면담당_IP>:~/team_art/part_<내이름>.sh` | 팀원 스크립트를 개인별 이름으로 전송 | 팀 전체 그림 스크립트 수집 |
| `bash all.sh` | 작성한 all.sh에 따라 팀 스크립트들이 실행됨 | 팀 전체 그림 다시 그리기 |

### 장치 접근 권한

출처: Day04 29, 51페이지

| 코드 | 실행 했을 때 | 목적 |
| --- | --- | --- |
| `groups` | 현재 사용자가 속한 그룹 표시 | dialout 그룹 포함 여부 확인 |
| `sudo usermod -aG dialout $USER` | 기존 그룹을 유지하며 dialout 그룹 추가 | USB 시리얼 장치 접근 권한 설정 (다시 로그인 필요) |

### Git 설치, 설정 및 GitHub 인증

출처: Day04 5, 81~83페이지

| 코드 | 실행 했을 때 | 목적 |
| --- | --- | --- |
| `sudo apt install -y git gh` | Git 및 GitHub CLI 설치 | 버전 관리 및 GitHub 작업 준비 |
| `git config --global user.name "Kim Minsu"` | 전역 Git 커밋 작성자 이름 설정 | 커밋 작성자 기록 (자신의 이름 사용) |
| `git config --global user.email "GitHub에 등록한 이메일"` | 전역 Git 커밋 작성자 이메일 설정 | 커밋 작성자 정보 기록 (실제 이메일 사용) |
| `git config --global init.defaultBranch main` | 새 저장소의 기본 브랜치 이름을 main으로 설정 | 브랜치 이름 통일 |
| `git config --global core.editor nano` | Git 기본 편집기를 nano로 설정 | 커밋 메시지 편집 환경 설정 |
| `git config --list \| grep user` | user 관련 Git 설정 표시 | 작성자 설정 확인 |
| `gh auth login` | GitHub 로그인 절차 시작 | GitHub CLI 인증 |
| `gh auth status` | 로그인된 계정과 인증 상태 표시 | GitHub 연결 확인 |
| `gh repo create l1-practice --private --clone --add-readme` | 비공개 저장소 생성 및 복제, README 생성 | 실습용 원격·로컬 저장소 준비 |
| `cd l1-practice` | 복제된 저장소 폴더로 이동 | Git 작업 시작 |
| `nano README.md` | README 편집 화면 열기 | 프로젝트 소개 작성 |

### Git 기본 작업 흐름 및 이력 관리

출처: Day04 70, 84~87, 90~94페이지

| 코드 | 실행 했을 때 | 목적 |
| --- | --- | --- |
| `git status` | 추적 상태, 수정·스테이징 여부 및 브랜치 정보 표시 | 현재 Git 작업 상태 확인 |
| `git diff` | 작업 폴더와 스테이징 사이의 변경 줄 표시 | 아직 스테이징하지 않은 수정 확인 |
| `git add README.md` | README.md 변경을 스테이징 | 이번 커밋에 포함할 파일 선택 |
| `git commit -m "README에 자기소개 추가"` | 스테이징한 변경을 로컬 커밋에 기록 | 변경 이력 저장 |
| `git log --oneline` | 커밋 ID와 메시지를 한 줄씩 출력 | 변경 이력 확인 |
| `git push` | 로컬 커밋을 연결된 원격 브랜치로 전송 | GitHub에 변경 반영 |
| `git diff --help` | diff 명령의 사용법 표시 | 비교 옵션 확인 |
| `mkdir -p week1` | 저장소 안에 week1 폴더 생성 | 1주차 실습 파일 정리 |
| `cp ~/l1_linux/answers/*.txt week1/` | 과제 답안 텍스트 파일 복사 | 학습 결과를 저장소에 보관 |
| `cp ~/turtle_art/my_art.sh week1/` | 거북이 그림 스크립트 복사 | 실습 코드 보관 |
| `printf '__pycache__/\n*.pyc\nbuild/\ninstall/\nlog/\n' > .gitignore` | 제외할 패턴을 .gitignore에 작성 (기존 내용 덮어씀) | 캐시와 ROS2 빌드 결과 추적 방지 |
| `git add week1 .gitignore` | week1 변경과 .gitignore를 스테이징 | 1주차 실습 결과 커밋 준비 |
| `git commit -m "1주차 리눅스 과제 답안, 거북이 그림, .gitignore 추가"` | 학습 결과를 로컬 커밋으로 저장 | 과제 이력 관리 |
| `gnome-text-editor week1/my_art.sh &` | 그림 파일을 편집기로 열기 | 그림 수정 후 변경 이력 비교 |
| `bash week1/my_art.sh` | 그림 스크립트 실행 | 수정한 그림 검증 |
| `git add week1/my_art.sh` | 그림 스크립트 변경을 스테이징 | 해당 변경만 커밋 준비 |
| `git commit -m "지붕 색을 노랑에서 초록으로 변경"` | 그림의 변경 내용을 커밋 | 구체적인 변경 이유 기록 |
| `git restore week1/my_art.sh` | 스테이징되지 않은 수정을 되돌림 | 실습 중 잘못 수정한 그림 파일 복구 (미저장 변경 손실 주의) |
| `git restore README.md` | 스테이징되지 않은 README 수정 취소 | 커밋 전 변경 되돌리기 연습 |
| `git log --oneline --graph --all` | 모든 참조의 커밋 관계를 그래프로 표시 | 브랜치별 이력 확인 |
| `git show <커밋_ID>` | 지정한 커밋의 정보와 변경 내용 표시 | 특정 커밋 자세히 확인 |
| `bash make_git_sim.sh` | 로컬 Git 협업 연습장 생성 | 협업 시나리오 준비 (강의 제공 파일 필요) |
| `cd ~/git_sim/a` | A의 연습 저장소로 이동 | 협업 시나리오 A 역할 실습 |
| `cd ~/git_sim/b` | B의 연습 저장소로 이동 | 협업 시나리오 B 역할 실습 |
| `bash make_git_sim.sh --reset` | 연습장을 처음 상태로 되돌림 | 협업 연습 초기화 (실습 변경 손실 주의) |

---

## 참고

동일한 명령은 대표 예시를 중심으로 정리했다. Day03의 과제 문제에서 명령 이름만 제시된 경우에는 강의에 있는 실행 예시를 중심으로 수록했다. head/tail, cp -r, pub의 0.5Hz 변형 등은 강의 설명에 맞게 실행 가능한 형태로 구체화했다. Python 소스 전체, 스크립트 내부의 사용자 정의 그림 함수, 단축키, 퀴즈, 미제공 협업 시나리오의 명령은 제외했다. 실제 Ubuntu 환경에서 실행 테스트하지 않았다.

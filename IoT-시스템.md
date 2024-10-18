### 1. 라즈베리파이 OS 설치
- 라즈베리파이 OS를 설치하기 위한 [Imager를 다운](https://www.raspberrypi.com/software/)
- Imager를 열어서 라즈베리파이 종류, 운영체제, SD카드를 선택
- 기본 설정을 간소화하기 위해 OS 커스터마이징 진행
- hostname 입력, 사용자 이름 및 비밀번호 입력, 유선으로 연결하지 않는다면 WiFI SSID와 비밀번호 입력, 시간대 및 키보드 레이아웃을 설정, SSH 사용을 클릭
- OS 설치 진행 후 설치가 완료되면 SD카드를 라즈베리파이에 삽입

### 2. 기본 설정 및 OS 업데이트 진행
- 라즈베리파이가 정상적으로 부팅되면 모니터 연결, SSH, VNC (별도 설정 필요) 중 선호하는 방법으로 터미널에 접속

```bash
# Set up the time zone to "Seoul"
sudo dpkg-reconfigure tzdata

# Keep your RPi up to date (all three commands should run)
sudo apt-get update
sudo apt-get upgrade
sudo apt-get dist-upgrade
```

### 3. 한글 패치 및 vim 설치

```bash
sudo apt install fonts-unfonts-core
sudo apt install vim

# 설치가 완료되면 재부팅 진행
sudo reboot now
```

### 4. 패키지 설치

4-1. `GStreamer` 관련 라이브러리 설치

```bash
sudo apt-get update

sudo apt-get install libgstreamer1.0-dev gstreamer1.0-tools gstreamer1.0-plugins-base gstreamer1.0-plugins-good gstreamer1.0-plugins-bad gstreamer1.0-plugins-ugly gstreamer1.0-libav gstreamer1.0-rtsp libgstrtspserver-1.0-dev gstreamer1.0-libcamera
```

```bash
# GStreamer 패키지 설치 확인
dpkg -l | grep gstreamer

# gstreamer-rtsp-server 설치 확인 (버전 출력되면 정상)
pkg-config --modversion gstreamer-rtsp-server-1.0
```

- **libgstreamer1.0-dev**: GStreamer 개발용 헤더 파일과 라이브러리
- **gstreamer1.0-tools**: GStreamer 관련 도구 (gst-launch 등)
- **gstreamer1.0-plugins-base**: 기본 GStreamer 플러그인
- **gstreamer1.0-plugins-good**: 주로 품질이 좋고 안정적인 GStreamer 플러그인
- **gstreamer1.0-plugins-bad**: 실험적이지만 유용한 GStreamer 플러그인
- **gstreamer1.0-plugins-ugly**: 라이센스 문제로 인해 제한된 플러그인
- **gstreamer1.0-libav**: FFmpeg 관련 플러그인 (코덱 처리)
- **gstreamer1.0-rtsp**: RTSP 클라이언트/서버 기능을 위한 플러그인
- **libgstrtspserver-1.0-dev**: GStreamer RTSP 서버 개발용 라이브러리
- **gstreamer1.0-libcamera**:

4-2. C++ 코드에서 중앙 서버 데이터베이스에 접근하기 위해 `Libpq` 설치

```bash
sudo apt-get install libpq-dev
```

4-3. 온습도 센서 제어를 위한 `WringPi` 라이브러리 설치

```bash
# WringPi 라이브러리 클론
git clone https://github.com/WiringPi/WiringPi.git
# WringPi 빌드 및 설치
cd WiringPi
./build
# 설치 확인 (버전 출력되면 정상)
gpio -v
```

### 5. 프로젝트 세팅

```bash
cd ~/
git clone https://github.com/PhoBawBaw/Baby-Crying-Monitoring.git
cd Baby-Crying-Monitoring/scripts
g++ -o client client.cc -pthread
```

- Client 실행 전 RTSP 서버가 올바르게 동작하는지 확인하기 위해 VLC를 통해 테스트

```bash
cd ~/Baby-Crying-Monitoring/bin
./rtsp

# SSH 환경 (GUI 없음)
cvlc rtsp://0.0.0.0:8554/test

# Local, VLC 환경
vlc rtsp://0.0.0.0:8554/test
```

### 6. 프로젝트 실행

```bash
cd ~/Baby-Crying-Monitoring/scripts
./client
```
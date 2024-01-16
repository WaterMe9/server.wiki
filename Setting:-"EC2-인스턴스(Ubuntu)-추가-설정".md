## 1. EC2 계정 설정

### 도입 배경
EC2 인스턴스(Free Tier)를 생성한 후에는 pem key를 사용해 안전한 접속을 할 수 있습니다. <br>
하지만, 개발을 연습하는 간단한 프로젝트인만큼 간편하게 EC2를 사용하기 위해 계정을 만들어 편리하게 접속하는 방법을 도입했습니다.

### 적용 방법
`sudo vi /etc/ssh/sshd_config` <br>
`PasswordAuthentication yes` > password 기반의 로그인 방식을 활성화 <br>

`adduser market` > 새로운 사용자 계정을 추가 <br>

`sudo passwd market` > 계정의 비밀번호를 설정 <br>

`sudo visudo` <br>
`market ALL=(ALL) ALL ` > root 권한을 사용할 수 있도록 설정 <br>

`sudo service ssh restart` > 서비스 재시작

### 결과
`ssh market@{ip_address}` > 비밀번호 입력 후 EC2 접속 가능

## 2. Swap 메모리 설정

### 도입 배경
EC2 인스턴스에 Spring 프로젝트를 배포한 후, 하루가 지나 서버가 다운되는 현상이 발생되었습니다. <br>
Free Tier의 EC2 인스턴스의 메모리 부족현상이 의심 되어, 이를 해결하기 위해 Swap 파일을 생성해 메모리 할당을 해주었습니다.

### 적용 방법
`sudo dd if=/dev/zero of=/swapfile bs=128M count=16 ` > 총 2GB 크기의 스왑 파일 생성

`sudo chmod 600 /swapfile` > 파일의 읽기 및 쓰기 권한 업데이트

`sudo mkswap /swapfile` > Linux 스왑 영역 설정

`sudo swapon /swapfile` > 스왑 영역에 스왑 파일을 추가

`sudo vim /etc/fstab` <br>
`/swapfile swap swap defaults 0 0` > 부팅 시 스왑 파일을 시작하는 설정
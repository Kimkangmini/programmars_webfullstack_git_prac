# 8월 29일 수업 내용

# Git이란?

- 일종의 프로그램.
- local system → 내 PC에 설치되는 시스템
- 내 컴퓨터 내의 버전 관리 시스템이자, GitHub와 소통하는 시스템

# GitHub란?

- 원격으로 중앙에서 프로젝트 백업, 버전 관리, 협업 가능.
- 내 PC에서 버전 관리를 하지 않아도 되도록 도움.(프로젝트 history를 GitHub에서 관리)
- 최신 버전이 아닌 이전의 버전 복제, 백업 가능.
- 타 컴퓨터에서도 원격 PC로부터 프로젝트 불러오기 가능.
- history도 백업 가능(모든 버전 백업 가능)
- 내 PC에 Git이 깔려 있다면, 버전 관리를 로컬로 할 수 있을 뿐만 아니라 GitHub와 소통할 수 있다.
- 따라서, 다른 컴퓨터에 Git이 있다면 GitHub를 통해 소통(복제, 백업 등)을 할 수 있다 ⇒ **협업 가능!**

# CLI와 GUI

- **CLI(Command Line Interface)**
    - text를 입력하여 명령
- **GUI(Graphic User Interface)**
    - 그래픽(화면)을 통해 명령

# Git 명령어(CLI)

- **ls**
    - 폴더 내 다른 파일이 존재하는지 조회
- **mkdir**
    - 폴더를 생성
- **cd**
    - 해당 폴더로 이동
- **git status**
    - git 상태 확인
- **git init**
    - git이 관리하도록 초기화(버전 관리 시작, .git 파일 생성)
- **git add [파일명]**
    - 해당 파일을 트래킹 시작.(저장하기 전 모으는 기능)
- **git commit**
    - add로 저장된 파일들을 저장 → 저장된 파일들은 버전으로 생성
- **git log**
    - 저장된 버전들 조회
- **git remote -v**
    - 원격 저장소 연결
    

# Git 실습

![image.png](image.png)

![image.png](image%201.png)
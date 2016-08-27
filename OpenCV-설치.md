# OpenCV 설치

## 필수 기본 도구 다운로드 및 설치

1. [CMake 다운로드 및 설치](https://cmake.org/download/)
1. [git](https://git-for-windows.github.io) 설치
1. [TortoiseGit 사이트](https://tortoisegit.org/)에서 32/64 버전 중 택일 설치
1. [Python](http://www.python.org/downloads/) 2.7버전 설치
   -PATH 환경 변수에 C:\Python27;C:\Python27\Scripts 경로 추가
   -[Path Editor 유틸리티](https://patheditor2.codeplex.com/)를 이용하거나 내컴퓨터에서 직접 환경 변수 수정

## 라이브러리 빌드
1. CMake 실행
1. 소스 및 빌드 경로 설정
    
    ![](http://docs.opencv.org/2.4/_images/CMakeSelectBin.jpg)

1. [Configure] 버튼 클릭 후 컴파일러 지정

    ![](http://docs.opencv.org/2.4/_images/CMake_Configure_Windows.jpg)

## 확장 도구 다운로드 및 설치   


1. Python-SetupTools 설치
    - [ez_setup.py](https://bootstrap.pypa.io/ez_setup.py) 다운로드
    - 명령창에서 ez_setup.py 실행 
    ```
    c:\downloads>ez_setup.py
    ```
1. Git Clone : https://github.com/opencv/opencv.git



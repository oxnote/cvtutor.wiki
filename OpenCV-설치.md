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
    - 소스 : git 다운로드 폴더 (예: d:\opencv\opencv)
    - 빌드 : git 이외의 폴더   (예: d:\opencv\builds)
    
    ![](http://docs.opencv.org/2.4/_images/CMakeSelectBin.jpg)

1. [Configure] 버튼 클릭 후 컴파일러 지정

    ![](http://docs.opencv.org/2.4/_images/CMake_Configure_Windows.jpg)

1. OpenCV는 매우 많은 제3자 라이브러리를 지원하기 때문에 *WITH* 옵션이 많음. 아래와 같이 빨간색이 많이 보이지만
겁내지 말고 용감하게 [Generate] 클릭.
    
    ![](http://docs.opencv.org/2.4/_images/CMakeBuildWithWindowsGUI.jpg)

1. CMake는 다운로드 가능한 것은 다운로드 하면서 solution 파일을 생성
1. 다시 [Generate] 클릭하면 대부분의 빨간색이 사라짐. 만일 아직도 빨간색이 보이면 *WITH*옵션을 on/off 하면서 재생성.
1. 빌드 디렉토리에서 .sln 파일 오픈.
1. [ALL_BUILD] 프로젝트를 Debug 모드와 Release 모드에 대해 모두 빌드
1. 빌드 디렉토리의 bin 및 install 폴더에 선택한 컴파일러에 따라 빌드 결과가 생성됨. 이게 좀 일관성 없게 생성되므로 잘 살펴서...
    - Visual Studio 2015인 경우

        헤더 : install/include
      
        lib : lib/$(Configuration)

        DLL : bin/$(Configuration)

1. 위 3 폴더를 원하는 위치로 복사하고 사용함.


## 확장 도구 다운로드 및 설치   


1. Python-SetupTools 설치
    - [ez_setup.py](https://bootstrap.pypa.io/ez_setup.py) 다운로드
    - 명령창에서 ez_setup.py 실행 
    ```
    c:\downloads>ez_setup.py
    ```
1. Git Clone : https://github.com/opencv/opencv.git



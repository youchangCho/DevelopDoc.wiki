# Unreal4 프로젝트 관리(svn, git) 방법

## ignore 파일들 
기본적으로 Unreal 공식 홈페이지에 나와 있는 필수 파일 [(Unreal4 공식)](https://docs.unrealengine.com/latest/KOR/Engine/Basics/SourceControl/SVN/index.html "SVN 소스 컨트롤")은 다음과 같습니다.

### 폴더
- Config
 - 프로젝트 설정에 관한 파일들입니다.
- Content
 - 말 그대로 3D 및 2D 컨텐츠 들이 모여 있습니다.
- Source
 - C++ 및 UI 에 필요한 cs 파일 등 프로그래머 개발 소스 입니다. 

### 파일 
- projectname.uproject
- Preview.png

위 폴더와 파일은 반드시 필요하며 Binaries 폴더 는 옵션 이라고 나옵니다.

### 옵션 폴더
- Binaries 

## Binareis 폴더 

Binareise 폴더에 가면 .pdb, .exe, .dll, .exp 파일이 위치해 있습니다. 
여기서 필요한 부분은 .dll 파일 입니다. 

Unreal4 Edit를 이용하여 블루프린터 또는 컨텐츠 작업을 할 경우 기존에 누군가 C++ 코드를 이용하여 개발한 기능을 사용하기 위해서 필요한 파일은 dll 파일 입니다.

C++ 코드를 디버그 할 경우는 반드시 Visual studio 를 열어서 빌드를 해야 합니다.

### Binareis 폴더 내부 .dll 파일 

# GITHUB 
git 을 사용할 경우 프로젝트 루트에 아래 파일을 첨부 
[git 용 Unreal4 프로젝트 ignore 파일](https://www.dropbox.com/s/wh231o6g3zktt8f/.gitignore?dl=0 "git 용 Unreal4 프로젝트 ignore 파일") 

#SVN
svn 은 git과 같은 설정 파일이 존재 하지 않기 때문에 직접 하나 하나 해줘야 하는 번거로움이 있습니다. 

위 폴더와 파일을 제외한 폴더와 파일을 각각 선택하여(파일은 같은 확장자 한번만) ignore 리스트에 추가 하여야 합니다.
[TortoiseSVN ignore 리스트 설정](https://www.dropbox.com/s/taixjvm34dac3qu/%ED%8F%B4%EB%8D%94%20ignore%20%EC%84%A4%EC%A0%95.png?dl=0 "TortoiseSVN ignore 리스트 설정")

설정을 추가 후 ignore 리스트를 보면 설정이 되어 있는 것을 확인 할 수 있습니다. 
[Binaries 폴더 ignore 속성](https://www.dropbox.com/s/5i8u8fiwdvaa2sx/Binaries%20%ED%8F%B4%EB%8D%94%20ignore%20%EC%86%8D%EC%84%B1.png?dl=0 "Binaries 폴더 ignore 속성")

## 결론
Unity3D 나 Unreal 같은 3D Engine 은 프로젝트 자체가 엄청난 무개를 자랑합니다.
특히 Unreal4 는 더 심합니다.

또한 커뮤니티에서 Unreal4는 디버그 설정이 기존 설정을 물고 있을 경우가 있기 때문에 프로젝트 정리를 반드시 한 뒤 공유하는 것을 권유 합니다.

제대로된 정리로 프로젝트 설정과 서버의 무개를 줄이며 프로젝트를 진행하도록 하시길 바랍니다. 
# L20261001

Third Person 템플릿에서 Unreal C++ 프로젝트와 기본 GameMode 구조를 다루는 수업 실습입니다.

## 처음 실행하기

1. Unreal Engine **5.8**과 Git LFS를 설치합니다. C++ 모듈을 빌드하려면 Visual Studio와 **C++를 사용한 게임 개발** 워크로드, Windows SDK도 설치합니다.
2. PowerShell에서 저장소를 받아 에셋까지 내려받습니다.

~~~powershell
git lfs install
git clone https://github.com/baekjunha/L20261001.git
cd L20261001
git lfs pull
~~~

3. [`L20261001.uproject`](./L20261001.uproject)를 엽니다. 편집기와 게임의 기본 맵은 `/Game/ThirdPerson/Lvl_ThirdPerson`입니다.

이 실습에서 확인할 플러그인은 `Gameplay StateTree`와 `Modeling Tools Editor Mode`입니다.

## 어디부터 보면 되나요?

| 파일 | 역할 |
| --- | --- |
| [`Content/ThirdPerson/Lvl_ThirdPerson.umap`](./Content/ThirdPerson/Lvl_ThirdPerson.umap) | Third Person 시작 레벨 |
| [`Source/L20261001/Base/BaseGM.cpp`](./Source/L20261001/Base/BaseGM.cpp) | 기본 GameMode 코드 |
| [`L20261001.slnx`](./L20261001.slnx) | Visual Studio 솔루션 |

## 확인 순서

Third Person 레벨에서 Play를 눌러 시점과 이동을 확인하고, World Settings와 BaseGM 클래스에서 어떤 게임 모드가 적용되는지 비교하세요.

콘텐츠 브라우저에서 `/Game`은 저장소의 `Content` 폴더입니다. 맵을 열었는데 에셋이 비어 보이면 먼저 프로젝트 폴더에서 `git lfs pull`을 실행했는지 확인하세요.

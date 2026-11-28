# 언리얼 엔진 5 마스터 클래스 — 샘플 프로젝트

책 《언리얼 엔진 5 마스터 클래스》(Unreal Engine 5.8)의 파트별 샘플 프로젝트입니다.

## 받는 방법

1. [7-Zip](https://www.7-zip.org/)을 설치합니다.
2. 이 저장소의 **Releases** 페이지에서 필요한 파트의 `UE5MasterClass_Part<N>_<버전>.7z`와 `unlock.bat`, `unlock.ps1`, `unlock_data.json`을 한 폴더에 내려받습니다. macOS/Linux는 `unlock.py`도 함께 받습니다.
3. `unlock.bat`를 실행하고 "책 N쪽의 M번째 단어" 질문에 책을 보고 답하면 자동으로 압축이 풀립니다.

정답이면 같은 폴더에 `Chapter01`~`Chapter03` 프로젝트 폴더가 생기고, 각 폴더 안에 `bookwork_60_01.uproject`가 있습니다.

## 여는 방법과 파트별 안내

**README.html**을 내려받아 브라우저로 열어 보세요. 프로젝트 여는 방법, Epic Games Launcher에서 인식시키는 방법, 파트별 폴더 구성, 외부 에셋(Fab) 준비 절차가 정리되어 있습니다.

| 파트 | 내용 |
|---|---|
| Part 1 | 블루프린트와 C++ 게임 프로그래밍 |
| Part 2 | 애니메이션과 AI |
| Part 3 | 환경연출과 에디터 확장 |
| Part 3 Old | Part 3의 에디터 모드 플러그인을 Runtime/Editor 모듈로 나누기 **전** 버전 (비교용) |

## 저장소 구성

- `README.html`, `images/` — 독자 안내 페이지
- `LICENSE.md` — 라이선스

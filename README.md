# 이스 I·II 한글패치

Steam **Ys I & II Chronicles+** 영문판 비공식 한글패치입니다. 게임 파일은 포함하지 않으며, 설치할 때 내 PC의 게임 파일에 번역과 한글 글꼴을 덧입힙니다.

**[한글패치 ZIP 다운로드](https://github.com/m4k2g1p9-coder/ys-1-2-korean-patch/releases/download/v1.40/Ys-I-II-Korean-Patch-v1.40.zip)** · [릴리스 및 변경 내역](https://github.com/m4k2g1p9-coder/ys-1-2-korean-patch/releases/tag/v1.40)

새 판(v1.40)은 게임 폴더를 확인하고 고를 수 있는 설치 창이 추가되었습니다. 번역과 패치 데이터는 v1.3과 같으며, 버전 표기를 v0.00 형식으로 바꿨습니다. v1.3을 이미 설치했다면 다시 설치하지 않아도 됩니다.

![Ys I 타이틀 화면(메뉴 그림은 원문 영어)](images/ys1_title.jpg)
![Ys I 대사 화면](images/ys1_dialog1.jpg)
![Ys I 대사 화면](images/ys1_dialog2.jpg)
![Ys II 게임 모드 선택](images/ys2_mode.jpg)
![Ys II 대사 화면](images/ys2_dialog.jpg)

## 설치와 제거

1. 게임과 런처를 종료하고 ZIP을 새 폴더에 모두 풉니다.
2. 설치 .bat 파일을 실행하면 「한글패치 설치」 창이 열리고, Steam 라이브러리에서 게임 폴더를 자동으로 찾아 「게임 설치 폴더」 칸에 채웁니다. 찾지 못했거나 다른 곳에 설치했다면 [찾아보기...]로 폴더를 고르거나, 경로를 칸에 붙여 넣거나, 게임 폴더를 창 또는 설치 .bat 위에 끌어다 놓으세요. 폴더를 확인하고 [설치]를 누르면 설치되며, 진행 기록과 결과가 같은 창에 나옵니다. 설치 창은 레지스트리를 읽거나 쓰지 않습니다.
3. 원본 파일은 게임 폴더의 `KoreanPatch_Backup`에 백업됩니다. 제거는 제거 .bat을 실행해도 같은 창이 열리니 [제거] 버튼을 누르거나, Steam의 「게임 파일 무결성 확인」을 사용하세요.

## 참고

Ys I과 Ys II는 따로 설치·제거합니다(Ys I 한글패치 설치.bat / Ys II 한글패치 설치.bat). 창 위쪽 「게임」 목록에서 Ys I / Ys II를 고르며, `Ys I 한글패치 설치.bat`은 Ys I이, `Ys II 한글패치 설치.bat`은 Ys II가 골라진 채로 열립니다.

### 동영상 한글 자막 (v1.3)

Ys I 오프닝·로다 나무, Ys II 오프닝·릴리아 장면의 영문 자막을 한글로 바꿉니다. 배포 파일에는 동영상이 들어 있지 않고, 설치할 때 내 PC의 원본 동영상에 한글 자막 데이터를 적용해 새로 만듭니다.

- 무료 프로그램 **ffmpeg**가 필요합니다. PATH에 있으면 자동으로 찾고, 없으면 `ffmpeg.exe`를 패치의 `tools` 폴더에 넣거나 `winget install Gyan.FFmpeg`로 설치한 뒤 설치 .bat을 다시 실행하세요.
- ffmpeg가 없어도 게임 텍스트 한글패치는 설치되고, 동영상만 영문 그대로 남습니다.
- 릴리아 장면은 배경이 계속 움직여 영문 자리를 깨끗이 지울 수 없어서 한글 자막 뒤에 반투명 띠를 깔았습니다.

## 알림

- 비공식 팬 번역이며 게임 제작사와 무관합니다. 게임은 별도로 구입해야 합니다.
- 번역 오류와 화면 깨짐은 [Issues](https://github.com/m4k2g1p9-coder/ys-1-2-korean-patch/issues)로 알려 주세요.
- 글꼴은 SIL Open Font License 1.1 글꼴(나눔고딕, Noto Sans/Serif KR)을 사용하며, 라이선스 문서는 ZIP의 `licenses` 폴더에 있습니다.

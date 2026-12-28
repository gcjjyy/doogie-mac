# 맥용 두기런처 (doogie-mac) · macOS·Linux 비공식 고전게임 런처

> [!IMPORTANT]
> **개인적 사용을 위해 만든 비공식 빌드입니다. 오리지널 두기런처 및 원작자와는 아무런 관계가 없습니다.**
> Windows용 원본은 [두기런처 공식 배포 글](https://nemo838.tistory.com/6567)에서 확인하세요.

맥(Mac)과 Linux에서 두기의 고전게임을 실행하는 데스크톱 앱입니다. DOS와 Windows 3.1·95·98 게임은 DOSBox-X와 86Box로, 콘솔과 PC-98 게임은 RetroArch로 실행합니다. 기존 게임 목록과 설정은 그대로 사용할 수 있습니다.

**[v1.8.5 다운로드](https://github.com/gcjjyy/doogie-mac/releases/tag/v1.8.5)** · [데스크톱 앱 설치](#desktop) · [Modern 화면](#modern)

[![macOS용 v1.6.0 첫 화면에서 게임 23개를 16×16 아이콘으로 보여 주는 기본 목록](docs/screenshots/library-default.png)](docs/screenshots/library-default.png)

<a id="desktop"></a>
## 데스크톱 앱 설치

| 운영체제 | 프로세서 | v1.8.5 다운로드 |
|---|---|---|
| macOS | Apple Silicon (M 시리즈) | [ZIP](https://github.com/gcjjyy/doogie-mac/releases/download/v1.8.5/doogie-desktop-macos-arm64.zip) |
| macOS | Intel | [ZIP](https://github.com/gcjjyy/doogie-mac/releases/download/v1.8.5/doogie-desktop-macos-x64.zip) |
| Linux | x64 (amd64) | [DEB](https://github.com/gcjjyy/doogie-mac/releases/download/v1.8.5/doogie-desktop-linux-x64.deb) · [tar.gz](https://github.com/gcjjyy/doogie-mac/releases/download/v1.8.5/doogie-desktop-linux-x64.tar.gz) |
| Linux | ARM64 (aarch64) | [DEB](https://github.com/gcjjyy/doogie-mac/releases/download/v1.8.5/doogie-desktop-linux-arm64.deb) · [tar.gz](https://github.com/gcjjyy/doogie-mac/releases/download/v1.8.5/doogie-desktop-linux-arm64.tar.gz) |

[SHA256SUMS](https://github.com/gcjjyy/doogie-mac/releases/download/v1.8.5/SHA256SUMS)로 다운로드한 파일을 확인할 수 있습니다.

### macOS

Homebrew로 설치하면 Mac의 프로세서에 맞는 앱을 받습니다.

```sh
brew install --cask gcjjyy/tap/doogie-mac
```

Homebrew가 신뢰 확인을 요청하면 `brew trust --cask gcjjyy/tap/doogie-mac`을 실행한 뒤 설치 명령을 다시 실행하세요.

기존 개별 탭에서 설치했다면 앱을 종료하고 아래 명령을 한 번 실행해 [통합 탭](https://github.com/gcjjyy/homebrew-tap)으로 옮기세요.

```sh
brew update
brew tap gcjjyy/tap
brew reinstall --cask gcjjyy/tap/doogie-mac
```

직접 설치하려면 ZIP을 풀고 `Doogie Launcher.app`을 응용 프로그램 폴더로 옮깁니다.

이 빌드는 Apple Developer ID 서명과 공증을 받지 않아 macOS에서 실행이 차단될 수 있습니다.

### Linux

Linux에서는 DEB를 apt로 설치하면 시스템 의존성도 함께 설치됩니다. x64용은 Nehalem·Sandy Bridge 세대처럼 AVX2가 없는 CPU를 위해 SSE4.2 기준으로 빌드합니다. Debian 12 기반 환경에서 빌드했습니다. 한글이 표시되지 않으면 한글 글꼴을 설치하세요.

DEB 파일을 내려받은 폴더에서 다음 명령을 실행합니다. 설치 후 앱 메뉴에서 두기의 고전게임 런처를 열 수 있습니다.

```sh
# x64
sudo apt install ./doogie-desktop-linux-x64.deb

# ARM64
sudo apt install ./doogie-desktop-linux-arm64.deb
```

tar.gz를 사용하려면 GTK 3, WebKitGTK 4.1, glibc 2.36 이상, xdg-utils, procps(`ps`), tar, xz, CA 인증서를 준비하세요. 압축을 푼 폴더에서 `./doogie-launcher`를 실행하고 `doogie-engine`을 같은 폴더에 두세요.

### 처음 실행할 때

Classic과 Modern 모두 도구 모음의 **언어 전환** 버튼으로 한국어와 영어를 바꿀 수 있습니다. 영어로 바꾸면 영문 제목이 있는 게임은 그 제목으로 표시됩니다. **F1** 또는 **도움말**을 누르면 사용 팁을 넘겨 보거나 시스템 정보를 복사할 수 있습니다.

**실행 환경 설치** 창에서 **설치**를 누르면 7-Zip, DOSBox-X, 86Box 중 없는 도구만 온라인으로 받습니다. **나중에**를 선택했다면 **옵션**에서 설치할 수 있습니다. 옵션에서는 Windows 실행 환경까지 구성요소를 골라 미리 받거나 새 버전으로 바꿀 수도 있습니다.

기존 p7zip도 인식합니다. 없으면 [7-Zip](https://github.com/ip7z/7zip/releases/tag/26.06)의 `7zz`를 설치합니다. DOSBox-X는 [macOS 공식 빌드](https://github.com/joncampbell123/dosbox-x/releases/tag/dosbox-x-v2026.12.01) 또는 [Linux용 pkgforge-dev AppImage](https://github.com/pkgforge-dev/DOSBox-X-AppImage/releases)를 사용합니다. 설치 파일의 SHA-256을 확인한 뒤 `~/.doogie-cli/executers/`에 저장합니다. 컴퓨터에 따로 설치한 DOSBox-X나 86Box가 이보다 오래됐으면 게임을 실행할 때 새 버전을 받을지 묻습니다.

<a id="modern"></a>
## Modern 화면

macOS에서는 **Doogie Launcher → Settings…**(`⌘,`), Linux에서는 **Doogie Launcher → Preferences…**(`Ctrl+,`)를 열고 **Look & Feel → Modern**을 선택하세요. **System**은 운영체제의 밝은 모드와 어두운 모드를 따릅니다.

### Light

[![Modern Light에서 본 16×16 게임 목록과 상세 패널](docs/screenshots/modern-light.png)](docs/screenshots/modern-light.png)

### Dark

[![Modern Dark에서 본 같은 게임 목록과 상세 패널](docs/screenshots/modern-dark.png)](docs/screenshots/modern-dark.png)

Classic과 Modern 모두 16×16 목록으로 시작하며 마지막 보기를 공유합니다. Modern에서는 목록 오른쪽 위의 버튼으로 목록, 아이콘, 선반, 스냅샷 보기를 바꿉니다. 그 옆의 화살표를 누르면 아이콘 크기와 목록에 표시할 열을 고를 수 있습니다.

왼쪽 분류 패널과 오른쪽 상세 패널의 경계선을 드래그해 너비를 조절하세요. 경계선을 더블클릭하면 기본 너비로 돌아갑니다.

| 선반 보기 | 실행 파일 선택 |
|---|---|
| [![Modern 선반에서 선택한 템페스트](docs/screenshots/modern-shelf.png)](docs/screenshots/modern-shelf.png) | [![Modern에서 템페스트 실행 방식 선택](docs/screenshots/modern-launch.png)](docs/screenshots/modern-launch.png) |

## 게임을 찾아 실행하기

1. **게임 추가**에서 두기의 고전게임 게시물 주소를 입력하거나 로컬 게임 폴더와 압축 파일을 선택합니다. 여러 게시물에 나뉜 게임은 주소를 `;`로 이어 적습니다. 게임 폴더 또는 `.7z`, `.7z.001`, `.7z.0001` 파일을 창에 끌어놓아도 됩니다. 로컬 게임은 라이브러리에 복사합니다.
2. **F3**으로 제목이나 한글 초성을 검색합니다. 왼쪽에서 장르, 실행기, 개발사 등으로 범위를 좁히고 보기 버튼으로 목록과 썸네일을 전환할 수 있습니다.
3. **더블클릭 또는 Enter**로 실행합니다. 게임에 여러 실행 방법이 있으면 실행할 항목을 선택합니다. 도스 게임이 끝나면 도스 화면이 남습니다. **Ctrl+F9**로 창을 닫으세요.

| 썸네일에서 게임 선택 | 게임별 실행 메뉴 |
|---|---|
| [![템페스트가 선택된 썸네일 보기](docs/screenshots/thumbs.png)](docs/screenshots/thumbs.png) | [![템페스트의 PCem, 도스박스, 에디터 실행 메뉴](docs/screenshots/launch.png)](docs/screenshots/launch.png) |

위 화면은 macOS용 v1.6.0 앱에서 촬영했습니다. 게임은 별도로 추가합니다. Windows 3.1·95·98 실행 환경은 게임을 실행할 때 **설치하고 실행**을 누르면 내려받습니다.

게임 실행 시 DOS 유틸리티와 Windows 환경, 86Box 기기 설정의 버전을 확인합니다. 새 버전이 있으면 받을지 묻고, 받지 않고 그대로 실행할 수도 있습니다. 확인할 대상과 묻지 않고 받을지는 환경설정에서 정합니다. 이전 파일은 `~/.doogie-cli/executers/.backups/` 또는 `~/.doogie-cli/util/.backups/`에 보관합니다. 오프라인에서는 설치된 파일을 사용합니다. `DOOGIE_NO_UPDATE=1`로 실행하면 버전 확인을 건너뜁니다.

### 게임 업데이트와 복구

- **옵션**에서 **업데이트된 게임 검색**을 누르세요. Classic에서는 **옵션 → 설정**에 있습니다. 게시물 주소가 남아 있는 게임의 현재 버전과 새 버전을 비교한 뒤 원하는 게임을 골라 **선택 설치**를 누릅니다. 같은 게시물에 여러 언어판이 있으면 설치한 게임과 배포명이 같고 날짜가 더 최근인 버전을 찾습니다. 새 버전은 별도 폴더에 설치하고 이전 게임과 세이브는 그대로 둡니다.
- 설정만 바꾸려면 게임을 우클릭하고 **설정 다운받기**를 선택하세요. 게시물 주소를 입력하고 **설정 확인**을 누르면 바꿀 설정 파일을 고를 수 있습니다. **설정 교체**를 누르면 기존 설정과 실행 명령을 백업하고 세이브, 즐겨찾기, CD 이미지와 매뉴얼은 유지합니다. 본편과 설정이 다른 게시물에 있는데 이전 버전에서 주소가 하나만 남았다면, 두 주소를 `;`로 이어서 입력하세요. 다음 업데이트부터 두 게시물을 함께 확인합니다.
- 설정 압축 파일을 게임 위에 끌어놓아도 세이브와 즐겨찾기, 본편 출처를 유지합니다. 새 설정에 실행 명령이 없으면 기존 명령을 사용합니다.
- 첫 실행이나 **압축 해제 [실행용]** 중에 다운로드한 압축 파일이 손상된 것으로 확인되면 원본과 대조해 손상된 구간의 분할 파일만 다시 받습니다. 복구한 뒤에도 손상된 압축 원본은 `~/.doogie-cli/backups/`에 남깁니다. 내려받은 원본과 관련이 없는 보관 파일이나 앱에서 다시 압축한 게임은 자동 복구하지 않습니다.

### 기존 게임 찾기와 관리

- **F7**의 **경로 설정**에서 게임 폴더들이 들어 있는 상위 경로를 추가하고 **확인**을 누르세요. 예를 들어 `/Volumes/Games/Demo/Game`에 게임이 있다면 `/Volumes/Games`를 선택합니다. 경로를 여러 개 등록하면 게임 추가 창에서 저장 위치를 고를 수 있습니다. 기본 게임 경로도 다른 폴더로 바꾸거나 목록에서 뺄 수 있습니다.
- **Ctrl+F5**로 폴더와 목록을 대조합니다. 서로 겹치지 않는 경로에 있는 동명 게임은 따로 등록합니다. 제목이 같은 게임을 내보낼 때는 압축 파일이나 스크린샷이 섞이지 않도록 저장 폴더에 번호를 붙여 구분합니다. `/Run:폴더명`으로 실행할 때 이름이 겹치면 경로를 고를 수 있습니다. **F9**는 선택한 게임만 갱신합니다.
- 바로 실행할 때 `/Run:폴더명 /Select:2.1`을 지정하면 두 번째 메뉴의 첫 항목을 실행합니다. `/Runrandom /Select:2.1`은 무작위로 고른 게임을 확인하면 같은 순서로 실행합니다. 폴더명 대신 등록한 게임의 전체 경로를 쓸 수 있습니다.
- 추가한 경로에 윈도우 두기런처의 게임 폴더가 있으면 **옮기고 등록**으로 이 앱의 배치로 바꿀 수 있습니다. 바꾼 게임은 윈도우 두기런처에서 열리지 않습니다.
- **Shift**로 범위를, **⌘ 또는 Ctrl**로 여러 게임을 선택하세요. 우클릭하면 즐겨찾기 분류, 이동, 압축과 복원, 배포용 압축, 다른 게임의 설정 가져오기를 사용할 수 있습니다. 특화설정에서 변경한 항목만 여러 게임에 적용할 수도 있습니다.
- **보관용 압축**은 CD 이미지와 세이브가 든 디스크까지 함께 압축하고 다음 실행 때 풉니다. 같은 경로에 내용이 다른 파일이 있으면 바깥 파일을 사용하고 압축 속 파일은 `~/.doogie-cli/backups/<게임 코드>/`에 남깁니다. 파일과 폴더 이름이 겹치면 압축을 유지합니다. 안내에 나온 항목의 이름을 바꾼 뒤 다시 풀어 주세요.
- 구버전에서 본편·설정·매뉴얼이 별도 압축 파일로 남아 있다면 **Ctrl+F5**로 목록을 갱신하고 게임을 우클릭해 압축을 해제하세요. 직접 수정한 설정과 매뉴얼을 유지하고, 내용이 다른 압축 속 파일은 백업합니다. 압축이 손상됐다면 원본을 유지하므로 문제가 생긴 파일을 교체한 뒤 다시 시도할 수 있습니다.
- **Delete**는 게임 폴더를 휴지통으로 보냅니다. 안에 다른 게임이 있으면 그 게임을 별도 경로로 먼저 옮기세요. 휴지통이 없는 디스크에서는 완전히 삭제할지 묻습니다.
- v1.5.2까지 삭제한 게임은 게임 경로의 숨은 폴더에 남아 있습니다. **폴더 다시 탐색**을 하면 되살리거나 휴지통으로 보낼 수 있습니다.
- 다운로드를 취소한 뒤 같은 주소를 입력하면 서버가 이어받기를 지원하고 파일의 동일성을 확인할 수 있을 때 중단한 부분부터 받습니다.

### 설정과 세이브

- **정보**에서 스크린샷과 매뉴얼을 열고, **명령**에서 실행 명령을 편집합니다. DOSBox-X 게임에서 **F12+P**로 찍은 화면도 스크린샷에 나옵니다. 게임별 파일을 수정하면 원본을 `~/.doogie-cli/backups/<게임 코드>/`에 보관합니다.
- 게임보다 먼저 실행할 DOS 프로그램이 있으면 **명령**에서 해당 줄을 우클릭하세요. **DOSBox에서 실행**은 다음 명령을 바로 진행하고, **DOSBox에서 실행 후 종료 대기**는 프로그램이 끝난 뒤 다음 명령을 실행합니다.
- **공통설정**은 `~/.doogie-cli/common.conf`, **특화설정**은 게임별 `edit.conf`에 저장됩니다. 메뉴가 별도 설정 파일을 지정하면 그 파일에 없는 항목만 공통설정에서 가져옵니다.
- Windows용 두기런처의 설정 1,227개를 읽고 저장합니다. 현재 실행 환경에서 적용되지 않는 항목은 설명에 표시됩니다. **확대**를 누르면 적용 버전과 기능 설명을 함께 볼 수 있습니다.
- Classic과 Modern에서 **공통설정**의 파일 열기 버튼으로 Windows의 구형·신형 `Default.conf`를 가져올 수 있습니다. Windows용으로 내보낼 때는 **다른 이름으로 저장**에서 파일명을 `Default.conf`로 지정하세요.
- **옵션**에서 실행 중인 게임 창의 좌표를 읽거나 직접 입력한 뒤 **게임 창 이동**을 누르세요. Classic에서는 **옵션 → 설정 → 설정된 좌표로 이동**을 사용합니다. 방향 버튼을 누르면 한 칸씩 이동합니다. macOS에서는 **시스템 설정 → 개인정보 보호 및 보안 → 손쉬운 사용**에서 Doogie Launcher를 허용해야 합니다. Linux에서는 X11에서만 다른 창을 이동할 수 있습니다.
- MIDI에 사용할 사운드폰트는 `~/.doogie-cli/SoundFont/`에 `.sf2` 또는 `.sf3` 파일을 넣고 설정 목록에서 선택하세요.
- DOS 게임에서 실물 CD를 쓰려면 **특화설정**의 CD 연결 방식에서 **실제 드라이브를 마운트**(Modern은 **실물 CD 연결 (DOS)**)를 선택하고 CD가 마운트된 폴더를 지정하세요. 같은 디스크의 오디오 트랙을 찾을 수 없으면 데이터 파일만 사용합니다.
- Windows 95·98은 공용 이미지를 준비한 다음 `9xboot` 설정에 지정된 디스크가 있으면 그 디스크를 부팅 원본으로 선택합니다.
- 원본 디스크를 보존하고 게임별 작업 복사본에 설정과 세이브를 저장합니다. DOSBox-X와 86Box에서 같은 게임을 실행하면 D 드라이브 복사본을 공유합니다. 백업할 때는 게임 폴더를 통째로 보관하세요.

## 게임 호환성

### 게임 유형

| 유형 | 지원 | 비고 |
|------|------|------|
| DOS 게임 | ✅ | DOSBox-X |
| Windows 3.1 | 게임별 확인 | 한국어·영어 환경 자동 설치 |
| Windows 95·98 DOSBox판 | ✅ | DOSBox-X와 해당 언어의 Windows 이미지 |
| Windows 95·98 86Box판 | 게임별 확인 | 86Box용 한글·영문·일문 부팅 이미지 |
| Windows 95·98 PCem판 | 게임별 확인 | 86Box 이미지 또는 원본 슬롯 이미지 선택 |
| Windows 2000·XP 86Box판 | 게임별 확인 | 86Box용 한글 부팅 이미지 |
| 콘솔·PC-98·PC-88 | 게임별 확인 | RetroArch (슈퍼 패미컴, 게임보이, 메가 드라이브 등) |

### 86Box와 PCem 게임

`게임 목록`에서 평소처럼 게임을 실행하세요. 여러 실행 방식이 있는 게임은 메뉴에서 선택할 수 있습니다. PCem으로 표시된 메뉴는 86Box에서 실행됩니다. DOSBox-X용 메뉴와 에디터도 그대로 사용할 수 있습니다.

- 86Box가 필요한 게임을 실행할 때 설치본이 없으면 [공식 배포본](https://github.com/86Box/86Box/releases/tag/v6.0)을 검증해 `~/.doogie-cli/executers/86Box/`에 설치합니다. 실행 파일을 직접 선택하려면 `DOOGIE_86BOX_BIN`을 지정하세요.
- 처음 필요한 Windows 이미지와 두기의 기기 설정·ROM은 게임 실행 시 한 번에 다운로드할 수 있습니다. 이미 준비한 ROM을 쓰려면 `DOOGIE_86BOX_ROMS`에 `machines`와 `video`가 들어 있는 디렉터리를 지정하세요.
- PCem용 DOS 게임은 86Box 기종에 맞는 그래픽 카드와 사운드 카드를 연결합니다. 호환되는 카드가 없으면 기종의 기본 장치를 사용합니다.
- 구형 PCem 게임은 **86Box 이미지**를 권장합니다. **PCem 원본 이미지**를 선택하면 슬롯별 디스크와 장치 설정을 사용하며, Windows에서 새 하드웨어 설치를 요청할 수 있습니다. 두 방식은 게임 디스크를 공유합니다. 별도의 PCem 전용 장치가 필요한 게임은 지원 범위에서 제외됩니다.

### 콘솔·PC-98·PC-88 게임

콘솔이나 PC-98, PC-88 에뮬레이터를 쓰도록 만든 패키지는 RetroArch로 실행합니다.

- 게임을 실행할 때 RetroArch와 코어, 글꼴과 BIOS 가운데 없는 것만 받습니다. Linux ARM64에서는 배포판이나 [Flathub](https://flathub.org/apps/org.libretro.RetroArch)의 RetroArch를 먼저 설치하세요. 실행 파일을 직접 선택하려면 `DOOGIE_RETROARCH_BIN`을 지정하세요.
- 세이브와 상태 저장은 게임 폴더의 `RetroArch/`에 있습니다.

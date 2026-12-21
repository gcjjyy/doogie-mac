# 두기의 고전게임 런처 · 비공식 macOS & Linux 빌드

> [!IMPORTANT]
> **이 프로젝트는 오리지널 두기런처 및 원작자와 아무런 관계가 없는 독립적인 비공식 프로젝트입니다.**
> macOS와 Linux용 데스크톱 앱과 CLI를 제공합니다. Windows용 원본은 [두기런처 공식 배포 글](https://nemo838.tistory.com/6567)에서 확인하세요.

DOS와 Windows 95·98 게임을 DOSBox-X와 86Box로 실행합니다. 데스크톱 앱과 CLI가 같은 게임 목록과 설정을 사용하므로, 기존 CLI 사용자는 앱을 열어 설치한 게임을 바로 선택할 수 있습니다.

**[v1.2.0 다운로드](https://github.com/gcjjyy/doogie-mac/releases/tag/v1.2.0)** · [데스크톱 앱 설치](#desktop) · [CLI 설치](#cli)

![macOS용 v1.2.0 첫 화면에서 게임 23개를 16×16 아이콘으로 보여 주는 기본 목록](docs/screenshots/library-default.png)

<a id="desktop"></a>
## 데스크톱 앱 설치

| 운영체제 | 프로세서 | v1.2.0 다운로드 |
|---|---|---|
| macOS | Apple Silicon (M 시리즈) | [ZIP](https://github.com/gcjjyy/doogie-mac/releases/download/v1.2.0/doogie-desktop-macos-arm64.zip) |
| macOS | Intel | [ZIP](https://github.com/gcjjyy/doogie-mac/releases/download/v1.2.0/doogie-desktop-macos-x64.zip) |
| Linux | x64 (amd64) | [DEB](https://github.com/gcjjyy/doogie-mac/releases/download/v1.2.0/doogie-desktop-linux-x64.deb) · [tar.gz](https://github.com/gcjjyy/doogie-mac/releases/download/v1.2.0/doogie-desktop-linux-x64.tar.gz) |
| Linux | ARM64 (aarch64) | [DEB](https://github.com/gcjjyy/doogie-mac/releases/download/v1.2.0/doogie-desktop-linux-arm64.deb) · [tar.gz](https://github.com/gcjjyy/doogie-mac/releases/download/v1.2.0/doogie-desktop-linux-arm64.tar.gz) |

**macOS**에서 ZIP을 풀고 `Doogie Launcher.app`을 응용 프로그램 폴더로 옮깁니다. DOSBox-X가 포함되어 있습니다. 압축 파일을 사용하려면 7-Zip이 필요합니다. Homebrew를 사용한다면 `brew install p7zip`으로 설치할 수 있습니다.

이 빌드는 Apple Developer ID 서명과 공증을 받지 않아 macOS에서 실행이 차단될 수 있습니다.

**Linux**에서는 DOSBox-X를 별도로 설치하고 터미널에서 `dosbox-x`가 실행되는지 확인하세요. Debian 12 기반 환경에서 빌드했습니다. 한글이 표시되지 않으면 한글 글꼴을 설치하세요.

DEB 파일을 내려받은 폴더에서 다음 명령을 실행합니다. 설치 후 앱 메뉴에서 두기의 고전게임 런처를 열 수 있습니다.

```sh
# x64
sudo apt install ./doogie-desktop-linux-x64.deb

# ARM64
sudo apt install ./doogie-desktop-linux-arm64.deb
```

tar.gz를 사용하려면 GTK 3, WebKitGTK 4.1, glibc 2.36 이상, xdg-utils와 7-Zip을 준비하세요. 압축을 푼 폴더에서 `./doogie-launcher`를 실행하고 `doogie-engine`을 같은 폴더에 두세요.

## 게임을 찾아 실행하기

1. **게임 추가**에서 두기의 고전게임 게시물 주소를 입력하거나 로컬 게임 폴더를 선택합니다. 게임 폴더 또는 `.7z`, `.7z.001`, `.7z.0001` 파일을 창에 끌어놓아도 됩니다. 로컬 게임은 라이브러리에 복사합니다.
2. **F3**으로 제목이나 한글 초성을 검색합니다. 왼쪽에서 장르, 실행기, 개발사 등으로 범위를 좁히고 상단의 보기 버튼으로 목록과 썸네일을 전환할 수 있습니다.
3. **더블클릭 또는 Enter**로 실행합니다. 게임에 여러 실행 방법이 있으면 실행할 항목을 선택합니다.

| 썸네일에서 게임 선택 | 게임별 실행 메뉴 |
|---|---|
| [![템페스트가 선택된 썸네일 보기](docs/screenshots/thumbs.png)](docs/screenshots/thumbs.png) | [![템페스트의 PCem, 도스박스, 에디터 실행 메뉴](docs/screenshots/launch.png)](docs/screenshots/launch.png) |

위 화면은 macOS용 v1.2.0 앱에서 촬영했습니다. 화면에 보이는 게임과 Windows 디스크 이미지는 배포 파일에 포함되지 않습니다.

### 설정과 세이브

- **정보**에서 스크린샷과 매뉴얼을 열고, **명령**에서 실행 명령을 편집합니다. 게임별 파일을 수정하면 원본을 `~/.doogie-cli/backups/<게임 코드>/`에 보관합니다.
- **공통설정**은 `~/.doogie-cli/common.conf`, **특화설정**은 게임별 `edit.conf`에 저장됩니다. 메뉴가 별도 설정 파일을 지정하면 그 파일에 없는 항목만 공통설정에서 가져옵니다.
- Windows 95·98은 선택한 설정의 `9xboot`에 지정된 게임 폴더 안의 이미지를 사용합니다. 지정이 없으면 실행기의 Windows 버전과 언어에 맞는 공용 이미지를 사용합니다.

<a id="cli"></a>
## CLI 설치

<img width="1739" height="814" alt="CLI 게임 목록" src="docs/screenshots/cli.png" />

### Homebrew

```sh
brew tap gcjjyy/doogie
brew install doogie-cli
doogie
```

기존 사용자는 `brew update && brew upgrade doogie-cli`로 업데이트합니다. Homebrew 설치에는 DOSBox-X, 86Box와 7-Zip이 포함됩니다.

### CLI 직접 다운로드

| 운영체제 | ARM64 | x64 |
|---|---|---|
| macOS | [Apple Silicon](https://github.com/gcjjyy/doogie-mac/releases/download/v1.2.0/doogie-cli-macos-arm64.tar.gz) | [Intel](https://github.com/gcjjyy/doogie-mac/releases/download/v1.2.0/doogie-cli-macos-x64.tar.gz) |
| Linux | [ARM64](https://github.com/gcjjyy/doogie-mac/releases/download/v1.2.0/doogie-cli-linux-arm64.tar.gz) | [x64](https://github.com/gcjjyy/doogie-mac/releases/download/v1.2.0/doogie-cli-linux-x64.tar.gz) |

압축을 풀고 해당 실행 파일을 실행하세요. macOS에서는 `executers` 폴더와 실행 파일을 같은 위치에 둡니다. 모든 배포 파일의 해시는 [SHA256SUMS](https://github.com/gcjjyy/doogie-mac/releases/download/v1.2.0/SHA256SUMS)에서 확인할 수 있습니다.

## 게임 호환성

### 게임 유형

| 유형 | 지원 | 비고 |
|------|------|------|
| DOS 게임 | ✅ | DOSBox-X |
| Windows 95·98 DOSBox판 | ✅ | DOSBox-X와 해당 언어의 Windows 이미지 |
| Windows 95·98 86Box판 | 게임별 확인 | 86Box용 한글·영문·일문 부팅 이미지 |
| Windows 95·98 PCem판 | 게임별 확인 | 86Box용 Windows에 기존 게임 디스크를 연결 |

### 86Box와 PCem 게임

`게임 목록`에서 평소처럼 게임을 실행하세요. 여러 실행 방식이 있는 게임은 메뉴에서 선택할 수 있습니다. PCem으로 표시된 메뉴는 86Box에서 실행됩니다. DOSBox-X용 메뉴와 에디터도 그대로 사용할 수 있습니다.

- 86Box가 필요한 게임을 실행할 때 설치본이 없으면 [공식 배포본](https://github.com/86Box/86Box/releases/tag/v6.0)을 검증해 `~/.doogie-cli/executers/86Box/`에 설치합니다. 실행 파일을 직접 선택하려면 `DOOGIE_86BOX_BIN`을 지정하세요.
- 처음 필요한 Windows 이미지와 두기의 기기 설정·ROM은 게임 실행 시 한 번에 다운로드할 수 있습니다. 이미 준비한 ROM을 쓰려면 `DOOGIE_86BOX_ROMS`에 `machines`와 `video`가 들어 있는 디렉터리를 지정하세요.
- 최초 실행 시 원본 디스크를 복제합니다. 이후 게임과 DOSBox-X 에디터는 `games/<게임 코드>/86Box/disks/`의 같은 복사본을 사용합니다. 게임을 옮기거나 삭제하기 전에는 Windows 설정과 세이브를 포함한 `86Box/` 폴더 전체를 백업하세요.
- 구형 PCem의 장치 설정은 두기 86Box의 Win9X 기본 구성으로 대체합니다. Windows 2000·XP나 별도의 PCem 전용 장치가 필요한 게임은 지원 범위에서 제외됩니다.

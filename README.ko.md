# Save My SSD

[English](README.md) · [한국어](README.ko.md) · [简体中文](README.zh-Hans.md) · [हिन्दी](README.hi.md) · [Español](README.es.md) · [Français](README.fr.md)

Windows x64 · Linux x86-64 | [최신 배포 파일](https://github.com/0disoft/save-my-ssd-releases/releases/latest) · [소스 코드](https://github.com/0disoft/save-my-ssd) · [GPL-3.0-only](LICENSE) · [Third-party notices](THIRD_PARTY_NOTICES.txt)

웹사이트의 저장 요청을 진단하는 브라우저 확장입니다. Chrome에서 지원하는 일부 입력창의 초안 저장 간격도 조절할 수 있습니다. Firefox는 진단을 지원합니다. 통계는 실제 SSD 쓰기량과 다를 수 있습니다.

## 설치

Firefox와 이 설치기가 연 Chrome for Testing을 닫고 일반 사용자로 실행하세요. GitHub 로그인이나 개발 도구가 필요 없습니다. 브라우저 다운로드를 위해 인터넷 연결과 여유 공간이 필요합니다.

**Windows** · [SaveMySSD-Setup.exe](https://github.com/0disoft/save-my-ssd-releases/releases/latest/download/SaveMySSD-Setup.exe)를 실행하거나 PowerShell에서 아래 명령을 실행하세요. 설치 EXE에는 Windows 코드 서명이 없습니다.

```powershell
$f=Join-Path $env:TEMP ("sms-"+[guid]::NewGuid()+".exe"); Invoke-WebRequest -UseBasicParsing https://github.com/0disoft/save-my-ssd-releases/releases/latest/download/SaveMySSD-Setup.exe -OutFile $f -ErrorAction Stop; & $f
```

**Linux** · systemd 사용자 세션이 있는 x86-64 데스크톱용입니다. 기본 데스크톱 라이브러리와 `tar`, `xz`를 사용합니다. Ubuntu에서는 누락된 NSS·NSPR·ALSA 라이브러리를 APT로 사용자 폴더에 받을 수 있습니다.

```sh
f=$(mktemp) && curl -fL https://github.com/0disoft/save-my-ssd-releases/releases/latest/download/save-my-ssd-linux-amd64 -o "$f" && chmod +x "$f" && "$f"
```

- **기본 모드**: Google Chrome for Testing 전용 프로필에서 개발자 모드를 켜고 확장을 로드합니다. 일반 Chrome의 로그인과 설정은 가져오지 않습니다. 이후 Windows 바탕 화면 또는 Linux 앱 메뉴의 **Save My SSD** 바로가기를 사용하세요.
- **일반 Chrome (`-regular`)**: 설치된 일반 Google Chrome의 `Default` 프로필에 설치하려면 최초 실행에 `-regular`를 붙이세요. 처음에 직접 개발자 모드를 켜고 **압축해제된 확장 로드**로 표시된 경로를 선택해야 합니다.
- **Firefox**: Mozilla 서명 XPI를 설치합니다. 설치된 Firefox의 기본 프로필을 하나로 찾을 수 있으면 사용합니다. 없거나 여러 개면 전용 프로필을 만들며, 필요한 경우 Mozilla에서 Firefox를 받습니다. Windows 설치 과정에서 관리자 승인이 필요할 수 있습니다.
- **추가 옵션**: `-isolated`는 Firefox도 별도 프로필을 사용하고, `-no-open`은 설치 후 창을 열지 않습니다. 사이트 접근과 자동 조정은 확장 팝업에서 직접 허용하세요.

## 자동 업데이트

Windows 작업 스케줄러 또는 Linux 사용자 타이머가 30분 주기로 공개 릴리스를 확인합니다. Chrome for Testing과 Firefox는 창을 닫은 상태에서 확장을 업데이트합니다. 일반 Chrome은 실행 중에 적용합니다. 이전 설치기가 만든 작업이 있다면 중복되지 않도록 중지하세요.

| 운영체제 | 설치 경로 |
|---|---|
| Windows | `%LOCALAPPDATA%\SaveMySSD\Public\save-my-ssd.exe` |
| Linux | `~/.local/share/save-my-ssd/save-my-ssd` |

같은 폴더의 `updates.log`에서 결과를 확인하세요. `-update`로 즉시 검사하고 `-stop`으로 업데이트와 바로가기를 제거합니다. 브라우저와 프로필은 삭제하지 않습니다. 전용 격리 설치의 경우 `-isolated`도 함께 사용하세요.

## 개인정보 및 저장소 범위

GitHub에서 설치 파일과 확장을, Google과 Mozilla에서 필요한 브라우저를 받습니다. 설정 및 관측 통계는 이 기기에 저장됩니다. 이 저장소는 배포 전용이며 원본 개발 소스와 서명 키는 포함하지 않습니다.

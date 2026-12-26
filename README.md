# maruremote

**maruremote**는 별도 설치 과정 없이 단일 실행파일로 실행해 웹 브라우저에서 바로 원격 데스크톱을 제어할 수 있는 초경량 원격 제어 서비스입니다.

- 홈페이지: https://remote.highmaru.com
- 공식 다운로드: https://github.com/dirmich/maru_remote/releases/latest

> 이 저장소는 **maruremote 실행파일 배포(Releases)와 서비스 소개 전용** 공개 저장소입니다.

## 주요 특장점

- **단일 실행파일 · 초경량 상주**: 설치 마법사 없이 바로 실행되며, 원격 접속자가 없을 때는 화면 캡처와 인코딩을 전혀 수행하지 않습니다.
- **브라우저에서 바로 제어**: 원격 측에 별도 뷰어 앱을 깔지 않고 웹 브라우저에서 Google 로그인 후 내 기기를 클릭해 바로 제어합니다.
- **P2P 직접 연결 우선**: 영상·오디오·키보드/마우스 입력은 WebRTC P2P 직접 연결로 저지연 전송되며, NAT로 막힌 환경에서만 안전하게 릴레이를 경유합니다.
- **강력한 보안**: 계정별 기기 격리, 기기별 토큰 즉시 폐기, 원격 제어 시작 시 재인증, 접속·보안 이력 확인, 보기만 모드를 지원합니다.
- **안전한 업데이트**: 새 버전 확인 시 SHA-256 해시를 검증하며, 원격 제어 중에는 연결을 끊지 않고 제어가 끝난 뒤 적용합니다.

## 다운로드 (6종 지원)

[Releases 페이지](https://github.com/dirmich/maru_remote/releases/latest) 또는 [maruremote 홈페이지 다운로드](https://remote.highmaru.com/downloads)에서 운영체제와 CPU에 맞는 실행파일을 내려받으세요.

| 운영체제 | 아키텍처 | 파일명 |
|---|---|---|
| Windows 10/11 | x64 (`amd64`) | `maruremote-windows-amd64.exe` |
| Windows 11 | ARM64 (`arm64`) | `maruremote-windows-arm64.exe` |
| macOS 13+ | Apple Silicon (`arm64`) | `maruremote-macos-arm64` |
| macOS 13+ | Intel (`amd64`) | `maruremote-macos-amd64` |
| Linux | x86_64 (`amd64`) | `maruremote-linux-amd64` |
| Linux | ARM64 (`arm64`) | `maruremote-linux-arm64` |

## 빠른 시작

1. **실행파일 실행**: 내려받은 파일을 실행하면 트레이(Windows/Linux) 또는 메뉴바(macOS)에 maruremote 아이콘이 표시되며, 재부팅 후에도 연결이 유지되도록 **로그인 시 자동 시작**이 기본으로 등록됩니다(트레이/메뉴바 또는 원격 설정에서 언제든 켜고 끌 수 있으며 설정값은 기기에 저장됩니다).
2. **기기 등록**: 첫 실행 시 기본 브라우저가 열리면 Google 계정으로 로그인하고 화면의 확인 코드를 확인한 뒤 기기를 등록합니다.
3. **원격 연결**: [remote.highmaru.com](https://remote.highmaru.com)의 **내 기기** 목록에서 온라인 상태인 기기를 누르면 바로 원격 화면이 열립니다.

### macOS 권한 설정 안내
- 첫 실행 시 **화면 기록** 또는 **손쉬운 사용** 권한이 꺼져 있으면 권한 상태와 시스템 설정 바로가기 안내 창이 자동으로 표시됩니다.
- 메뉴바 아이콘의 **화면 기록 설정 열기** / **손쉬운 사용 설정 열기**에서도 언제든 **시스템 설정 → 개인정보 보호 및 보안**으로 바로 이동할 수 있습니다.
- 터미널에서 실행 권한이 필요할 경우:
  ```bash
  chmod +x maruremote-macos-arm64  # Apple Silicon
  chmod +x maruremote-macos-amd64  # Intel
  ```

## 파일 무결성 확인 (SHA-256)

모든 릴리스에는 전체 실행파일의 체크섬을 담은 `SHA256SUMS.txt`와 `manifest.json`이 함께 제공됩니다.

```bash
# macOS / Linux
shasum -a 256 maruremote-macos-arm64

# Windows (PowerShell)
Get-FileHash .\maruremote-windows-amd64.exe -Algorithm SHA256
```

## 업데이트 안내

- 에이전트는 시작 시와 주기적으로 최신 버전을 확인하고, 새 버전이 있으면 트레이/메뉴바 메뉴에 업데이트 항목을 표시합니다.
- 기본값은 **수동 업데이트**이며, 트레이/메뉴바의 **자동 업데이트 (유휴 시 자동 적용)** 옵션으로 켜고 끌 수 있습니다.
- 업데이트 중 오류가 발생하면 기존 실행파일로 자동 복구됩니다.

# maruremote

**maruremote**는 설치 과정 없이 단일 실행파일로 실행해 웹 브라우저에서 바로 원격 데스크톱을 제어할 수 있는 초경량 원격 제어 도구입니다.

- 공식 홈페이지: https://maruremote.highmaru.com
- 배포 저장소: `dirmich/maru_remote` (실행파일 릴리스 및 설치 안내 전용)

## 다운로드

[Releases 페이지](https://github.com/dirmich/maru_remote/releases/latest) 또는 [maruremote 홈페이지 다운로드](https://maruremote.highmaru.com/downloads)에서 운영체제에 맞는 단일 실행파일을 내려받으세요.

| 운영체제 | 아키텍처 | 파일명 |
|---|---|---|
| Windows 10/11 | 64-bit (`amd64`) | `maruremote-windows-amd64.exe` |
| macOS 13+ | Apple Silicon (`arm64`) | `maruremote-macos-arm64` |
| macOS 13+ | Intel (`amd64`) | `maruremote-macos-amd64` |
| Linux | x86_64 (`amd64`) | `maruremote-linux-amd64` |

## 빠른 시작

1. **실행파일 실행**: 내려받은 단일 실행파일을 실행하면 트레이(Windows/Linux) 또는 메뉴바(macOS)에 아이콘이 표시됩니다.
2. **기기 등록**: 첫 실행 시 기본 브라우저가 열리면 Google 계정으로 로그인하고 기기 등록을 승인합니다.
3. **원격 연결**: [maruremote.highmaru.com](https://maruremote.highmaru.com)의 **내 기기** 목록에서 온라인 상태인 기기를 눌러 바로 원격 화면을 제어합니다.

### macOS 실행 시 안내
- 처음 실행할 때 실행 권한이 필요하면 터미널에서 실행 권한을 부여하세요:
  ```bash
  chmod +x maruremote-macos-amd64 # 또는 maruremote-macos-arm64
  ```
- **시스템 설정 → 개인정보 보호 및 보안**에서 **화면 기록**과 **손쉬운 사용** 권한을 허용해야 원격 화면 송출 및 입력 제어가 동작합니다.

## 무결성 검증 (SHA-256)

모든 릴리스에는 `SHA256SUMS.txt`와 `manifest.json`이 함께 게시됩니다.

```bash
# macOS / Linux
shasum -a 256 maruremote-macos-amd64

# Windows (PowerShell)
Get-FileHash .\maruremote-windows-amd64.exe -Algorithm SHA256
```

## 자동 업데이트

- 에이전트는 시작 시와 주기적으로 최신 버전을 확인하고, 새 버전이 있으면 트레이/메뉴바 메뉴에 업데이트 안내를 표시합니다.
- 기본값은 수동 업데이트(`auto_update: false`)이며, 트레이/메뉴바의 **자동 업데이트 (유휴 시 자동 적용)** 옵션으로 켜고 끌 수 있습니다.
- 업데이트 적용 시 SHA-256 해시를 검증하며, 원격 제어 세션이 진행 중일 때는 연결을 끊지 않고 제어가 끝난 뒤 적용합니다.

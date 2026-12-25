# 정시스템 설치파일 배포 (jeong-system-releases)

정시스템(Jeong System) 공식 홈페이지 **다운로드센터**에서 연결하는 설치파일 배포 전용 공개 저장소입니다.
소스코드는 포함되어 있지 않으며, 설치파일(.exe)만 GitHub Release로 배포합니다.

- 공식 홈페이지: https://jeong-system.onrender.com/#downloads

## 바로계산서 (Baro Gyeseanseo) v1.1.0 — Windows 10/11 64-bit (2026-12-24 최신 빌드 · 업데이트 겸용)

| 파일 | 설명 |
| --- | --- |
| `BaroGyeseanseo-Setup-1.1.0.exe` | 설치형 (약 146.9MB) — NSIS 설치 마법사 + 사용권 계약 동의 |
| `BaroGyeseanseo-Portable-1.1.0.exe` | 무설치 포터블 (약 125.9MB) |

- **신규 설치 · 기존 v1.0.0 사용자 덮어씌우기 업데이트 겸용 (라이선스·데이터 유지)**
- v1.1.0 변경: 회원가입 단계 제거(아이디·비밀번호 로그인) · 기본 계정 `admin` / `1234` 자동 생성 · 복구용 이메일 등록 · 비밀번호 초기화
- 전자세금계산서 정기 자동발행 · 미수금 관리 · 거래처 엑셀/CSV 일괄 가져오기 · 팝빌(Popbill) 연동
- 3중 라이선스 잠금(사업자등록번호 · 인원수 상한 1/5/10인 · PC 고유번호)
- 라이브 데모 https://baro-gyesanseo.onrender.com (테스트 계정 `admin` / `1234`)
- Release: https://github.com/guds2082-bot/jeong-system-releases/releases/tag/baro-gyesanseo-v1.1.0-20261224
- 이전 버전: [baro-gyesanseo-v1.0.0-20261223](https://github.com/guds2082-bot/jeong-system-releases/releases/tag/baro-gyesanseo-v1.0.0-20261223)
- 미서명 실행파일이므로 Windows SmartScreen 안내가 표시될 수 있습니다: **추가 정보 → 실행**
- 설치가이드: https://jeong-system.onrender.com/downloads/바로계산서_설치가이드.txt
- 문의: guda12@naver.com

## 바로카운트 (Baro Count) 거래처용 수집기 v1.2.0 — Windows 10/11 64-bit

| 파일 | 설명 |
| --- | --- |
| `BaroCount-Collector-Setup-1.2.0.exe` | 설치형 (약 120.7MB) |
| `BaroCount-Collector-Portable-1.2.0.exe` | 무설치 포터블 (약 110.6MB) |
| `BaroCount-Collector-Install-Guide-v1.2.0.txt` | 설치·사용 안내 |

- 거래처(사업자) 사무실 PC 1대에 설치해 캐논·HP 복사기 여러 대의 흑백·컬러 카운트를 SNMP v2c **읽기 전용**으로 읽어 `https://baro-count.onrender.com` 서버로 자동 보고
- **실제 SNMP 모드 / 시뮬레이션 모드** · 3초 [지금 수집 요청] 폴링 · 정기 수집(09:00·17:00) · 트레이 상시 실행 · 윈도우 시작 시 자동 실행
- Release: https://github.com/guds2082-bot/jeong-system-releases/releases/tag/baro-count-collector-v1.2.0
- 미서명 실행파일이므로 Windows SmartScreen 안내가 표시될 수 있습니다: **추가 정보 → 실행**
- 문의: guda12@naver.com

## 바로원격 (Baro Remote) 에이전트 v1.3.3 — Windows 10/11 64-bit

| 파일 | 설명 |
| --- | --- |
| `BaroRemote-Agent-Setup-1.3.3.exe` | 설치형 · 덮어씌우기 업데이트 겸용 (약 115.2MB) |
| `BaroRemote-Agent-Portable-1.3.3.exe` | 무설치 포터블 (약 105.6MB) |

- v1.3.3: PowerShell 입력 브리지 근본 수정 — 첫 기동 READY 대기(최초 45초) · C# 컴파일 DLL 1회 캐시 · 마우스 이동 병합 · 응답 복구 시 지원자 화면 오류 배너 자동 해제 · 원인 로그 강화(`ps1Path`·`readyWaitMs`·`exitCode`·`stderr`)
- v1.3.2 이하 기능 유지: 즉석 6자리 코드+일회용 비번 · 단골 PC 1클릭+2차 PIN · 수락 창 없이 바로 연결 · 파일 즉시 수신 · 다중 모니터 전환 · 화질 선택 · 이용권 승인 게이트 · 자동 업데이트 · 접속 감사 로그
- v1.3.0~v1.3.2 사용자는 앱 상단 [지금 업데이트] 또는 `BaroRemote-Agent-Setup-1.3.3.exe` 덮어씌우기 설치(기존 설정·등록 정보 유지).
- Release: https://github.com/guds2082-bot/jeong-system-releases/releases/tag/baro-remote-v1.3.3
- 이전 버전: [baro-remote-v1.3.2](https://github.com/guds2082-bot/jeong-system-releases/releases/tag/baro-remote-v1.3.2) · [baro-remote-v1.3.1](https://github.com/guds2082-bot/jeong-system-releases/releases/tag/baro-remote-v1.3.1) · [baro-remote-v1.3.0](https://github.com/guds2082-bot/jeong-system-releases/releases/tag/baro-remote-v1.3.0) · [baro-remote-v1.2.0](https://github.com/guds2082-bot/jeong-system-releases/releases/tag/baro-remote-v1.2.0) · [baro-remote-v1.1.0](https://github.com/guds2082-bot/jeong-system-releases/releases/tag/baro-remote-v1.1.0)
- 미서명 실행파일이므로 Windows SmartScreen 안내가 표시될 수 있습니다: **추가 정보 → 실행**
- 설치가이드: https://jeong-system.onrender.com/downloads/바로원격_에이전트_설치가이드.txt
- 문의: guda12@naver.com

# 정시스템 설치파일 배포 (jeong-system-releases)

정시스템(Jeong System) 공식 홈페이지 **다운로드센터**에서 연결하는 설치파일 배포 전용 공개 저장소입니다.
소스코드는 포함되어 있지 않으며, 설치파일(.exe)만 GitHub Release로 배포합니다.

- 공식 홈페이지: https://jeong-system.onrender.com/#downloads

## 바로계산서 (Baro Gyeseanseo) v1.0.0 — Windows 10/11 64-bit (2026-12-23 최신 빌드)

| 파일 | 설명 |
| --- | --- |
| `BaroGyeseanseo-Setup-1.0.0.exe` | 설치형 (약 146.9MB) — NSIS 설치 마법사 + 사용권 계약 동의 |
| `BaroGyeseanseo-Portable-1.0.0.exe` | 무설치 포터블 (약 125.9MB) |

- 전자세금계산서 정기 자동발행 · 미수금 관리 · 거래처 엑셀/CSV 일괄 가져오기 · 팝빌(Popbill) 연동
- 3중 라이선스 잠금(사업자등록번호 · 인원수 상한 1/5/10인 · PC 고유번호), 정식 납품 모드(`ENABLE_DEMO=false`)는 라이선스 키 등록 후 회원가입
- 테스트·데모 모드 기본 계정 `admin` / `1234` (라이브 데모 https://baro-gyesanseo.onrender.com)
- Release: https://github.com/guds2082-bot/jeong-system-releases/releases/tag/baro-gyesanseo-v1.0.0-20261223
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

## 바로원격 (Baro Remote) 에이전트 v1.2.0 — Windows 10/11 64-bit

| 파일 | 설명 |
| --- | --- |
| `BaroRemote-Agent-Setup-1.2.0.exe` | 설치형 (약 120.8MB) |
| `BaroRemote-Agent-Portable-1.2.0.exe` | 무설치 포터블 (약 110.7MB) |

- v1.2.0: 원격 지원자(회원) 계정 기반 상시 접속 — 지원자가 아이디·비밀번호로 PC를 등록하면 [바로 접속], 고객 PC는 윈도우 시작 시 자동 실행 + 재부팅 후 자동 재연결
- 이전 버전: [baro-remote-v1.1.0](https://github.com/guds2082-bot/jeong-system-releases/releases/tag/baro-remote-v1.1.0)
- 미서명 실행파일이므로 Windows SmartScreen 안내가 표시될 수 있습니다: **추가 정보 → 실행**
- 설치가이드: https://jeong-system.onrender.com/downloads/바로원격_에이전트_설치가이드.txt
- 문의: guda12@naver.com

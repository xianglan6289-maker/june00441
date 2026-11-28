# PRIMORIA Distribution

프리모리아 런처의 모드팩 배포 저장소입니다.

- Minecraft Java Edition: 1.21.1
- NeoForge: 21.1.267
- Java: 21
- Primoria mod: 0.1.8-stage1

## 배포 준비 상태

현재 정식 배포 전입니다. `mods/primoria-0.1.8-stage1.jar` 업로드, SHA-256 검증, NeoForge 실행 호환성 확인 및 실제 서버 주소 설정이 필요합니다.

`checksums.json`은 모드 파일 검증용 준비 정보이며, Helios/Haebom 런처에서 읽는 전체 `distribution.json`을 대체하지 않습니다. NeoForge 설치 프로필과 라이브러리 및 실행 인수를 검증한 후에만 최종 manifest를 게시합니다.

배포 주소 (최종 파일 게시 후 사용): `https://raw.githubusercontent.com/xianglan6289-maker/june00441/main/distribution.json`

인증 토큰, 클라이언트 시크릿, 서버 월드 및 개인 설정 파일은 이 공개 저장소에 업로드하지 않습니다.

## 2026-11-29 1차 배포 후보

- Minecraft 1.21.1 / NeoForge 21.1.267 / Java 21 / Primoria protocol 10.
- Release artifact: `primoria-0.1.8-stage1-release1.jar`. Existing launcher downloads to `mods/primoria.jar`.
- SHA-256: `2076553d0296ee02d0ff8b56a299093ab7abbe30c9d7ed1aff2239e584175538`.
- 69 automated tests passed; creative tab, armor materials and chapter 1/2 HP verified in development runtime.
- Earlier artifact retained for rollback. No world or account data included.

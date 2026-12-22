**한국어** · [English](README.en.md)

# AA_HUD_CUSTOM — AA HUD 고급설정 MINI용 커스텀 (nbt-aahud)

MINI Custom App Installer 의 **NBT 'Android Auto HUD' 탭 → '기존'** 릴리스를 만드는 레포입니다(2026-12-16 설치 앱 레포에서 분리).
Android Auto 길안내를 NBT EVO HUD 에: nbt-aad 에 LD_PRELOAD 하는 `libaahud.so` + iDrive Connected 메뉴 'AA HUD 고급설정'.
Wide View 그림을 원하면 [AA_HUD_WIDE_VIEW](https://github.com/shinjy0720/AA_HUD_WIDE_VIEW) 를 쓰세요.

| 경로 | 내용 |
|---|---|
| `tools/nbt-aahud/` | shim(aa_hud_shim.c), 그리기(aa_draw.cpp), AA 사본 빌드(build-aa-variant.sh), 설치 스크립트, 시험, 홈 화면 타일 묶기 |
| `.github/workflows/nbt-aahud-release.yml` | 빌드·릴리스(수동 실행, 버전 입력) → 태그 `nbt-aahud-V<버전>-<커밋>`, `mini-nbt-aahud-payload-V<버전>.zip` |

## 빌드 구조
워크플로는 **MINI-Custom-App-Installer 를 바탕으로 체크아웃**(카메라 DB, 그림 고지, 홈 화면 타일 third_party/nbt-aa-tile)하고,
**Carplay_Hud_Custom** 의 패치 체인·업스트림 zip·build-hud-release.yml(같은 커밋의 CarPlay HUD 와 똑같이 그리도록 `apply-hud-patches.sh` 가 읽음)과
이 레포의 `tools/nbt-aahud` 를 그 위에 덮어 예전과 같은 경로에서 빌드합니다.

## 이 레포를 쓰는 곳
- Carplay_Hud_Custom: HUD 기본값 파일 `tools/nbt-aahud/aahud-defaults` 를 같이 씀
- AA_HUD_WIDE_VIEW: 홈 화면 타일 묶기(`pack-aa-tile.sh`)
- 규칙: CP(Carplay_Hud_Custom)와 AA(이 레포)는 같이 고치고 같이 릴리스합니다.

Required Notice: Copyright (c) 2026 nanaisu - NBT-AAD (https://github.com/Sq00ky/Supra-iDrive6-Android-Auto). PolyForm Noncommercial 1.0.0.

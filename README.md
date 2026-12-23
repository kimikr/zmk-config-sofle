# Sofle Choc Wireless — ZMK v0.3 설정 (Hyprland + Vim + 한글)

## 키맵 구조 요약 (순정 ZMK v0.3, 4+1층)

### 0. `BASE` (기본층)
- **왼바깥열**: `` ` ``(`1`옆) · `ESC`(`Q`옆) · `TAB`(`A`옆) · `LSHFT`(`Z`옆)
- **오른바깥열**: `=`(`0`옆) · `-`(`P`옆) · `'`(`;`옆) · `\`(`/`옆)
- **왼엄지 (`L1~L5`)**: `ALT` · `CTRL` · `OS(WIN)` · `BKSP` · `SPC`
- **오른엄지 (`R5~R1`)**: `ENT` · **`FN/한영`** *(홀드 `FN` / 탭 `RALT`, 노트북 `korean:ralt_hangul`로 한영)* · `CMD(WIN)` · `CTRL` · `ALT`
- **콤보**: `L3(OS) + R3(CMD)` 양쪽 WIN 동시타 = **Caps Word** (`BASE`층 전용, 오타 0%)
- **노브**: 왼 = **볼륨** *(클릭 음소거)* · 오 = **마우스 휠 스크롤** *(클릭 `2층 MOUSE` 토글)*

### 1. `FN` (`R4` 홀드 / 탭 `한영`)
- **숫자열**: `F11`, `F1~F10`, `F12`
- **왼손**: `이전곡 / 재생 / 다음곡`(Q/W/E), **`{ } [ ]`**(A/S/D/F), **`2층 MOUSE 토글`**(G), `L3 = 3층 SYS 홀드`, `L4 = DEL`
- **오른손**: `Home / PgUp / PgDn / End / PrtSc / BKSP`(Y~`-`), **`← / ↓ / ↑ / →`**(H/J/K/L), **`( )`**(N/M)
- **노브**: 왼 = **화면 밝기** *(클릭 재생/정지)* · 오 = **마우스 휠 스크롤** *(클릭 `2층 MOUSE` 토글, 0층과 동일)*

### 2. `MOUSE` (`FN+G` 또는 오른노브 클릭 토글 · `ESC`/`G`/`SPC`/오른노브 클릭 = `0층 BASE` 복귀)
- **오른손**: `H/J/K/L` 커서 이동 · `Y/U/I/O` 스크롤 좌/하/상/우
- **왼손**: `F/D/S` 좌/우/휠클릭 *(양손 드래그 가능)* · `Q/Z` 앞으로/뒤로(`MB5`/`MB4`) · **`A` 홀드 = 4층 정밀 커서**(1/4 속도)
- **노브**: 왼 = **확대/축소 `Ctrl +/-`** *(클릭 `Ctrl+0`)* · 오 = **마우스 휠 스크롤** *(클릭 `0층 BASE` 복귀)*

### 3. `SYS` (`R4(FN) + L3(OS)` 양손 홀드 — 실수 방지 격리)
- `1~5`: `BT0`(노트북) · `BT1`(아이폰) · `BT2~4`
- `Q / W / E`: `OUT_TOG`(USB↔BT 전환) · `OLED` 전원 토글 · `ZMK Studio` 잠금해제
- `Z / X`: `BT_CLR`(현재 슬롯 초기화) · `BT_CLR_ALL`(전체 초기화)
- **좌우 대칭**: `V / B` = 왼쪽 `RESET` / `BOOT` ↔ `N / M` = 오른쪽 `BOOT` / `RESET`

---

## 빌드 & 플래싱 방법
1. 이 폴더를 GitHub 저장소로 push → GitHub Actions 탭에서 `Build ZMK firmware` 자동 실행.
2. 완료 후 아티팩트에서 `sofle_left.uf2`, `sofle_right.uf2` 다운로드.
3. nice!nano를 USB-C로 연결 → 물리 리셋 버튼 2번 빠르게 누름(또는 `SYS`층 좌/우 `BOOT`) → 이동식 디스크(`NICENANO`)에 `.uf2` 복사.
4. OLED가 처음에 안 켜지면 `FN + L3(OS) + W`(OLED 토글) 누르고 1분 대기 후 양쪽 리셋.
5. 소소한 키 변경은 USB 연결 후 `FN + L3(OS) + E`(ZMK Studio 잠금해제) → [ZMK Studio](https://zmk.studio)에서 실시간 수정.

## 설계 메모 (2026-12-20, Hyprland + Vim 전환)
- **양쪽 `LALT`/`LCTRL`/`LGUI` 통일**: XKB `kr`/AltGr 충돌 방지로 `RALT` 대신 `LALT` 통일, 모디파이어 전부 일반 홀드.
- **`fn_han` (`R4`)**: `flavor = "balanced"`, `tapping-term-ms = <180>`, `require-prior-idle-ms` 미사용 → 타이핑 직후에도 `FN+키` 즉발 반응.
- **`MOUSE` & `MOUSE_SLOW`**: `H/J/K/L` Vim 방향키로 통일, 왼손 `A` 홀드 정밀 커서 / `Z` 뒤로(`MB4`).

# Sofle Choc Wireless — ZMK v0.3 설정 (Emacs + EWM + 한글)

## 키맵 구조 요약 (순정 ZMK v0.3, 4+1층)

### 0. `BASE` (기본층)
- **왼엄지 (`L1~L5`)**: `—` · `WIN`*(원샷)* · `ALT`*(원샷)* · **`FN`** *(원샷 `&sl` + 홀드)* · `SPC`
- **오른엄지 (`R5~R1`)**: **`BKSP`** *(`Alt+BKSP` → `Ctrl+BKSP` 전역 단어삭제)* · **`CTRL/한영`** *(홀드 `LCTRL` / 탭 `LANG1`)* · `ALT`*(원샷)* · `WIN`*(원샷)* · `—`
- **오른바깥열**: `=`(`0`옆) · `-`(`P`옆) · **`ENT`**(`;`옆 홈로우) · `'`(`/`옆)
- **콤보**: `L3(ALT) + R3(ALT)` 동시타 = **Caps Word** (`BASE`층 전용, 오타 0%)
- **노브**: 왼 = **EWM 워크스페이스 좌/우** *(클릭 `C-x b`)* · 오 = **마우스 휠 스크롤** *(클릭 `2층 MOUSE` 토글)*

### 1. `FN` (`L4` 홀드 또는 1타 원샷)
- **숫자열**: `F11`, `F1~F10`, `F12`
- **왼손**: `PrtSc`(ESC자리), `이전곡 / 재생 / 다음곡`(Q/W/E), **`< > ( )`**(A/S/D/F), **`2층 MOUSE 토글`**(G)
- **오른손**: `Home / PgUp / ↑ / PgDn / End / _`(Y~`-`), `| / ← / ↓ / → / \`(H~`;`), `[ / ] / { / }`(M~`/`), `R5 = DEL`, `R2 = 3층 SYS 홀드`
- **노브**: 왼 = **화면 밝기** *(클릭 재생/정지)* · 오 = **볼륨** *(클릭 음소거)*

### 2. `MOUSE` (`FN+G` 또는 오른노브 클릭 토글 · `ESC`/`G`/`SPC`/오른노브 클릭 = `0층 BASE` 복귀)
- **오른손**: `I/J/K/L` 커서 이동 · `Y/U/O/P` 스크롤 좌/상/하/우
- **왼손**: `F/D/S` 좌/우/휠클릭 *(양손 드래그 가능)* · `Q/A` 앞으로/뒤로(`MB5`/`MB4`) · **`Z` 홀드 = 4층 정밀 커서**(1/4 속도)
- **노브**: 왼 = **확대/축소 `Ctrl +/-`** *(클릭 `Ctrl+0`)* · 오 = **마우스 휠 스크롤** *(클릭 `0층 BASE` 복귀)*

### 3. `SYS` (`L4(FN) + R2(WIN)` 양손 홀드 — 실수 방지 격리)
- `1~5`: `BT0`(노트북) · `BT1`(아이폰) · `BT2~4`
- `Q / W / E`: `OUT_TOG`(USB↔BT 전환) · `OLED` 전원 토글 · `ZMK Studio` 잠금해제
- `Z / X`: `BT_CLR`(현재 슬롯 초기화) · `BT_CLR_ALL`(전체 초기화)
- **좌우 대칭**: `V / B` = 왼쪽 `RESET` / `BOOT` ↔ `N / M` = 오른쪽 `BOOT` / `RESET`

---

## 빌드 & 플래싱 방법 (휴가 때)
1. 이 폴더를 GitHub 저장소로 push → GitHub Actions 탭에서 `Build ZMK firmware` 자동 실행.
2. 완료 후 아티팩트에서 `sofle_left.uf2`, `sofle_right.uf2` 다운로드.
3. nice!nano를 USB-C로 연결 → 물리 리셋 버튼 2번 빠르게 누름(또는 `SYS`층 좌/우 `BOOT`) → 이동식 디스크(`NICENANO`)에 `.uf2` 복사.
4. OLED가 처음에 안 켜지면 `FN + R2(WIN) + W`(OLED 토글) 누르고 1분 대기 후 양쪽 리셋.
5. 소소한 키 변경은 USB 연결 후 `FN + R2(WIN) + E`(ZMK Studio 잠금해제) → [ZMK Studio](https://zmk.studio)에서 실시간 수정.

## 설계 결정 메모 (2026-12-08, Claude Opus 5.5 ZMK v0.3 소스 리뷰 반영)
- **`&sl FN` 단독 사용**: ZMK v0.3 `behavior_sticky_key.c`상 `&sl`만으로 홀드 시 `&mo`처럼 연타·탭 시 1타 동작(별도 hold-tap 불필요). 단 `&sl`은 `&caps_word`로 해제되지 않으므로 `Caps Word`는 `L3+R3` 콤보 전용(`FN+TAB` 비움), `MOUSE` 탈출은 전부 `&to BASE`.
- **양쪽 `LALT`/`LGUI` 통일 & `&sk` 옵션**: XKB `kr`/AltGr 충돌 방지로 `RALT` 대신 `LALT` 통일. `quick-release` ON(롤링 오발 방지), `lazy` OFF(`alt_bspc` `mod-morph`가 `MOD_LALT` 감지하도록). `LShift`는 한글 쌍자음 때문에 일반 홀드.
- **표준 `-`(`&kp MINUS`) 유지**: `-`/`_` 스왑(`mod-morph`)은 `->` 롤오버 오타(`-.`), `C--`→`C-_`(Undo 오작동), 내장 키보드 습관 충돌로 기각. 대신 `FN`층 같은 `P`옆에 `_` 1타 배치.
- **`L1`·`R1` 비움**: 실물 써보면서 필요 시 ZMK Studio로 채움.

## 실물 / 아이폰 원격 시 확인 사항
- 아이폰 Moonlight 원격에서 `LANG1`(한영) 통과 여부 및 `Ctrl+Space` iOS 가로채기 여부 확인 (Emacs 마크 대안: `C-@`).
- `R4` (`&mt LCTRL LANG1`)는 `require-prior-idle-ms = <150>`으로 튜닝돼 있으며, 실사용 후 오발이 느껴지면 `tapping-term-ms` 조정 또는 단독키 분리.
- 노브 마우스 스크롤(`scroll_enc`) 속도는 실물에서 `ZMK_POINTING_DEFAULT_SCRL_VAL` / `tap-ms` 미세 조정.
- 실기기에서 `->` 롤오버 및 `Caps Word` + `Shift + -`(`_`) 연속 입력 확인.

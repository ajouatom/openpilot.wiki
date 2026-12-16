<!-- CARROT:GENERATED schema="1" locale="ko" group="VEH_CANFD" param="CcncTrafficBackground" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# CCNC 계기판 신호등 배경

**메뉴:** 차량·하드웨어 \> CANFD·HDA

---

<!-- CARROT:SETTING:BEGIN CcncTrafficBackground -->
<a id="CcncTrafficBackground"></a>

## CCNC 계기판 신호등 배경

`CcncTrafficBackground`

신호등에 따라 CCNC 계기판 배경을 바꿈. 빨강: 감지 중 초록: 전환 후 2초

<!-- CARROT:AUTO:BEGIN CcncTrafficBackground -->
<!-- CARROT:AUTO:SOURCE facts="810d47713c9dbd95e5df817f3fbefc71aeeb5d61bdb8894cd43a6e43a08c1cfc" semantic="931f6e853bb0f727ff24c2e3621a2674e4cfd7e9fcb0031b09af945c48511fda" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **종류:** 토글
- **기본값:** `0`
- **범위:** `0` ~ `1`
- **메뉴:** 차량·하드웨어 \> CANFD·HDA
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END CcncTrafficBackground -->

<!-- CARROT:MANUAL:BEGIN CcncTrafficBackground -->
<!-- CARROT:REVIEW reviewed-for="a384d27d552cb1006f160c4f53c1c2198356bc1f61e0b307e0a7710e03354404" reviewed-at="2026-11-16T08:00:00+09:00" -->
<!-- CARROT:SECTION:BEGIN BEHAVIOR -->
### 동작

켜면 적색 신호가 감지되는 동안 계기판 배경을 빨간색으로, 녹색으로 전환된 뒤 2초간 초록색으로 표시합니다. 끄면 기존 배경 선택을 사용합니다.
<!-- CARROT:SECTION:END BEHAVIOR -->

<!-- CARROT:SECTION:BEGIN USAGE -->
### 사용

카메라 SCC CAN-FD와 오픈파일럿 종방향 제어에서 적용됩니다. 신호 판단은 현재 Carrot 신호 상태를 따릅니다.
<!-- CARROT:SECTION:END USAGE -->
<!-- CARROT:MANUAL:END CcncTrafficBackground -->

<!-- CARROT:SETTING:END CcncTrafficBackground -->

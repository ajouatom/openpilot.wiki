<!-- CARROT:GENERATED schema="1" locale="ko" group="DISP_SCREEN" param="ShowRadarInfo" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# 레이더감지정보(0)

**메뉴:** 화면 표시 \> 정보 표시

---

<!-- CARROT:SETTING:BEGIN ShowRadarInfo -->
<a id="ShowRadarInfo"></a>

## 레이더감지정보(0)

`ShowRadarInfo`

0: 안함 1: 표시함 2: 상대위치 3: 정지차량

<!-- CARROT:AUTO:BEGIN ShowRadarInfo -->
<!-- CARROT:AUTO:SOURCE facts="3e6b83b8e70b9654fe7b3ed3b52b4755089a2366a449d3b2061fbd64e5cb21b9" semantic="fb6304349c3a0b1cfa84b4b40b7437938cd0f850a9949f10e2c90253a72c5c3d" review="current" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **종류:** 구간 선택
- **기본값:** `0`
- **범위:** `0` ~ `3`
- **변경 단위:** `1`
- **메뉴:** 화면 표시 \> 정보 표시
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END ShowRadarInfo -->

<!-- CARROT:MANUAL:BEGIN ShowRadarInfo -->
<!-- CARROT:REVIEW reviewed-for="fb6304349c3a0b1cfa84b4b40b7437938cd0f850a9949f10e2c90253a72c5c3d" reviewed-at="2026-07-24T16:44:29+09:00" -->
<!-- CARROT:SECTION:BEGIN BEHAVIOR -->
### 동작

선택값에 따라 다음과 같이 동작합니다.

- `0` — 안함
- `1` — 표시함
- `2` — 상대위치
- `3` — 정지차량
<!-- CARROT:SECTION:END BEHAVIOR -->

<!-- CARROT:SECTION:BEGIN USAGE -->
### 사용

주행 화면에서 정보의 위치와 가독성을 확인하고, 필요한 정보만 표시되도록 선택합니다.
<!-- CARROT:SECTION:END USAGE -->
<!-- CARROT:MANUAL:END ShowRadarInfo -->

<!-- CARROT:SETTING:END ShowRadarInfo -->

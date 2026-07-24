<!-- CARROT:GENERATED schema="1" locale="ko" group="HUD_SCREEN" param="ClusterHudLiveFps" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# 외부 HUD 라이브 FPS 제한(1)

**메뉴:** 화면 표시 \> 외부 HUD \> 화면·카메라

---

<!-- CARROT:SETTING:BEGIN ClusterHudLiveFps -->
<a id="ClusterHudLiveFps"></a>

## 외부 HUD 라이브 FPS 제한(1)

`ClusterHudLiveFps`

0: 무제한(진단용) 1: 10 FPS(기본) 2: 20 FPS 3: 30 FPS 4: 40 FPS 5: 50 FPS 6: 60 FPS

<!-- CARROT:AUTO:BEGIN ClusterHudLiveFps -->
<!-- CARROT:AUTO:SOURCE facts="7d178cd0bded5ec261bfef3f6f4265e6438f51bdf7a6e2e7ea0538ab00d82817" semantic="81d4275285b8674b7d348c5891271293aad4806d55c49f55d79ac47f43de9534" review="current" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **종류:** 선택
- **기본값:** `1`
- **범위:** `0` ~ `6`
- **변경 단위:** `1`
- **메뉴:** 화면 표시 \> 외부 HUD \> 화면·카메라
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END ClusterHudLiveFps -->

<!-- CARROT:MANUAL:BEGIN ClusterHudLiveFps -->
<!-- CARROT:REVIEW reviewed-for="81d4275285b8674b7d348c5891271293aad4806d55c49f55d79ac47f43de9534" reviewed-at="2026-07-24T16:44:29+09:00" -->
<!-- CARROT:SECTION:BEGIN BEHAVIOR -->
### 동작

선택값에 따라 다음과 같이 동작합니다.

- `0` — 무제한(진단용)
- `1` — 10 FPS(기본)
- `2` — 20 FPS
- `3` — 30 FPS
- `4` — 40 FPS
- `5` — 50 FPS
- `6` — 60 FPS
<!-- CARROT:SECTION:END BEHAVIOR -->

<!-- CARROT:SECTION:BEGIN USAGE -->
### 사용

외부 HUD에서 화면 지연·선명도·CPU 사용량을 함께 확인하며 모드를 선택합니다.
<!-- CARROT:SECTION:END USAGE -->
<!-- CARROT:MANUAL:END ClusterHudLiveFps -->

<!-- CARROT:SETTING:END ClusterHudLiveFps -->

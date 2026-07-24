<!-- CARROT:GENERATED schema="1" locale="ko" group="DISP_BRIGHT" param="ShowModelView" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# 주행화면 표시 모드(C4)

**메뉴:** 화면 표시 \> 밝기·주행화면

---

<!-- CARROT:SETTING:BEGIN ShowModelView -->
<a id="ShowModelView"></a>

## 주행화면 표시 모드(C4)

`ShowModelView`

주행 중 화면 밝기가 설정값 근처까지 낮아졌을 때 표시 방식 0: 카메라와 모델 표시 1: 카메라만 표시 2: 모델만 표시 3: 카메라와 모델 숨김

<!-- CARROT:AUTO:BEGIN ShowModelView -->
<!-- CARROT:AUTO:SOURCE facts="4f301e0699879a723e594f2e0edeabe4b0c816e5562bcdd5d0eb6fa6f408ab2d" semantic="d26368f707ba92997e6297acbb3e170d45ab8400aa18973add298ff964b310ff" review="current" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **종류:** 구간 선택
- **기본값:** `0`
- **범위:** `0` ~ `3`
- **변경 단위:** `1`
- **메뉴:** 화면 표시 \> 밝기·주행화면
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END ShowModelView -->

<!-- CARROT:MANUAL:BEGIN ShowModelView -->
<!-- CARROT:REVIEW reviewed-for="d26368f707ba92997e6297acbb3e170d45ab8400aa18973add298ff964b310ff" reviewed-at="2026-07-24T16:44:29+09:00" -->
<!-- CARROT:SECTION:BEGIN BEHAVIOR -->
### 동작

선택값에 따라 다음과 같이 동작합니다.

- `0` — 카메라와 모델 표시
- `1` — 카메라만 표시
- `2` — 모델만 표시
- `3` — 카메라와 모델 숨김
<!-- CARROT:SECTION:END BEHAVIOR -->

<!-- CARROT:SECTION:BEGIN USAGE -->
### 사용

주행 시작 후 화면 밝기가 안정된 상태에서 카메라·모델 가시성과 눈부심을 확인합니다.
<!-- CARROT:SECTION:END USAGE -->
<!-- CARROT:MANUAL:END ShowModelView -->

<!-- CARROT:SETTING:END ShowModelView -->

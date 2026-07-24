<!-- CARROT:GENERATED schema="1" locale="ko" group="SPEED_CURVE" param="ModelTurnSpeedFactor" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# 모델턴속도반영시간(0)x0.1sec

**메뉴:** 주행 제어 \> 속도·감속 \> 커브·턴

---

<!-- CARROT:SETTING:BEGIN ModelTurnSpeedFactor -->
<a id="ModelTurnSpeedFactor"></a>

## 모델턴속도반영시간(0)x0.1sec

`ModelTurnSpeedFactor`

클수록 모델의 미래속도가 반영됩니다.

<!-- CARROT:AUTO:BEGIN ModelTurnSpeedFactor -->
<!-- CARROT:AUTO:SOURCE facts="44b4394d653605819d48e62f5f27f35c2dfe912dd451b2062ce3ac4e527f7b8c" semantic="d71659e0483181560c8151ee3511ef6e7ec3022976683300e9537705f4caafeb" review="current" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **종류:** 숫자
- **기본값:** `0`
- **범위:** `0` ~ `80`
- **변경 단위:** `10`
- **메뉴:** 주행 제어 \> 속도·감속 \> 커브·턴
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END ModelTurnSpeedFactor -->

<!-- CARROT:MANUAL:BEGIN ModelTurnSpeedFactor -->
<!-- CARROT:REVIEW reviewed-for="d71659e0483181560c8151ee3511ef6e7ec3022976683300e9537705f4caafeb" reviewed-at="2026-07-24T16:44:29+09:00" -->
<!-- CARROT:SECTION:BEGIN BEHAVIOR -->
### 동작

클수록 모델의 미래속도가 반영됩니다.

- **값을 높이면:** 모델이 예측한 더 먼 미래의 속도를 반영합니다.
- **값을 낮추면:** 현재에 가까운 예측만 반영합니다.
<!-- CARROT:SECTION:END BEHAVIOR -->

<!-- CARROT:SECTION:BEGIN USAGE -->
### 사용

같은 커브와 경로 안내 조건에서 한 항목씩 조정하고, 진입 전 목표 속도와 커브 통과 속도를 비교합니다.
<!-- CARROT:SECTION:END USAGE -->

<!-- CARROT:SECTION:BEGIN REFERENCE -->
### 참고

[관련 사용자 가이드](https://github.com/ajouatom/openpilot/blob/carrot-wip/docs/user/ko/speed-deceleration.md)
<!-- CARROT:SECTION:END REFERENCE -->
<!-- CARROT:MANUAL:END ModelTurnSpeedFactor -->

<!-- CARROT:SETTING:END ModelTurnSpeedFactor -->

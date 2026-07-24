<!-- CARROT:GENERATED schema="1" locale="ko" group="CRUISE_GAP" param="TFollowDecelBoost" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# 감속TFollow부스트비율(50)

**메뉴:** 주행 제어 \> 크루즈·차간 \> 차간거리

---

<!-- CARROT:SETTING:BEGIN TFollowDecelBoost -->
<a id="TFollowDecelBoost"></a>

## 감속TFollow부스트비율(50)

`TFollowDecelBoost`

감속 중 TF 추가 확보 비율. 값이 클수록 감속 시 차간거리를 더 여유있게 유지합니다.

<!-- CARROT:AUTO:BEGIN TFollowDecelBoost -->
<!-- CARROT:AUTO:SOURCE facts="d3f58111523f1383a1cfcd064a65bb2b8157eb6a35b10aee77d4d9adcfd766ea" semantic="9493dd0ff4befe5e35ffc436bcbc535b10b46aca8cdbdf1fb36175790b4e10b7" review="current" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **종류:** 숫자
- **기본값:** `50%`
- **범위:** `0%` ~ `100%`
- **변경 단위:** `10`
- **표시 단위:** `%`
- **메뉴:** 주행 제어 \> 크루즈·차간 \> 차간거리
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END TFollowDecelBoost -->

<!-- CARROT:MANUAL:BEGIN TFollowDecelBoost -->
<!-- CARROT:REVIEW reviewed-for="9493dd0ff4befe5e35ffc436bcbc535b10b46aca8cdbdf1fb36175790b4e10b7" reviewed-at="2026-07-24T16:44:29+09:00" -->
<!-- CARROT:SECTION:BEGIN BEHAVIOR -->
### 동작

감속 중 TF 추가 확보 비율. 값이 클수록 감속 시 차간거리를 더 여유있게 유지합니다.

- **값을 높이면:** 감속 중 추가 시간 간격이 커집니다.
- **값을 낮추면:** 감속 중 추가 여유가 줄어듭니다.
<!-- CARROT:SECTION:END BEHAVIOR -->

<!-- CARROT:SECTION:BEGIN USAGE -->
### 사용

같은 속도와 선행차 조건에서 표시된 차간 단계와 실제 유지 간격을 비교합니다.
<!-- CARROT:SECTION:END USAGE -->

<!-- CARROT:SECTION:BEGIN REFERENCE -->
### 참고

[관련 사용자 가이드](https://github.com/ajouatom/openpilot/blob/carrot-wip/docs/user/ko/cruise-gap.md)
<!-- CARROT:SECTION:END REFERENCE -->
<!-- CARROT:MANUAL:END TFollowDecelBoost -->

<!-- CARROT:SETTING:END TFollowDecelBoost -->

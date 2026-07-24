<!-- CARROT:GENERATED schema="1" locale="ko" group="CRUISE_GAP" param="TFollowGap1" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# TF(1): 차량간격시간1x0.01s(110)

**메뉴:** 주행 제어 \> 크루즈·차간 \> 차간거리

---

<!-- CARROT:SETTING:BEGIN TFollowGap1 -->
<a id="TFollowGap1"></a>

## TF(1): 차량간격시간1x0.01s(110)

`TFollowGap1`

차간거리 1단계 차간 시간거리

<!-- CARROT:AUTO:BEGIN TFollowGap1 -->
<!-- CARROT:AUTO:SOURCE facts="f9751a5b28e5b30f9af3890899347b0037ce491ee1432b3fa928f9a1046acf99" semantic="f8c442a09fceb32c2e6b8015710a1a185c8357a349cf9eedab6d7036543243c1" review="current" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **종류:** 숫자
- **기본값:** `110`
- **범위:** `40` ~ `300`
- **변경 단위:** `5`
- **메뉴:** 주행 제어 \> 크루즈·차간 \> 차간거리
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END TFollowGap1 -->

<!-- CARROT:MANUAL:BEGIN TFollowGap1 -->
<!-- CARROT:REVIEW reviewed-for="f8c442a09fceb32c2e6b8015710a1a185c8357a349cf9eedab6d7036543243c1" reviewed-at="2026-07-24T16:44:29+09:00" -->
<!-- CARROT:SECTION:BEGIN BEHAVIOR -->
### 동작

차간거리 1단계 차간 시간거리.

- **값을 높이면:** 해당 차간 단계의 시간 간격이 길어집니다.
- **값을 낮추면:** 시간 간격이 짧아집니다.
<!-- CARROT:SECTION:END BEHAVIOR -->

<!-- CARROT:SECTION:BEGIN USAGE -->
### 사용

같은 속도와 선행차 조건에서 표시된 차간 단계와 실제 유지 간격을 비교합니다.
<!-- CARROT:SECTION:END USAGE -->

<!-- CARROT:SECTION:BEGIN REFERENCE -->
### 참고

[관련 사용자 가이드](https://github.com/ajouatom/openpilot/blob/carrot-wip/docs/user/ko/cruise-gap.md)
<!-- CARROT:SECTION:END REFERENCE -->
<!-- CARROT:MANUAL:END TFollowGap1 -->

<!-- CARROT:SETTING:END TFollowGap1 -->

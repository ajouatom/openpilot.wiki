<!-- CARROT:GENERATED schema="1" locale="ko" group="CRUISE_LEAD" param="RadarReactionFactor" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# Radar reaction factor (100)%

**메뉴:** 주행 제어 \> 크루즈·차간 \> 선행차 반응

---

<!-- CARROT:SETTING:BEGIN RadarReactionFactor -->
<a id="RadarReactionFactor"></a>

## Radar reaction factor (100)%

`RadarReactionFactor`

값이 낮을수록 선행차량에 대한 반응이 빠름.

<!-- CARROT:AUTO:BEGIN RadarReactionFactor -->
<!-- CARROT:AUTO:SOURCE facts="3a5c6e8fbd2886d4ed16af7df0165c31f40919bcb0fce6cb8f48f399e59d9f19" semantic="66c4d931bea9264885fc2d8e0898f57fdf0257d158430494c19c613b707466f7" review="current" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **종류:** 숫자
- **기본값:** `100%`
- **범위:** `0%` ~ `200%`
- **변경 단위:** `1`
- **표시 단위:** `%`
- **메뉴:** 주행 제어 \> 크루즈·차간 \> 선행차 반응
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END RadarReactionFactor -->

<!-- CARROT:MANUAL:BEGIN RadarReactionFactor -->
<!-- CARROT:REVIEW reviewed-for="66c4d931bea9264885fc2d8e0898f57fdf0257d158430494c19c613b707466f7" reviewed-at="2026-07-24T16:44:29+09:00" -->
<!-- CARROT:SECTION:BEGIN BEHAVIOR -->
### 동작

값이 낮을수록 선행차량에 대한 반응이 빠름.

- **값을 높이면:** 선행차 반응이 완만해집니다.
- **값을 낮추면:** 선행차 변화에 더 빠르게 반응합니다.
<!-- CARROT:SECTION:END BEHAVIOR -->

<!-- CARROT:SECTION:BEGIN USAGE -->
### 사용

선행차가 감속하거나 가속하는 동일 조건에서 반응 시작 시점과 승차감을 비교합니다.
<!-- CARROT:SECTION:END USAGE -->

<!-- CARROT:SECTION:BEGIN REFERENCE -->
### 참고

[관련 사용자 가이드](https://github.com/ajouatom/openpilot/blob/carrot-wip/docs/user/ko/cruise-gap.md)
<!-- CARROT:SECTION:END REFERENCE -->
<!-- CARROT:MANUAL:END RadarReactionFactor -->

<!-- CARROT:SETTING:END RadarReactionFactor -->

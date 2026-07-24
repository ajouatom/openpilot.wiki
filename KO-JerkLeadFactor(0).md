<!-- CARROT:GENERATED schema="1" locale="ko" group="CRUISE_LEAD" param="JLeadFactor3" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# JerkLeadFactor(0)

**메뉴:** 주행 제어 \> 크루즈·차간 \> 선행차 반응

---

<!-- CARROT:SETTING:BEGIN JLeadFactor3 -->
<a id="JLeadFactor3"></a>

## JerkLeadFactor(0)

`JLeadFactor3`

값이 클수록 전방차량의 가속도변화율에 민감하게 반응

<!-- CARROT:AUTO:BEGIN JLeadFactor3 -->
<!-- CARROT:AUTO:SOURCE facts="14e7931f7a54d28d18bfb8d35f5dfc7ae3d3bfc696bcb170d564fcf74412a7a0" semantic="d6ca8ecf22f471f3ee3bf31ac1f4bde19143eda8a40ac45e522e839c0fa4a847" review="current" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **종류:** 숫자
- **기본값:** `0`
- **범위:** `0` ~ `100`
- **변경 단위:** `10`
- **메뉴:** 주행 제어 \> 크루즈·차간 \> 선행차 반응
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END JLeadFactor3 -->

<!-- CARROT:MANUAL:BEGIN JLeadFactor3 -->
<!-- CARROT:REVIEW reviewed-for="d6ca8ecf22f471f3ee3bf31ac1f4bde19143eda8a40ac45e522e839c0fa4a847" reviewed-at="2026-07-24T16:44:29+09:00" -->
<!-- CARROT:SECTION:BEGIN BEHAVIOR -->
### 동작

값이 클수록 전방차량의 가속도변화율에 민감하게 반응.

- **값을 높이면:** 선행차 가속도 변화율에 더 민감하게 반응합니다.
- **값을 낮추면:** 변화율의 영향이 줄어듭니다.
<!-- CARROT:SECTION:END BEHAVIOR -->

<!-- CARROT:SECTION:BEGIN USAGE -->
### 사용

선행차가 감속하거나 가속하는 동일 조건에서 반응 시작 시점과 승차감을 비교합니다.
<!-- CARROT:SECTION:END USAGE -->

<!-- CARROT:SECTION:BEGIN REFERENCE -->
### 참고

[관련 사용자 가이드](https://github.com/ajouatom/openpilot/blob/carrot-wip/docs/user/ko/cruise-gap.md)
<!-- CARROT:SECTION:END REFERENCE -->
<!-- CARROT:MANUAL:END JLeadFactor3 -->

<!-- CARROT:SETTING:END JLeadFactor3 -->

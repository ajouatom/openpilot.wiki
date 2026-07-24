<!-- CARROT:GENERATED schema="1" locale="ko" group="CRUISE_GAP" param="DynamicTFollow" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# 동적 차간거리 설정(0)

**메뉴:** 주행 제어 \> 크루즈·차간 \> 차간거리

---

<!-- CARROT:SETTING:BEGIN DynamicTFollow -->
<a id="DynamicTFollow"></a>

## 동적 차간거리 설정(0)

`DynamicTFollow`

선행차의 움직임 변화에 따라 차간거리를 동적으로 조절

<!-- CARROT:AUTO:BEGIN DynamicTFollow -->
<!-- CARROT:AUTO:SOURCE facts="95b4f3799040200fe4491b7206b19a2a54101a56e5779f0cff0eafb17cd9d823" semantic="9d9e2e225dfd7417577412b278c01c28a450f80f03b8f6858402d1702b70581c" review="current" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **종류:** 숫자
- **기본값:** `0`
- **범위:** `0` ~ `100`
- **변경 단위:** `1`
- **메뉴:** 주행 제어 \> 크루즈·차간 \> 차간거리
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END DynamicTFollow -->

<!-- CARROT:MANUAL:BEGIN DynamicTFollow -->
<!-- CARROT:REVIEW reviewed-for="9d9e2e225dfd7417577412b278c01c28a450f80f03b8f6858402d1702b70581c" reviewed-at="2026-07-24T16:44:29+09:00" -->
<!-- CARROT:SECTION:BEGIN BEHAVIOR -->
### 동작

선행차의 움직임 변화에 따라 차간거리를 동적으로 조절.

- **값을 높이면:** 선행차 움직임에 따른 동적 차간 보정 비율이 커집니다.
- **값을 낮추면:** 동적 보정 비율이 줄어듭니다.
<!-- CARROT:SECTION:END BEHAVIOR -->

<!-- CARROT:SECTION:BEGIN USAGE -->
### 사용

같은 속도와 선행차 조건에서 표시된 차간 단계와 실제 유지 간격을 비교합니다.
<!-- CARROT:SECTION:END USAGE -->

<!-- CARROT:SECTION:BEGIN REFERENCE -->
### 참고

[관련 사용자 가이드](https://github.com/ajouatom/openpilot/blob/carrot-wip/docs/user/ko/cruise-gap.md)
<!-- CARROT:SECTION:END REFERENCE -->
<!-- CARROT:MANUAL:END DynamicTFollow -->

<!-- CARROT:SETTING:END DynamicTFollow -->

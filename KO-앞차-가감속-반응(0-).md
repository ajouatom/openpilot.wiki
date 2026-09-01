<!-- CARROT:GENERATED schema="1" locale="ko" group="CRUISE_GAP" param="DynamicTFollow" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# 앞차 가감속 반응(0%)

**메뉴:** 주행 제어 \> 크루즈·차간 \> 차간거리

---

<!-- CARROT:SETTING:BEGIN DynamicTFollow -->
<a id="DynamicTFollow"></a>

## 앞차 가감속 반응(0%)

`DynamicTFollow`

앞차가 감속할 때 목표 간격을 늘리고 가속할 때 줄여 움직임을 따라갑니다. 0%는 사용 안 함, 값이 클수록 민첩하지만 가감속이 거칠 수 있습니다.

<!-- CARROT:AUTO:BEGIN DynamicTFollow -->
<!-- CARROT:AUTO:SOURCE facts="911e89976037f974583ca51193870bf5aaa6c3dafe08d70ea8532ff4638b0845" semantic="68c671e1c641525273d20892ae9d9f2237c3e29e6be32eb834fa850ac25d5553" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **종류:** 숫자
- **기본값:** `0%`
- **범위:** `0%` ~ `100%`
- **변경 단위:** `1`
- **표시 단위:** `%`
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

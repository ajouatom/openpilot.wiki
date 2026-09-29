<!-- CARROT:GENERATED schema="1" locale="ko" group="CRUISE_LONGTUNE" param="LongTuningKiV" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# Long KiV(0)x0.01

**메뉴:** 주행 제어 \> 크루즈·차간 \> 가감속 튜닝

---

<!-- CARROT:SETTING:BEGIN LongTuningKiV -->
<a id="LongTuningKiV"></a>

## Long KiV(0)x0.01

`LongTuningKiV`

롱컨 적분게인(누적오차 보정)입니다. 현대·기아·제네시스는 안전상 Ki 0으로 고정되며 이 설정이 표시되거나 적용되지 않습니다.

<!-- CARROT:AUTO:BEGIN LongTuningKiV -->
<!-- CARROT:AUTO:SOURCE facts="556356a382590aa6f31d34e9b07f1f48bf6bcfe28364afc18fa512329dfe6cbc" semantic="b0182158ff5d544d89a7fc28c9fad7deef4f8c79948b1304b1c0614fb5561d05" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **종류:** 숫자
- **기본값:** `0`
- **범위:** `0` ~ `2000`
- **변경 단위:** `1`
- **메뉴:** 주행 제어 \> 크루즈·차간 \> 가감속 튜닝
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END LongTuningKiV -->

<!-- CARROT:MANUAL:BEGIN LongTuningKiV -->
<!-- CARROT:REVIEW reviewed-for="b31cd315b7002a8bc4a861e5b2804b821c7f09c24cd3172e109eca7e21703493" reviewed-at="2026-07-24T16:44:29+09:00" -->
<!-- CARROT:SECTION:BEGIN BEHAVIOR -->
### 동작

누적된 속도 오차를 보정하는 종방향 적분 계수입니다.

- **값을 높이면:** 해당 종방향 제어 항의 영향이 커집니다.
- **값을 낮추면:** 해당 항의 영향이 줄어듭니다.

Volkswagen MEB(ID.4 포함)는 Kp와 Ki가 각각 단일 지점이므로 저장된 Kp/Ki/Kf 설정이 적용됩니다. 업데이트는 기존 저장값을 초기화하지 않습니다.
<!-- CARROT:SECTION:END BEHAVIOR -->

<!-- CARROT:SECTION:BEGIN USAGE -->
### 사용

같은 목표 속도 변화에서 한 계수씩 작은 단계로 조정하고, 오버슈트·진동·반응 지연을 비교합니다.
<!-- CARROT:SECTION:END USAGE -->

<!-- CARROT:SECTION:BEGIN REFERENCE -->
### 참고

<!-- CARROT:NOTICE level="CAUTION" -->
> [!CAUTION]
> 잘못된 값은 조향 또는 가감속의 안정성과 승차감을 떨어뜨릴 수 있습니다. 한 항목씩 작은 단계로 조정하고 이상이 있으면 기본값으로 복구합니다.
<!-- CARROT:NOTICE:END -->

[관련 사용자 가이드](https://github.com/ajouatom/openpilot/blob/carrot-wip/docs/user/ko/cruise-gap.md)
<!-- CARROT:SECTION:END REFERENCE -->
<!-- CARROT:MANUAL:END LongTuningKiV -->

<!-- CARROT:SETTING:END LongTuningKiV -->

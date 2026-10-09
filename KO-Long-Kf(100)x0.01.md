<!-- CARROT:GENERATED schema="1" locale="ko" group="CRUISE_LONGTUNE" param="LongTuningKf" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# Long Kf(100)x0.01

**메뉴:** 주행 제어 \> 크루즈·차간 \> 가감속 튜닝

---

<!-- CARROT:SETTING:BEGIN LongTuningKf -->
<a id="LongTuningKf"></a>

## Long Kf(100)x0.01

`LongTuningKf`

목표 가속도를 가속과 감속 양쪽에 미리 반영하는 피드포워드입니다. 현대·기아·제네시스는 안전상 Kf 1.0으로 고정되며 이 설정이 표시되거나 적용되지 않습니다. 토요타·렉서스는 전용 제어기의 보정을 중복하지 않도록 공통 Kf=1으로 고정되며 이 설정을 숨기고 저장값을 적용하지 않습니다.

<!-- CARROT:AUTO:BEGIN LongTuningKf -->
<!-- CARROT:AUTO:SOURCE facts="c184bfa825993f4b7286896530c8f1ecec6c277206621a16bf7aa1d69c77aa76" semantic="0f0ca0199f0bc84e2f0e30c77214b0de27af0fa77ceca316981c6b449b9a8234" review="current" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **종류:** 숫자
- **기본값:** `100`
- **범위:** `0` ~ `200`
- **변경 단위:** `5`
- **메뉴:** 주행 제어 \> 크루즈·차간 \> 가감속 튜닝
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END LongTuningKf -->

<!-- CARROT:MANUAL:BEGIN LongTuningKf -->
<!-- CARROT:REVIEW reviewed-for="0f0ca0199f0bc84e2f0e30c77214b0de27af0fa77ceca316981c6b449b9a8234" reviewed-at="2026-10-09T18:00:00+09:00" -->
<!-- CARROT:SECTION:BEGIN BEHAVIOR -->
### 동작

예측 가감속 요청에 적용하는 종방향 피드포워드 계수입니다.

- **값을 높이면:** 해당 종방향 제어 항의 영향이 커집니다.
- **값을 낮추면:** 해당 항의 영향이 줄어듭니다.

Volkswagen MEB(ID.4 포함)는 Kp와 Ki가 각각 단일 지점이므로 저장된 Kp/Ki/Kf 설정이 적용됩니다. 업데이트는 기존 저장값을 초기화하지 않습니다.
현대·기아·제네시스는 공통 Kp/Ki/Kf를 1/0/1로 고정합니다. 토요타·렉서스는 전용 차량 제어기가 가속도 추종을 보정하므로 공통 게인을 0/0/1로 고정합니다. 두 브랜드 계열 모두 이 세 설정을 숨기고 저장값을 적용하지 않으며, 정차 제어와 가속도 제한은 유지합니다.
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
<!-- CARROT:MANUAL:END LongTuningKf -->

<!-- CARROT:SETTING:END LongTuningKf -->

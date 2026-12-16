<!-- CARROT:GENERATED schema="1" locale="ko" group="CRUISE_LONGTUNE" param="LongTuningKpV" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# Long KpV(100)x0.01

**메뉴:** 주행 제어 \> 크루즈·차간 \> 가감속 튜닝

---

<!-- CARROT:SETTING:BEGIN LongTuningKpV -->
<a id="LongTuningKpV"></a>

## Long KpV(100)x0.01

`LongTuningKpV`

속도 오차에 비례해 즉시 보정함. 현대·기아·제네시스는 1, 토요타·렉서스는 0으로 고정함. 레이 EV 콤마페달은 설정값 적용.

<!-- CARROT:AUTO:BEGIN LongTuningKpV -->
<!-- CARROT:AUTO:SOURCE facts="e63d8c7364bd26507d8ef611f14123c1f6aa209c4d051841b8b0aaedae69196f" semantic="2a76ec2dbb7a236ce14257c4d6d30e479f421c5f4d382b604c3a84e656cad09a" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **종류:** 숫자
- **기본값:** `100`
- **범위:** `0` ~ `200`
- **변경 단위:** `5`
- **메뉴:** 주행 제어 \> 크루즈·차간 \> 가감속 튜닝
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END LongTuningKpV -->

<!-- CARROT:MANUAL:BEGIN LongTuningKpV -->
<!-- CARROT:REVIEW reviewed-for="da83b19cd7c1eaed65e221d1571b66a8f33f00b0c83097c2f56007bccd5323c1" reviewed-at="2026-11-11T05:33:10.233645+00:00" -->
<!-- CARROT:SECTION:BEGIN BEHAVIOR -->
### 동작

목표 속도 오차에 즉시 반응하는 종방향 비례 계수입니다.

- **값을 높이면:** 해당 종방향 제어 항의 영향이 커집니다.
- **값을 낮추면:** 해당 항의 영향이 줄어듭니다.

Volkswagen MEB(ID.4 포함)는 Kp와 Ki가 각각 단일 지점이므로 저장된 Kp/Ki/Kf 설정이 적용됩니다. 업데이트는 기존 저장값을 초기화하지 않습니다.
레이 EV에서 콤마페달이 인식되고 당근 종방향 제어가 활성화되면 Long Kp·Ki·Kf가 표시되고 저장값이 속도 PID에 적용됩니다. 시작할 때 저장값을 읽고 동작 중에는 약 1초마다 갱신합니다.

그 밖의 현대·기아·제네시스 구성은 공통 Kp/Ki/Kf가 1/0/1로 고정됩니다. 토요타·렉서스는 차량 전용 제어기가 가속도 추종을 보정하므로 공통 게인이 0/0/1로 고정됩니다.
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
<!-- CARROT:MANUAL:END LongTuningKpV -->

<!-- CARROT:SETTING:END LongTuningKpV -->

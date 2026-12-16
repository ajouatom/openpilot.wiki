<!-- CARROT:GENERATED schema="1" locale="ko" group="STEER_LANEMODE" param="UseLaneLineSpeed" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# 레인모드: 속도(0)

**메뉴:** 주행 제어 \> 차량 조향 \> 레인모드

---

<!-- CARROT:SETTING:BEGIN UseLaneLineSpeed -->
<a id="UseLaneLineSpeed"></a>

## 레인모드: 속도(0)

`UseLaneLineSpeed`

설정속도 이상에서 레인 모드를 사용함. 모델의 예측 속도가 크게 떨어지면 일시적으로 레인리스로 전환함.

<!-- CARROT:AUTO:BEGIN UseLaneLineSpeed -->
<!-- CARROT:AUTO:SOURCE facts="81c52c05da35f922cd39a989f7b6026fb34e0862d861368f4f8e26c971492c8a" semantic="49badd7f3ba6a4f227590679d1f016ad4091854dd92900c6c5cf71983ae053d4" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **종류:** 숫자
- **기본값:** `0km/h / mph (IsMetric)`
- **범위:** `0km/h / mph (IsMetric)` ~ `200km/h / mph (IsMetric)`
- **변경 단위:** `1`
- **표시 단위:** `km/h / mph (IsMetric)`
- **메뉴:** 주행 제어 \> 차량 조향 \> 레인모드
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END UseLaneLineSpeed -->

<!-- CARROT:MANUAL:BEGIN UseLaneLineSpeed -->
<!-- CARROT:REVIEW reviewed-for="c1d3fcc94fb373792b7f1ad242cc5c4b529b009b519117e53d940ac4ecd75043" reviewed-at="2026-07-24T16:44:29+09:00" -->
<!-- CARROT:SECTION:BEGIN BEHAVIOR -->
### 동작

설정 속도 이상일 때 레인모드로 전환합니다.

- **값을 높이면:** 적용되는 속도 또는 속도 기준이 높아집니다.
- **값을 낮추면:** 속도 또는 속도 기준이 낮아집니다.
<!-- CARROT:SECTION:END BEHAVIOR -->

<!-- CARROT:SECTION:BEGIN USAGE -->
### 사용

같은 차선과 커브를 반복 주행하며 한 항목씩 조정하고, 경로 추종·조향 속도·부드러움을 함께 비교합니다.
<!-- CARROT:SECTION:END USAGE -->

<!-- CARROT:SECTION:BEGIN REFERENCE -->
### 참고

<!-- CARROT:NOTICE level="NOTE" -->
> [!NOTE]
> `0`이면 속도 기준 자동 전환을 사용하지 않습니다. 버튼으로 선택한 레인모드 상태는 별도로 유지될 수 있습니다.
<!-- CARROT:NOTICE:END -->

이 항목은 기기의 미터법 선택에 따라 km/h 또는 mph로 해석합니다. 웹에서도 같은 단위로 표시·입력하며 기존 저장값과 프로필 숫자는 바꾸지 않습니다.
<!-- CARROT:SECTION:END REFERENCE -->
<!-- CARROT:MANUAL:END UseLaneLineSpeed -->

<!-- CARROT:SETTING:END UseLaneLineSpeed -->

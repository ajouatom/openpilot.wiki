<!-- CARROT:GENERATED schema="1" locale="ko" group="STEER_FEEL" param="SteerHandoverMode" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# 조향 복구 모드 (시험)

**메뉴:** 주행 제어 \> 차량 조향 \> 조향감

---

<!-- CARROT:SETTING:BEGIN SteerHandoverMode -->
<a id="SteerHandoverMode"></a>

## 조향 복구 모드 (시험)

`SteerHandoverMode`

현대·기아·제네시스 조향각 제어 차량 전용. 0: 기존 방식(기본), 1: 조향 오차와 운전자 힘의 추세에 따른 제한적 복구, 2: 힘의 급격한 해제를 확인한 뒤 빠른 복구, 3: 1+2 조합. 3은 급해제 확인 시 2를 우선하며 증가량을 더하지 않습니다. 1은 힘이 강할수록 복구 상한을 낮추고 반대 힘·힘 증가·오차 확대·무응답 시 추가 복구를 거둡니다. 2는 짧은 저토크 유지 확인과 작은 조향 오차가 필요하며 한 번에 최대 제어로 전환하지 않습니다. 손 접촉 해제를 감지하거나 인계 의사를 확정하는 기능은 아닙니다. 약 0.5초 주기로 변경 적용하며 전환 시 실험 이력을 초기화합니다. 실제 차량 조향감은 미검증입니다. 정차 후 설정하고 통제된 시험 환경에서만 비교하세요.

<!-- CARROT:AUTO:BEGIN SteerHandoverMode -->
<!-- CARROT:AUTO:SOURCE facts="d4e6b5dce8d812e8a5e3bc80f196726cb81ca5ba3a6f44e82279ab8ab1d0443f" semantic="e240177f3742048a45b0e9010cb5bdb3532a98bd022bbc06ebe629a724632b63" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **종류:** 구간 선택
- **기본값:** 0: 기존 방식 (`0`)
- **범위:** 0: 기존 방식 (`0`) ~ 3: 1+2 조합 (`3`)
- **변경 단위:** `1`
- **선택지:** `0` 0: 기존 방식, `1` 1: 수렴 기반 복구, `2` 2: 급해제 빠른 복구, `3` 3: 1+2 조합
- **메뉴:** 주행 제어 \> 차량 조향 \> 조향감
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END SteerHandoverMode -->

<!-- CARROT:MANUAL:BEGIN SteerHandoverMode -->
<!-- CARROT:REVIEW reviewed-for="" -->
<!-- CARROT:MANUAL:END SteerHandoverMode -->

<!-- CARROT:SETTING:END SteerHandoverMode -->

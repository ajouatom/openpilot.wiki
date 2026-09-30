<!-- CARROT:GENERATED schema="1" locale="ko" group="STEER_FEEL" param="SteerHandoverMode" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# 조향 복구 모드 (시험)

**메뉴:** 주행 제어 \> 차량 조향 \> 조향감

---

<!-- CARROT:SETTING:BEGIN SteerHandoverMode -->
<a id="SteerHandoverMode"></a>

## 조향 복구 모드 (시험)

`SteerHandoverMode`

운전자 개입 후 조향 토크의 복구 방식을 선택합니다. 0 · 기존 방식 (기본값) 1 · 조향 오차와 운전자 힘이 수렴하면 제한적으로 복구 2 · 급해제 후 오차가 작으면 빠르게, 크면 완만하게 복구 3 · 1번과 2번을 함께 사용 다시 강하게 개입하면 빠르게 양보합니다. 목표 조향각은 바꾸지 않습니다. 현대·기아·제네시스 조향각 제어 차량 전용이며, 변경은 약 0.5초 내 반영됩니다. 실차 조향감은 미검증입니다. 정차 후 설정하고 통제된 환경에서 시험하세요.

<!-- CARROT:AUTO:BEGIN SteerHandoverMode -->
<!-- CARROT:AUTO:SOURCE facts="6006cd36f4d091be72cfdb8983f360ec554dec1e3b3e264f13ac3367fcfb0421" semantic="0d1c575b6bc61834a13dfde8989c6c13b44c21d04c794d23fb38cb5dce700f2c" review="needs_review" -->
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

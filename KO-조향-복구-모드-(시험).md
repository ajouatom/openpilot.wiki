<!-- CARROT:GENERATED schema="1" locale="ko" group="STEER_FEEL" param="SteerHandoverMode" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# 조향 복구 모드 (시험)

**메뉴:** 주행 제어 \> 차량 조향 \> 조향감

---

<!-- CARROT:SETTING:BEGIN SteerHandoverMode -->
<a id="SteerHandoverMode"></a>

## 조향 복구 모드 (시험)

`SteerHandoverMode`

현대·기아·제네시스 조향각 제어 차량 전용. 0: 기존 방식(기본), 1: 조향 오차와 운전자 힘의 크기·수렴 추세에 따른 제한적 복구, 2: 급격한 힘 감소를 감지해 제한적으로 복구를 시작하고 낮은 힘 유지가 확인되면 오차가 작을수록 빠르게 토크 상한을 복구, 3: 1+2 조합. 1은 작은 오차 흔들림을 허용하고 수렴이 불명확하면 상승을 멈추거나 완만하게 줄입니다. 2는 큰 오차만으로 복구를 차단하지 않으며 목표각은 바꾸지 않습니다. 다시 강하게 개입하면 빠르게 양보하고, 3은 급해제 복구를 우선하며 증가량을 더하지 않습니다. 손 접촉 해제나 인계 의사를 확정하지 못합니다. 약 0.5초 주기로 변경 적용하며 전환 시 실험 이력을 초기화합니다. 실제 차량 조향감은 미검증입니다. 정차 후 설정하고 통제된 시험 환경에서만 비교하세요.

<!-- CARROT:AUTO:BEGIN SteerHandoverMode -->
<!-- CARROT:AUTO:SOURCE facts="10b63eafcd15c4353a1ef76462703e4df5a1ceadea9eb432d80cfd6bb72d9bed" semantic="4ac7a32dc104bbeb915ecbb955f39b3fe889188852918bdb82a025bf53ea9cd9" review="needs_review" -->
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

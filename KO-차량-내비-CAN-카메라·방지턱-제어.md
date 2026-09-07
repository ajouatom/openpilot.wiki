<!-- CARROT:GENERATED schema="1" locale="ko" group="SPEED_CAMERA" param="VehicleNaviCanControl" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# 차량 내비 CAN 카메라·방지턱 제어

**메뉴:** 주행 제어 \> 속도·감속 \> 과속카메라

---

<!-- CARROT:SETTING:BEGIN VehicleNaviCanControl -->
<a id="VehicleNaviCanControl"></a>

## 차량 내비 CAN 카메라·방지턱 제어

`VehicleNaviCanControl`

차량 순정 내비 CAN의 카메라·방지턱 실제 거리를 자동 감속에 사용합니다. PV5는 구간단속 알림 이후 제한속도를 유지하고 내비 단속 상태 종료·이탈 또는 신호 유실 시 해제합니다. 평균속도·남은거리 계산은 지원하지 않으며, 재시작·신호 유실·설정 재활성화 후에는 새 구간 알림이 필요합니다. 실험 기능이므로 검증된 차량에서만 사용하세요.

<!-- CARROT:AUTO:BEGIN VehicleNaviCanControl -->
<!-- CARROT:AUTO:SOURCE facts="f9dab9d7fb7f5833a6848c087b781c295888a980412d5351d613f0dbce169250" semantic="db6c3238d27ed493c4b75c79fbe96076d641e8844cdfa5fee55d4c327996b244" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **종류:** 토글
- **기본값:** `0`
- **범위:** `0` ~ `1`
- **메뉴:** 주행 제어 \> 속도·감속 \> 과속카메라
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END VehicleNaviCanControl -->

<!-- CARROT:MANUAL:BEGIN VehicleNaviCanControl -->
<!-- CARROT:REVIEW reviewed-for="" -->
<!-- CARROT:MANUAL:END VehicleNaviCanControl -->

<!-- CARROT:SETTING:END VehicleNaviCanControl -->

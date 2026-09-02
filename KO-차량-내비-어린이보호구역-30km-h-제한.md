<!-- CARROT:GENERATED schema="1" locale="ko" group="SPEED_CAMERA" param="VehicleNaviSchoolZoneControl" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# 차량 내비 어린이보호구역 30km/h 제한

**메뉴:** 주행 제어 \> 속도·감속 \> 과속카메라

---

<!-- CARROT:SETTING:BEGIN VehicleNaviSchoolZoneControl -->
<a id="VehicleNaviSchoolZoneControl"></a>

## 차량 내비 어린이보호구역 30km/h 제한

`VehicleNaviSchoolZoneControl`

차량 순정 내비 CAN에서 확인된 30km/h 제한구역 진입 신호를 받으면 제한구역을 벗어날 때까지 목표 속도를 30km/h 이하로 제한합니다. 일반 30km/h 제한구역에도 적용될 수 있는 실험 기능이며 PV5에서는 아직 동작하지 않습니다.

<!-- CARROT:AUTO:BEGIN VehicleNaviSchoolZoneControl -->
<!-- CARROT:AUTO:SOURCE facts="70a106f20f4e61728490dfc0023b83d5e47783df8a7d01e5111a88d73eb6969e" semantic="4678ac3c62ca1568a1fe250959257b72c685363b3e39dc25d19ed01902272dec" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **종류:** 토글
- **기본값:** `0`
- **범위:** `0` ~ `1`
- **메뉴:** 주행 제어 \> 속도·감속 \> 과속카메라
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END VehicleNaviSchoolZoneControl -->

<!-- CARROT:MANUAL:BEGIN VehicleNaviSchoolZoneControl -->
<!-- CARROT:REVIEW reviewed-for="" -->
<!-- CARROT:MANUAL:END VehicleNaviSchoolZoneControl -->

<!-- CARROT:SETTING:END VehicleNaviSchoolZoneControl -->

<!-- CARROT:GENERATED schema="1" locale="ko" group="SPEED_CAMERA" param="VehicleNaviCanControl" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# 차량 내비 CAN 카메라·방지턱 제어

**메뉴:** 주행 제어 \> 속도·감속 \> 과속카메라

---

<!-- CARROT:SETTING:BEGIN VehicleNaviCanControl -->
<a id="VehicleNaviCanControl"></a>

## 차량 내비 CAN 카메라·방지턱 제어

`VehicleNaviCanControl`

차량 순정 내비게이션의 CAN 데이터에서 과속카메라와 과속방지턱의 실제 거리를 읽어 자동 감속에 사용합니다. PV5에서는 일반 과속카메라와 방지턱만 지원하며 구간단속은 아직 지원하지 않습니다. 지원하지 않는 차량에서는 동작하지 않습니다. 실험 기능이므로 검증된 차량에서만 사용하세요.

<!-- CARROT:AUTO:BEGIN VehicleNaviCanControl -->
<!-- CARROT:AUTO:SOURCE facts="652dc0c0c4807b096a95e776af579a75a175d89748294af8c31e90ae31de4d19" semantic="716c2506fed55250084f5bfdf8181718c9c812faa3a7d1aa94bf14b09eae1619" review="needs_review" -->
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

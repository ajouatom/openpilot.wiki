<!-- CARROT:GENERATED schema="1" locale="ko" group="SPEED_CAMERA" param="VehicleNaviCanControl" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# 차량 내비 CAN 카메라·방지턱 제어

**메뉴:** 주행 제어 \> 속도·감속 \> 과속카메라

---

<!-- CARROT:SETTING:BEGIN VehicleNaviCanControl -->
<a id="VehicleNaviCanControl"></a>

## 차량 내비 CAN 카메라·방지턱 제어

`VehicleNaviCanControl`

차량 순정 내비게이션의 CAN 데이터에서 과속카메라와 과속방지턱의 실제 거리를 읽어 자동 감속에 사용합니다. 지원하지 않는 차량에서는 동작하지 않습니다. 실험 기능이므로 검증된 차량에서만 사용하세요.

<!-- CARROT:AUTO:BEGIN VehicleNaviCanControl -->
<!-- CARROT:AUTO:SOURCE facts="34d7b758afa2d1cf776e5f95257c2fd85bcf38ae6e5ed51437a8a11344b5632a" semantic="2de01606d67ad7580eea9ae4e792ce89e8a28481fc5df578a4aa5974281f64c0" review="needs_review" -->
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

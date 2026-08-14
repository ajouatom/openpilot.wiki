<!-- CARROT:GENERATED schema="1" locale="ko" group="SPEED_CAMERA" param="VehicleSpeedCameraDistanceTime" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# 차량 과속카메라 가상거리 시간(6.0초)

**메뉴:** 주행 제어 \> 속도·감속 \> 과속카메라

---

<!-- CARROT:SETTING:BEGIN VehicleSpeedCameraDistanceTime -->
<a id="VehicleSpeedCameraDistanceTime"></a>

## 차량 과속카메라 가상거리 시간(6.0초)

`VehicleSpeedCameraDistanceTime`

차량이 과속카메라 거리 없이 단속속도만 보낼 때 가상 감속거리를 만듭니다. 저장값은 0.1초 단위이며 60은 6.0초, 62는 6.2초입니다. 가상거리(m) = 단속속도(km/h) × 설정시간(초)으로 계산하므로 50 km/h에서 62는 310 m입니다. 변경값은 주행 중 약 1초 이내에 적용됩니다.

<!-- CARROT:AUTO:BEGIN VehicleSpeedCameraDistanceTime -->
<!-- CARROT:AUTO:SOURCE facts="e125a06892fc50ef47c38f7a9f744c2b11ef0c4c3245e2729a7946a320c4711c" semantic="6d25fef66a5d786f4697f112cab4f722e4f23b477903196b47011b5f83c14889" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **종류:** 숫자
- **기본값:** `60`
- **범위:** `10` ~ `200`
- **변경 단위:** `1`
- **메뉴:** 주행 제어 \> 속도·감속 \> 과속카메라
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END VehicleSpeedCameraDistanceTime -->

<!-- CARROT:MANUAL:BEGIN VehicleSpeedCameraDistanceTime -->
<!-- CARROT:REVIEW reviewed-for="" -->
<!-- CARROT:MANUAL:END VehicleSpeedCameraDistanceTime -->

<!-- CARROT:SETTING:END VehicleSpeedCameraDistanceTime -->

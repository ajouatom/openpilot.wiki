<!-- CARROT:GENERATED schema="1" locale="ko" group="SPEED_CAMERA" param="VehicleSpeedCameraDistanceTime" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# 차량 과속카메라 가상거리 시간(6.0초)

**메뉴:** 주행 제어 \> 속도·감속 \> 과속카메라

---

<!-- CARROT:SETTING:BEGIN VehicleSpeedCameraDistanceTime -->
<a id="VehicleSpeedCameraDistanceTime"></a>

## 차량 과속카메라 가상거리 시간(6.0초)

`VehicleSpeedCameraDistanceTime`

외부 내비가 연결되지 않았을 때만 적용합니다. 외부 내비 연결 중에는 안내 항목이 없어도 순정 내비를 사용하지 않습니다. 차량이 과속카메라 거리 없이 단속속도만 보낼 때 가상 감속거리를 만듭니다. 저장값은 0.1초 단위이며 60은 6.0초, 62는 6.2초입니다. 가상거리(m) = 단속속도(km/h) × 설정시간(초)으로 계산하므로 50 km/h에서 62는 310 m입니다. 설정값이 작을수록 가상거리가 짧아져 감속을 더 일찍 또는 더 강하게 시작할 수 있습니다. 변경값은 주행 중 약 1초 이내에 적용됩니다.

<!-- CARROT:AUTO:BEGIN VehicleSpeedCameraDistanceTime -->
<!-- CARROT:AUTO:SOURCE facts="319214b994d3418f37bb57d847fa71220994f97011420d8f780c6f7ef347e1a7" semantic="1d51c0c1d500f3dc5cdd944e62e4cedb28b420258382883f5bb31e5e83d93121" review="needs_review" -->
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

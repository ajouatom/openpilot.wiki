<!-- CARROT:GENERATED schema="1" locale="ko" group="SPEED_CAMERA" param="VehicleSpeedCameraDistanceFactor" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# 차량 과속카메라 가상거리 배수(6)

**메뉴:** 주행 제어 \> 속도·감속 \> 과속카메라

---

<!-- CARROT:SETTING:BEGIN VehicleSpeedCameraDistanceFactor -->
<a id="VehicleSpeedCameraDistanceFactor"></a>

## 차량 과속카메라 가상거리 배수(6)

`VehicleSpeedCameraDistanceFactor`

차량이 과속카메라 거리 없이 단속속도만 보낼 때 가상 감속거리를 만듭니다. 가상거리(m) = 단속속도(km/h) × 설정값입니다. 예를 들어 50 km/h에서 6은 300 m입니다. 변경 후 차량을 재시동하거나 기기를 재부팅해야 적용됩니다.

<!-- CARROT:AUTO:BEGIN VehicleSpeedCameraDistanceFactor -->
<!-- CARROT:AUTO:SOURCE facts="9a048f31cd6cd8ba02e5102aaadfc9ece6bd7795bd6e0be4cce8e41ce16aeb57" semantic="cd5de85167a777b7ddd6fdd92c3c3a1be40f81b5b74a4de2fbf0c18d7c78e8e6" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **종류:** 숫자
- **기본값:** `6`
- **범위:** `1` ~ `20`
- **변경 단위:** `1`
- **메뉴:** 주행 제어 \> 속도·감속 \> 과속카메라
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END VehicleSpeedCameraDistanceFactor -->

<!-- CARROT:MANUAL:BEGIN VehicleSpeedCameraDistanceFactor -->
<!-- CARROT:REVIEW reviewed-for="" -->
<!-- CARROT:MANUAL:END VehicleSpeedCameraDistanceFactor -->

<!-- CARROT:SETTING:END VehicleSpeedCameraDistanceFactor -->

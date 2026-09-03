<!-- CARROT:GENERATED schema="1" locale="ko" group="SPEED_CAMERA" param="VehicleSpeedCameraControlMode" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# 차량 수신 과속카메라 감속(항상 적용)

**메뉴:** 주행 제어 \> 속도·감속 \> 과속카메라

---

<!-- CARROT:SETTING:BEGIN VehicleSpeedCameraControlMode -->
<a id="VehicleSpeedCameraControlMode"></a>

## 차량 수신 과속카메라 감속(항상 적용)

`VehicleSpeedCameraControlMode`

차량 CAN에서 수신한 과속카메라 단속속도를 자동 감속에 적용하는 방식을 선택합니다. Carrot Navi에서 수신하는 과속카메라 정보에는 영향을 주지 않습니다. 0: 사용 안 함 1: 가속페달과 관계없이 항상 적용 2: 차량 수신 카메라 감속이 시작된 뒤 새로 가속페달을 밟으면 현재 이벤트를 무시하는 것으로 보고, 감속구간에서 가속으로 도달한 최고속도를 감속 하한으로 유지 3: 가속페달을 밟는 동안 차량 수신 과속카메라 감속 해제

<!-- CARROT:AUTO:BEGIN VehicleSpeedCameraControlMode -->
<!-- CARROT:AUTO:SOURCE facts="e7deb8783bed6eb3bcd40763fb18850b138c9d91ced1a7c055cdac74c37a68af" semantic="5b82748ada45dc4b63170508f29f593dcfb871273e16864af77fc60bff51491c" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **종류:** 선택
- **기본값:** 항상 적용 (`1`)
- **범위:** 사용 안 함 (`0`) ~ 가속페달 입력 중 해제 (`3`)
- **변경 단위:** `1`
- **선택지:** `0` 사용 안 함, `1` 항상 적용, `2` 가속페달 감속 무시, `3` 가속페달 입력 중 해제
- **메뉴:** 주행 제어 \> 속도·감속 \> 과속카메라
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END VehicleSpeedCameraControlMode -->

<!-- CARROT:MANUAL:BEGIN VehicleSpeedCameraControlMode -->
<!-- CARROT:REVIEW reviewed-for="" -->
<!-- CARROT:MANUAL:END VehicleSpeedCameraControlMode -->

<!-- CARROT:SETTING:END VehicleSpeedCameraControlMode -->

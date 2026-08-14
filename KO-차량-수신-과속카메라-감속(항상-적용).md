<!-- CARROT:GENERATED schema="1" locale="ko" group="SPEED_CAMERA" param="VehicleSpeedCameraControlMode" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# 차량 수신 과속카메라 감속(항상 적용)

**메뉴:** 주행 제어 \> 속도·감속 \> 과속카메라

---

<!-- CARROT:SETTING:BEGIN VehicleSpeedCameraControlMode -->
<a id="VehicleSpeedCameraControlMode"></a>

## 차량 수신 과속카메라 감속(항상 적용)

`VehicleSpeedCameraControlMode`

차량 CAN에서 수신한 과속카메라 단속속도를 자동 감속에 적용하는 방식을 선택합니다. Carrot Navi에서 수신하는 과속카메라 정보에는 영향을 주지 않습니다. 0: 사용 안 함 1: 가속페달과 관계없이 항상 적용 2: 가속페달을 밟아 도달한 속도를 감속 목표의 하한으로 유지 3: 가속페달을 밟는 동안 차량 수신 과속카메라 감속 해제

<!-- CARROT:AUTO:BEGIN VehicleSpeedCameraControlMode -->
<!-- CARROT:AUTO:SOURCE facts="59dd8a15c21f63b29b295f4615e057d7405bcb1b99be2cbba3411b3968f96dc5" semantic="cd3d756ab59ef65e998f3d9e6872744dbf40126e1021f7062926763fac41997d" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **종류:** 선택
- **기본값:** 항상 적용 (`1`)
- **범위:** 사용 안 함 (`0`) ~ 가속페달 입력 중 해제 (`3`)
- **변경 단위:** `1`
- **선택지:** `0` 사용 안 함, `1` 항상 적용, `2` 가속페달 속도 하한, `3` 가속페달 입력 중 해제
- **메뉴:** 주행 제어 \> 속도·감속 \> 과속카메라
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END VehicleSpeedCameraControlMode -->

<!-- CARROT:MANUAL:BEGIN VehicleSpeedCameraControlMode -->
<!-- CARROT:REVIEW reviewed-for="" -->
<!-- CARROT:MANUAL:END VehicleSpeedCameraControlMode -->

<!-- CARROT:SETTING:END VehicleSpeedCameraControlMode -->

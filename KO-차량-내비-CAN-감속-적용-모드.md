<!-- CARROT:GENERATED schema="1" locale="ko" group="SPEED_CAMERA" param="VehicleNaviCanControl" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# 차량 내비 CAN 감속 적용 모드

**메뉴:** 주행 제어 \> 속도·감속 \> 과속카메라

---

<!-- CARROT:SETTING:BEGIN VehicleNaviCanControl -->
<a id="VehicleNaviCanControl"></a>

## 차량 내비 CAN 감속 적용 모드

`VehicleNaviCanControl`

차량 순정 내비 CAN의 카메라·방지턱 실제 거리를 자동 감속에 사용하는 범위를 선택합니다. 경로 일치는 vNAVI의 현재 계산 경로와 미래 이벤트 경로가 같다는 뜻입니다. 0: 사용 안 함 1: 카메라·방지턱 항상 적용 2: 카메라는 항상, 방지턱은 경로 일치 시 적용 3: 카메라·방지턱 모두 경로 일치 시 적용 경로 정보가 2초 넘게 갱신되지 않으면 경로 없음으로 처리합니다. 차량이 현재 카메라 상태를 직접 확인한 감속은 VehicleSpeedCameraControlMode가 별도로 제어합니다. PV5의 직접 확인된 구간단속 상태는 1~3에서 유지됩니다. 실험 기능이므로 검증된 차량에서만 사용하세요.

<!-- CARROT:AUTO:BEGIN VehicleNaviCanControl -->
<!-- CARROT:AUTO:SOURCE facts="587e904aa8d27827697fbfdf3417310a9f100198b4f782f19ceb8509da5bf6ba" semantic="addc9ace68200a7f60bdeff990fecb73763f340bfa3d30e17062a53898bad2b9" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **종류:** 선택
- **기본값:** 사용 안 함 (`0`)
- **범위:** 사용 안 함 (`0`) ~ 카메라·방지턱 경로 (`3`)
- **변경 단위:** `1`
- **선택지:** `0` 사용 안 함, `1` 카메라·방지턱 항상, `2` 카메라 항상·방지턱 경로, `3` 카메라·방지턱 경로
- **메뉴:** 주행 제어 \> 속도·감속 \> 과속카메라
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END VehicleNaviCanControl -->

<!-- CARROT:MANUAL:BEGIN VehicleNaviCanControl -->
<!-- CARROT:REVIEW reviewed-for="" -->
<!-- CARROT:MANUAL:END VehicleNaviCanControl -->

<!-- CARROT:SETTING:END VehicleNaviCanControl -->

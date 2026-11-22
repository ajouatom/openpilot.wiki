<!-- CARROT:GENERATED schema="1" locale="ko" group="STEER_LANECHANGE" param="AutoTurnControlRightLaneChange" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# 우회전 전 자동 차선변경 거리(m)

**메뉴:** 주행 제어 \> 차량 조향 \> 차로 변경 (자동 턴)

---

<!-- CARROT:SETTING:BEGIN AutoTurnControlRightLaneChange -->
<a id="AutoTurnControlRightLaneChange"></a>

## 우회전 전 자동 차선변경 거리(m)

`AutoTurnControlRightLaneChange`

0m는 끄기이며 설정한 거리 안에서 조건을 확인합니다. 250m는 기존 동작과 같고 300~400m도 선택할 수 있습니다. 기존 켜짐 설정은 최초 재시작 시 250m로 전환합니다. 기존 ATC에 추가되는 기능입니다. ATC 1·2번에서 10km/h 이상이며 TBT 우회전·우측 분기까지 설정 거리 이내일 때 실제 턴 시작 전까지 우측 깜박이를 요청합니다. protocol-matched USB2CAN, BLE or Panda/SPAS 구성, AutoBlinkerControl=2, LaneChangeNeedTorque=0이 필요합니다. 후방은 유효한 차량 BSD 경고만 확인하며 코너 거리는 사용하지 않습니다. 우측 차선 전방 차량은 현재 거리와 상대속도로 예측한 3초 뒤 거리가 모두 5m 이상이어야 합니다. 전방 레이더 오류·수신 지연 시 시작하지 않습니다. 요청 전 조향은 조건 확인을 다시 시작하며, 요청 후 운전자 조향·수동 개입은 취소합니다. 10~30km/h에서 시작한 신호는 끝날 때까지 표시 전용으로 유지합니다. 30km/h 이상에서 시작한 신호만 기존 차선변경 흐름으로 연결합니다. 우측 차선부터 로드에지까지 2.5m 이상 여유가 필요합니다.

<!-- CARROT:AUTO:BEGIN AutoTurnControlRightLaneChange -->
<!-- CARROT:AUTO:SOURCE facts="cfee56e61b6db50720aadcb39f0b7a1ca02112a7afc3074f9be968ab724fa5d1" semantic="7eb68aa23e6c576d77c96daa5b8748f9c5b81963f9e52932d2d46477cb987df5" review="current" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **종류:** 숫자
- **기본값:** `0`
- **범위:** `0` ~ `500`
- **변경 단위:** `50`
- **메뉴:** 주행 제어 \> 차량 조향 \> 차로 변경 (자동 턴)
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END AutoTurnControlRightLaneChange -->

<!-- CARROT:MANUAL:BEGIN AutoTurnControlRightLaneChange -->
<!-- CARROT:REVIEW reviewed-for="c7837f43c48a0b5200b4346241f2335323cffcce3eff5cbf9e02db29380b7032" reviewed-at="2026-11-22T05:36:23.202745+00:00" -->
<!-- CARROT:SECTION:BEGIN BEHAVIOR -->
### 동작

0m는 추가 기능을 끕니다. 값을 높이면 우회전·우측 분기 전에 더 먼 거리부터 조건을 확인합니다. 최신 내비게이션이 고속도로·자동차전용도로로 명확히 확인한 경우 설정 거리를 사용하고, 일반도로·도로 종류 미확인·정보 만료 시에는 설정값과 500m 중 작은 값을 사용합니다.

10km/h 이상에서 우측 차선·도로 경계, 유효한 BSD와 현재 및 3초 후 예상 전방 간격을 확인합니다. 30km/h 미만에서 시작한 깜박이는 끝날 때까지 표시 전용입니다. 30km/h 이상에서 조건을 통과한 ATC 요청은 네이티브 Kick에서도 실제 깜박이 피드백으로 기존 차선변경 판단에 들어갑니다. 표시 전용 신호와 취소 후 잔여 점멸은 자동 조향을 시작시키지 않습니다.
<!-- CARROT:SECTION:END BEHAVIOR -->

<!-- CARROT:SECTION:BEGIN USAGE -->
### 사용

일반도로 500m·고속도로 2000m 동작을 원하면 2000m를 선택합니다. 기존 저장값은 유지되므로 400m 설정은 두 도로 모두 400m입니다. 기존 켜짐 값은 재시작 시 250m로 이전됩니다.
<!-- CARROT:SECTION:END USAGE -->

<!-- CARROT:SECTION:BEGIN REFERENCE -->
### 참고

차선 수만으로 고속도로를 추정하지 않습니다. 차선변경 시작 대기는 기존 4초이며, 운전자 개입이나 전방 간격·BSD 등 조건이 나빠지면 대기를 취소하므로 최소 점멸 횟수를 보장하지 않습니다. AutoBlinkerControl=2, LaneChangeNeedTorque=0 및 정상 수신이 확인된 USB2CAN·BLE·Panda/SPAS 구성이 필요합니다.
<!-- CARROT:SECTION:END REFERENCE -->
<!-- CARROT:MANUAL:END AutoTurnControlRightLaneChange -->

<!-- CARROT:SETTING:END AutoTurnControlRightLaneChange -->

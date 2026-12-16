<!-- CARROT:GENERATED schema="1" locale="ko" group="ATC_GENERAL" param="AutoTurnControlRightLaneChange" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# 우회전 전 자동 차선변경 거리(m)

**메뉴:** ATC · 자동회전 \> 공통 ATC

---

<!-- CARROT:SETTING:BEGIN AutoTurnControlRightLaneChange -->
<a id="AutoTurnControlRightLaneChange"></a>

## 우회전 전 자동 차선변경 거리(m)

`AutoTurnControlRightLaneChange`

0m: 사용 안 함 ATC 1·2에서 우회전·우측 분기 전에 작동함. 고속도로·자동차전용도로: 설정 거리 그 외: 최대 500m 30km/h 이상에서 안전 조건 충족 시 차선변경함. 깜박이는 설정에 따라 작동함.

<!-- CARROT:AUTO:BEGIN AutoTurnControlRightLaneChange -->
<!-- CARROT:AUTO:SOURCE facts="f61822adf979297850a00b347392a5ad57967b0c9ea5d581196389abbdb6f6ce" semantic="3a3551b1dd35fcad6ebc49edb3446726db8eb12dd9172625658da4c778654e50" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **종류:** 숫자
- **기본값:** `0m`
- **범위:** `0m` ~ `2000m`
- **변경 단위:** `50`
- **표시 단위:** `m`
- **메뉴:** ATC · 자동회전 \> 공통 ATC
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

미터법을 끄면 웹 표시·숫자 입력·+/− 조정에 mi를 사용합니다. 입력은 기존 저장 정밀도로 반올림하여 다시 표시하며, 설명의 명시된 단위 예시는 그대로 읽습니다. 기존 저장값과 프로필은 자동 변환하지 않습니다.
<!-- CARROT:SECTION:END REFERENCE -->
<!-- CARROT:MANUAL:END AutoTurnControlRightLaneChange -->

<!-- CARROT:SETTING:END AutoTurnControlRightLaneChange -->

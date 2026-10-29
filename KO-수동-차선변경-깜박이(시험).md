<!-- CARROT:GENERATED schema="1" locale="ko" group="STEER_LANECHANGE" param="ManualLaneChangeIndicator" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# 수동 차선변경 깜박이(시험)

**메뉴:** 주행 제어 \> 차량 조향 \> 차로 변경 (자동 턴)

---

<!-- CARROT:SETTING:BEGIN ManualLaneChangeIndicator -->
<a id="ManualLaneChangeIndicator"></a>

## 수동 차선변경 깜박이(시험)

`ManualLaneChangeIndicator`

운전자가 직접 조향하며 차선 경계에 접근하면 깜박이만 한 번 요청합니다. 이 신호는 자동 차선변경 요청에서 제외됩니다. 30km/h 이상, 같은 방향의 조향 입력과 양쪽 차선 인식이 필요하며 ATC 동작 중에는 시작하지 않습니다. 기본 꺼짐. 아이오닉5 PE·Jetson USB2CAN, 자동 깜박이 제어 1·2번에서 지원합니다. 실차 점등 검증은 아직 완료되지 않았습니다.

<!-- CARROT:AUTO:BEGIN ManualLaneChangeIndicator -->
<!-- CARROT:AUTO:SOURCE facts="48fc3fb361de8c9d9f446ef53e4504b582bd210985a4bd1411cc76b5fe24cadd" semantic="23cd752ea4e7397efa49774fd601f501712d78230a3a74c40ea7a58c8114d46a" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **종류:** 토글
- **기본값:** `0`
- **범위:** `0` ~ `1`
- **메뉴:** 주행 제어 \> 차량 조향 \> 차로 변경 (자동 턴)
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END ManualLaneChangeIndicator -->

<!-- CARROT:MANUAL:BEGIN ManualLaneChangeIndicator -->
<!-- CARROT:REVIEW reviewed-for="23cd752ea4e7397efa49774fd601f501712d78230a3a74c40ea7a58c8114d46a" reviewed-at="2026-10-30T08:00:00+09:00" -->
<!-- CARROT:SECTION:BEGIN BEHAVIOR -->
### 동작

켜면 운전자의 지속적인 조향과 신뢰 가능한 양쪽 차선 경계 이동으로 수동 차선변경을 감지하여 기존 깜박이를 한 번 요청합니다. 아이오닉5 PE·Jetson USB2CAN과 자동 깜박이 제어 1·2번에 한하며 SPAS 및 진행 중인 ATC에서는 요청하지 않습니다. 끄면 새 요청을 만들지 않습니다.

ATC 및 250m 옵션과 별개이며, 두 옵션을 꺼도 사용할 수 있습니다.
<!-- CARROT:SECTION:END BEHAVIOR -->

<!-- CARROT:SECTION:BEGIN USAGE -->
### 사용

차선변경 조향은 운전자가 직접 합니다. 이 깜박이는 자동 차선변경 조향을 요청하지 않습니다. 같은 쪽 점등 피드백과 합성 레버 입력은 최소 12초 및 소등 확인까지 조향 요청에서 제외합니다.
<!-- CARROT:SECTION:END USAGE -->

<!-- CARROT:SECTION:BEGIN REFERENCE -->
### 참고

끄더라도 이미 요청한 순정 원터치 점멸은 끝날 수 있습니다. 실차 점등과 실제 차선변경 검출률은 아직 검증하지 않았습니다. 후방 차량이나 안전한 차간을 판단하는 기능은 아닙니다.
<!-- CARROT:SECTION:END REFERENCE -->

<!-- CARROT:MANUAL:END ManualLaneChangeIndicator -->

<!-- CARROT:SETTING:END ManualLaneChangeIndicator -->

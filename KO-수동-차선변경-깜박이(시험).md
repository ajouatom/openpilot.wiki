<!-- CARROT:GENERATED schema="1" locale="ko" group="STEER_LANECHANGE" param="ManualLaneChangeIndicator" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# 수동 차선변경 깜박이(시험)

**메뉴:** 주행 제어 \> 차량 조향 \> 차로 변경 (자동 턴)

---

<!-- CARROT:SETTING:BEGIN ManualLaneChangeIndicator -->
<a id="ManualLaneChangeIndicator"></a>

## 수동 차선변경 깜박이(시험)

`ManualLaneChangeIndicator`

운전자가 직접 조향하며 차선 경계에 접근하면 깜박이만 한 번 요청합니다. 이 신호는 자동 차선변경 요청에서 제외됩니다. 30km/h 이상에서 같은 방향의 조향 입력과 연속적인 경계 접근을 확인합니다. ATC 설정·준비 안내와 독립적이며, 넘으려는 차선의 신뢰도가 잠시 낮아지면 마지막 인식 후 최대 1초만 추적합니다. 이미 실행 중인 자동 차선변경이나 다른 깜박이 요청과 중복 실행하지 않습니다. 기본 꺼짐. 아이오닉5 PE·Jetson USB2CAN, 자동 깜박이 제어 1·2번에서 지원합니다. 실차 점등 검증은 아직 완료되지 않았습니다. 추가 요청은 최소 3초 경과·연속 1초 소등 후 새로운 조향·접근 조건에서 가능합니다. 자동 조향으로 이어지지 않도록 하는 피드백 보호는 최소 12초 유지합니다.

<!-- CARROT:AUTO:BEGIN ManualLaneChangeIndicator -->
<!-- CARROT:AUTO:SOURCE facts="dd878bc642293cc6f561a15386789c81e2bbaf864f6270c402299bf8d5927baf" semantic="d55612c9bb6b541e4a40b8c68b7f7a69b822d85c55649674f9013d00b553118a" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **종류:** 토글
- **기본값:** `0`
- **범위:** `0` ~ `1`
- **메뉴:** 주행 제어 \> 차량 조향 \> 차로 변경 (자동 턴)
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END ManualLaneChangeIndicator -->

<!-- CARROT:MANUAL:BEGIN ManualLaneChangeIndicator -->
<!-- CARROT:REVIEW reviewed-for="f73e8366014e8c72672a396ff9a8b8b7145f4c4662d688181a8b9efb892590b6" reviewed-at="2026-10-31T03:35:36+00:00" -->
<!-- CARROT:SECTION:BEGIN BEHAVIOR -->
### 동작

운전자가 같은 방향으로 0.15초 조향한 뒤 힘을 풀거나 잠깐 반대 토크가 나와도, 차선 접근이 계속되면 최근 의도를 최대 1.5초 기억합니다. 접근 정지·복귀·입력 오류는 취소하며, 최신 흰 차선 분류와 바깥 차선·옆 차로 폭·도로 경계 여유가 확인될 때만 깜박이 한 번을 요청합니다. 노란 중앙선, 도로 경계와 불확실한 옆 차로는 차단합니다.

ATC·250m 설정과 독립적이며 이 신호로 자동 조향을 요청하지 않습니다. 지원 차종·구성은 기존과 같습니다. 끄면 새 요청을 중단합니다.
<!-- CARROT:SECTION:END BEHAVIOR -->

<!-- CARROT:SECTION:BEGIN USAGE -->
### 사용

차선변경 조향은 운전자가 직접 합니다. 이 깜박이는 자동 차선변경 조향을 요청하지 않습니다. 같은 쪽 점등 피드백과 합성 레버 입력은 최소 12초 및 소등 확인까지 조향 요청에서 제외합니다.
재요청은 이전 요청에서 최소 3초가 지나고, 깜박이가 유효한 상태로 연속 1초 꺼져 있으며, 새로운 운전자 조향·차선 경계 접근 조건을 만족해야 합니다. 3초마다 자동 반복하는 기능이 아닙니다. 빠르게 반대 방향을 요청해도 이전 방향의 자동 조향 피드백 차단은 유지됩니다.
<!-- CARROT:SECTION:END USAGE -->

<!-- CARROT:SECTION:BEGIN REFERENCE -->
### 참고

끄더라도 이미 요청한 순정 원터치 점멸은 끝날 수 있습니다. 실차 점등과 실제 차선변경 검출률은 아직 검증하지 않았습니다. 후방 차량이나 안전한 차간을 판단하는 기능은 아닙니다.

지원 차량에서 이 옵션을 켜면 별도의 관찰기가 최근 조향·경계 접근·예상 점등·복귀·인식 실패 이유를 최대 초당 1회 기록합니다. 새 관찰기는 램프나 조향을 요청하지 않으며 기존 점등은 유지합니다. 반폭 0.9m는 검증용 가정이므로 실제 타이어 접촉이나 차선변경 의도를 확정하지 않습니다.
<!-- CARROT:SECTION:END REFERENCE -->

<!-- CARROT:MANUAL:END ManualLaneChangeIndicator -->

<!-- CARROT:SETTING:END ManualLaneChangeIndicator -->

<!-- CARROT:GENERATED schema="1" locale="ko" group="STEER_LANECHANGE" param="ManualLaneChangeIndicator" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# 수동 차선변경 깜박이(시험)

**메뉴:** 주행 제어 \> 차량 조향 \> 차로 변경 (자동 턴)

---

<!-- CARROT:SETTING:BEGIN ManualLaneChangeIndicator -->
<a id="ManualLaneChangeIndicator"></a>

## 수동 차선변경 깜박이(시험)

`ManualLaneChangeIndicator`

30km/h 이상에서 같은 방향의 조향을 0.15초 확인한 뒤, 힘을 풀거나 잠깐 반대 토크가 나와도 차선 접근이 계속되면 최근 의도를 최대 1.5초 기억합니다. 접근이 0.3초 넘게 멈추거나 0.15m 이상 복귀하면 취소하며 한 접근은 최대 4초만 추적합니다. 왼쪽은 최신 차량 카메라의 흰 차선 분류로 중앙선이 아님을 확인하며 노란 선·불명확하거나 오래된 분류는 차단합니다. 오른쪽은 넘으려는 차선부터 로드에지까지 현재·전방 모두 2.5m 이상 여유가 있어야 합니다. 바깥쪽 차선 인식 확률·옆 차로 폭·로드에지 표준편차는 조건으로 사용하지 않습니다. 넓은 갓길도 거리 조건을 만족할 수 있습니다. ATC·250m 옵션과 독립적이며 자동 조향은 요청하지 않습니다. 기본 꺼짐. 아이오닉5 PE·Jetson USB2CAN, 자동 깜박이 1·2번에서 지원합니다. 재요청은 최소 3초와 연속 1초 소등 후 새로운 조건에서 가능하고 자동 조향 피드백 보호는 최소 12초 유지합니다. 실제 차로 존재나 안전한 간격을 보장하지 않으며 변경 후 실차 검증은 별도로 필요합니다.

<!-- CARROT:AUTO:BEGIN ManualLaneChangeIndicator -->
<!-- CARROT:AUTO:SOURCE facts="2dd3176f301e079e5b8501564c216a8d7eca7d4b20a43a615e0dd36617d940fe" semantic="bb3f25d651a76c2b209a2a4982885284e464f0ec134def6f69c11a469a237227" review="current" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **종류:** 토글
- **기본값:** `0`
- **범위:** `0` ~ `1`
- **메뉴:** 주행 제어 \> 차량 조향 \> 차로 변경 (자동 턴)
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END ManualLaneChangeIndicator -->

<!-- CARROT:MANUAL:BEGIN ManualLaneChangeIndicator -->
<!-- CARROT:REVIEW reviewed-for="bb3f25d651a76c2b209a2a4982885284e464f0ec134def6f69c11a469a237227" reviewed-at="2026-11-01T00:32:36.730273+00:00" -->
<!-- CARROT:SECTION:BEGIN BEHAVIOR -->
### 동작

운전자가 같은 방향으로 0.15초 조향한 뒤 힘을 풀거나 잠깐 반대 토크가 나와도, 차선 접근이 계속되면 최근 의도를 최대 1.5초 기억합니다. 접근 정지·복귀·입력 오류는 취소하며, 왼쪽은 최신 차량 카메라의 흰 차선 분류로 중앙선이 아님을 확인하며 노란 선·불명확하거나 오래된 분류는 차단합니다. 오른쪽은 넘으려는 차선부터 로드에지까지 현재·전방 모두 2.5m 이상 여유가 있어야 합니다. 바깥쪽 차선 인식 확률·옆 차로 폭·로드에지 표준편차는 조건으로 사용하지 않습니다. 넓은 갓길도 거리 조건을 만족할 수 있습니다.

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

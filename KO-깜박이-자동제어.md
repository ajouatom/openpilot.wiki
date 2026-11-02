<!-- CARROT:GENERATED schema="1" locale="ko" group="STEER_LANECHANGE" param="AutoBlinkerControl" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# 깜박이 자동제어

**메뉴:** 주행 제어 \> 차량 조향 \> 차로 변경 (자동 턴)

---

<!-- CARROT:SETTING:BEGIN AutoBlinkerControl -->
<a id="AutoBlinkerControl"></a>

## 깜박이 자동제어

`AutoBlinkerControl`

0: 끄기(블루투스 원터치 유지). 1: 5km/h 이하 블루투스 입력을 회전 완료까지 유지하고 ATC audioTurn 알림 시점부터 교차로 정차 중에도 유지하며 실제 회전 후 핸들이 중앙으로 돌아오면 자동 해제. 2: 1번 + ATC 차선변경이 실제 시작될 때부터 완료까지 점멸(대기 중 제외). 같은 방향 버튼으로 유지 취소, 반대 버튼으로 전환. 순정 레버 우선. 지원하는 젯슨 USB-CAN/B1 차량 전용. ATC는 전송 확인 후 미점등일 때 한 번만 재요청합니다. 유효한 TBT 좌표·차량 GPS로 직진 통과가 확인되면 자동 취소합니다. 위치가 불확실하면 위치 기반 취소는 사용하지 않습니다. TBT 턴은 audioTurn 당시 거리와 이동 거리로 턴 지점 이후 30m를 추적합니다. 단 해당 방향 조향 30도 초과 및 차체 회전 20도 이상을 확인한 뒤, 1km/h 이상에서 핸들이 ±30도 안으로 돌아오면 즉시 유지 요청을 종료합니다. 턴 진입 전 신호 대기에서는 유지합니다. 새 다음 턴 안내는 현재 턴 완료 후 이어받으며, 운전자의 반대 토크·조향각과 실제 방향 복귀가 함께 확인되면 취소합니다. 순정 램프의 즉시 소등은 보장하지 않습니다.

<!-- CARROT:AUTO:BEGIN AutoBlinkerControl -->
<!-- CARROT:AUTO:SOURCE facts="b13b85b55fed00f8140038bc249749ee7df34e74b6c938f9f60fd9ba0ffae6b7" semantic="480ec37316b79acfbb759d2acb82d210bdfb7793769b866f678790c39d9c2ddd" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **종류:** 구간 선택
- **기본값:** `0`
- **범위:** `0` ~ `2`
- **변경 단위:** `1`
- **메뉴:** 주행 제어 \> 차량 조향 \> 차로 변경 (자동 턴)
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END AutoBlinkerControl -->

<!-- CARROT:MANUAL:BEGIN AutoBlinkerControl -->
<!-- CARROT:REVIEW reviewed-for="480ec37316b79acfbb759d2acb82d210bdfb7793769b866f678790c39d9c2ddd" reviewed-at="2026-11-02T13:17:25.956475+00:00" -->
<!-- CARROT:SECTION:BEGIN BEHAVIOR -->
### 동작

지원 차량에서 BT·ATC의 실제 깜박이 요청과 유지 상태를 관리합니다. 기존 모드 구분을 유지하며 모델 표시 기능은 별도 옵션으로 선택합니다.

TBT 턴은 audioTurn 당시 거리와 이동 거리로 턴 지점 이후 30m를 추적합니다. 단 해당 방향 조향 30도 초과 및 차체 회전 20도 이상을 확인한 뒤, 1km/h 이상에서 핸들이 ±30도 안으로 돌아오면 즉시 유지 요청을 종료합니다. 턴 진입 전 신호 대기에서는 유지합니다. 새 다음 턴 안내는 현재 턴 완료 후 이어받으며, 운전자의 반대 토크·조향각과 실제 방향 복귀가 함께 확인되면 취소합니다. 순정 램프의 즉시 소등은 보장하지 않습니다.
<!-- CARROT:SECTION:END BEHAVIOR -->
<!-- CARROT:MANUAL:END AutoBlinkerControl -->

<!-- CARROT:SETTING:END AutoBlinkerControl -->

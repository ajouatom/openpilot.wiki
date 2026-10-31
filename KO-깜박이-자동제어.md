<!-- CARROT:GENERATED schema="1" locale="ko" group="STEER_LANECHANGE" param="AutoBlinkerControl" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# 깜박이 자동제어

**메뉴:** 주행 제어 \> 차량 조향 \> 차로 변경 (자동 턴)

---

<!-- CARROT:SETTING:BEGIN AutoBlinkerControl -->
<a id="AutoBlinkerControl"></a>

## 깜박이 자동제어

`AutoBlinkerControl`

0: 끄기(블루투스 원터치 유지). 1: 5km/h 이하 블루투스 입력을 회전 완료까지 유지하고 ATC audioTurn 알림 시점부터 교차로 정차 중에도 유지하며 실제 회전 후 핸들이 중앙으로 돌아오면 자동 해제. 2: 1번 + ATC 차선변경이 실제 시작될 때부터 완료까지 점멸(대기 중 제외). 같은 방향 버튼으로 유지 취소, 반대 버튼으로 전환. 순정 레버 우선. 지원하는 젯슨 USB-CAN/B1 차량 전용. ATC는 전송 확인 후 미점등일 때 한 번만 재요청합니다. 유효한 TBT 좌표·차량 GPS로 직진 통과가 확인되면 자동 취소합니다. 위치가 불확실하면 위치 기반 취소는 사용하지 않습니다.

<!-- CARROT:AUTO:BEGIN AutoBlinkerControl -->
<!-- CARROT:AUTO:SOURCE facts="056caca28bb52fec1f9bd151335baaee03338471ad5e33a4fa8180c963373c43" semantic="8d622e9c03e78b2dce7d0923d868fd7b3d5b15e53ec85de8637b771dbe489eb5" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **종류:** 구간 선택
- **기본값:** `0`
- **범위:** `0` ~ `2`
- **변경 단위:** `1`
- **메뉴:** 주행 제어 \> 차량 조향 \> 차로 변경 (자동 턴)
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END AutoBlinkerControl -->

<!-- CARROT:MANUAL:BEGIN AutoBlinkerControl -->
<!-- CARROT:REVIEW reviewed-for="8d622e9c03e78b2dce7d0923d868fd7b3d5b15e53ec85de8637b771dbe489eb5" reviewed-at="2026-10-31T02:12:22+00:00" -->
<!-- CARROT:SECTION:BEGIN BEHAVIOR -->
### 동작

지원하는 젯슨 USB-CAN/B1 차량에서 실제 램프를 제어합니다. 순정 레버를 조작하면 해당 요청을 중단합니다.

- **0:** 자동제어를 끄고 블루투스 원터치는 유지합니다.
- **1:** 5km/h 이하에서 블루투스로 켠 신호를 회전 완료까지 유지하고, ATC audioTurn 알림 시점부터 교차로 정차 중에도 유지하며 실제 회전 후 핸들이 중앙으로 돌아오면 자동 해제합니다.
- **2:** 1번에 더해 ATC 차선변경이 실제 시작된 뒤 완료될 때까지 점멸합니다. 대기 중에는 켜지 않습니다.
정차 중에도 횡제어 허용이 유지되면 새 audioTurn을 받을 수 있습니다. 수신기의 전송 완료 확인 후 양쪽 램프가 1.5초간 꺼져 있으면 최초 미점등도 포함해 회전당 한 번만 재요청하며, 운전자 취소·전송 미확인·통신 오류에는 재요청하지 않습니다.

유효한 TBT 좌표와 차량 GPS로 턴 지점 통과를 확인해 완료를 보완하고, 회전 없이 직진 통과가 확인되면 자동 취소합니다. 위치가 불확실하거나 굽은 접근로에서는 새 위치 기반 취소를 사용하지 않습니다. 반대 방향의 새 안내는 최대 3초 보관했다가 앞선 회전 완료 후 넘깁니다.
<!-- CARROT:SECTION:END BEHAVIOR -->

<!-- CARROT:SECTION:BEGIN USAGE -->
### 사용

블루투스 버튼을 왼쪽/오른쪽 방향지시등 켜기로 매핑합니다. 유지 중 같은 버튼은 취소, 반대 버튼은 방향 전환입니다.

정차 상태에서 점등과 취소를 먼저 확인합니다. 기본 원터치는 주행 중에도 사용할 수 있으며, 이 설정은 조향이나 차선변경 승인 조건을 바꾸지 않습니다.
<!-- CARROT:SECTION:END USAGE -->

<!-- CARROT:SECTION:BEGIN REFERENCE -->
### 참고

블루투스 회전 완료는 해당 방향 조향각 30도 이상을 확인한 뒤 주행 중 10도 이내로 0.4초 돌아온 상태로 판단합니다. 출발만으로 해제하지 않으며, 최대 유지 시간은 5분입니다. ATC 턴은 주행 중 해당 방향으로 차체 방향이 20도 이상 변한 것도 확인합니다. 정차나 턴 desire 종료만으로는 해제하지 않습니다. 조향 허용이 유지되는 동안만 기다리며, 운전자 취소·내비 취소(회전 진입 전)·입력 만료는 계속 반영합니다.

USB-CAN은 최초 점멸만 요청하고 기존 차량 깜박이 유지 기능을 사용합니다. 입력·차량 상태·통신이 끊기면 유지 요청은 만료됩니다. 최초 점등을 4초 안에 확인하지 못하면 유지 요청을 취소합니다. 반대 방향을 빠르게 누르면 현재 순정 점멸이 끝난 뒤 가장 최근 요청을 실행하며, 대기는 최대 3.2초입니다. 유지 취소 후에도 순정 잔여 점멸이 끝날 수 있습니다. 실제 램프 입력에 기존 차로변경 설정이 반응할 수 있습니다.
ATC 재요청에는 새 4초 점등 확인 제한을 적용하지만 최초 요청부터 최대 5분은 연장하지 않습니다. 직진 통과로 취소한 동일 지점·방향·세션의 반복 안내는 60초 동안 억제합니다. 도착 전 직진 의도를 예측하는 기능은 아니며 실차 검증은 아직 필요합니다.
<!-- CARROT:SECTION:END REFERENCE -->

<!-- CARROT:MANUAL:END AutoBlinkerControl -->

<!-- CARROT:SETTING:END AutoBlinkerControl -->

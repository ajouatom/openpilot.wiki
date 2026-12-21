<!-- CARROT:GENERATED schema="1" locale="ko" group="ATC_GENERAL" param="AutoTurnControl" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# ATC: AutoTurnControl(0)

**메뉴:** ATC · 자동회전 \> 공통 ATC

---

<!-- CARROT:SETTING:BEGIN AutoTurnControl -->
<a id="AutoTurnControl"></a>

## ATC: AutoTurnControl(0)

`AutoTurnControl`

0: 사용 안 함 1: 차선변경·턴 2: 차선변경·턴 + 속도 제어 3: 속도 제어만

<!-- CARROT:AUTO:BEGIN AutoTurnControl -->
<!-- CARROT:AUTO:SOURCE facts="b1b637f8eeddb73062a31542f653521823952f2d6945f95433d8ffaa4d574639" semantic="efa6027fb90bc05e57e67185ddf79ecacbeedbe08cc10a129176f3ed8e3f31b0" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **종류:** 구간 선택
- **기본값:** `0`
- **범위:** `0` ~ `3`
- **변경 단위:** `1`
- **메뉴:** ATC · 자동회전 \> 공통 ATC
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END AutoTurnControl -->

<!-- CARROT:MANUAL:BEGIN AutoTurnControl -->
<!-- CARROT:REVIEW reviewed-for="efa6027fb90bc05e57e67185ddf79ecacbeedbe08cc10a129176f3ed8e3f31b0" reviewed-at="2026-12-21T15:30:46+09:00" -->
<!-- CARROT:SECTION:BEGIN BEHAVIOR -->
### 동작

0은 끄기, 1은 차선변경·턴, 2는 차선변경·턴과 속도 제어, 3은 속도 제어입니다. 우회전 거리 추가 기능은 1·2번에서 설정 거리 안의 우측 깜박이를 요청합니다.

Waze 제한속도·단속 정보를 받으면서 Mapbox 경로·회전 안내를 ATC에 함께 사용할 수 있습니다. 당근내비가 연결되면 당근내비의 속도·경로 안내를 우선하며, 당근내비 경로가 비어 있어도 Mapbox 경로를 섞지 않습니다. Mapbox 안내가 끊기면 해당 ATC 회전 안내를 해제하고 Waze 속도 정보는 유지합니다.

우측 ATC 차선변경 대기 중에는 흰색·청색의 일반 점선과 복합차선 중 변경하는 쪽이 점선인 경우를 대상으로, 변경 가능한 공간, 주변 차량·BSD 조건을 계속 다시 확인합니다. 차선 종류·차량·내비·레이더 입력이 유효하고 조건이 약 0.2초 유지되면, `LaneChangeNeedTorque=0`에서 조향토크 없이 시작합니다. 노란 점선에서 흰 점선으로 바뀌거나 장애물이 사라진 경우에도 다시 판단합니다. 다음 차선은 앞선 차선 경계 통과와 변경 종료를 확인한 뒤 조건을 새로 확인합니다. 경계 통과를 확인하지 못하면 연속 자동 변경을 하지 않습니다.

“차선변경합니다” 음성은 내비 준비 단계가 끝날 때가 아니라 ATC 차선변경이 실제 시작할 때 한 번 나옵니다. 다음 차선변경도 시작할 때 다시 안내합니다. 숫자 카운트다운은 문장이 한 번 끝날 때까지 기다리며, 긴급 경고 등 차량 알림은 즉시 우선합니다. 같은 방향의 내비 안내가 있어도 운전자가 일반 깜박이로 시작한 차선변경에는 이 음성이 나오지 않습니다.

ATC가 시작한 차선변경 중 운전자의 반대 조향이 감지되면 차선변경과 자동 깜박이 요청을 함께 취소합니다. 차량의 잔여 점멸은 잠시 이어질 수 있습니다.

좌회전·우회전 안내가 40m 이내로 가까워졌을 때 자동 차로 변경이 아직 대기 중이면 새로 진입하지 않고 회전 조건을 확인합니다. 이미 진행 중인 차로 변경이나 운전자 레버 요청은 그대로 처리합니다. 분기 안내에는 이 규칙을 적용하지 않습니다.
<!-- CARROT:SECTION:END BEHAVIOR -->

<!-- CARROT:SECTION:BEGIN USAGE -->
### 사용

ATC 세부 설정에서 우회전 자동 차선변경 거리를 선택합니다. 거리를 높이면 더 앞에서 조건을 확인하고, 낮추면 턴에 가까워진 뒤 확인합니다.
<!-- CARROT:SECTION:END USAGE -->

<!-- CARROT:SECTION:BEGIN REFERENCE -->
### 참고

재시작 시 이전 4번은 1번으로 전환합니다. 별도 거리 설정이 없으면 250m를 사용하며 기존 명시 값은 보존합니다.
<!-- CARROT:SECTION:END REFERENCE -->

<!-- CARROT:MANUAL:END AutoTurnControl -->

<!-- CARROT:SETTING:END AutoTurnControl -->

<!-- CARROT:GENERATED schema="1" locale="ko" group="STEER_LANECHANGE" param="AutoTurnControl" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# ATC: AutoTurnControl(0)

**메뉴:** 주행 제어 \> 차량 조향 \> 차로 변경 (자동 턴)

---

<!-- CARROT:SETTING:BEGIN AutoTurnControl -->
<a id="AutoTurnControl"></a>

## ATC: AutoTurnControl(0)

`AutoTurnControl`

0:사용안함 1:차선변경 2:차선변경+속도 3:속도 4:TBT 우회전 깜박이 트리거. 차선변경 가능 속도이면서 우회전까지 250m 이내인 경우, 실제 턴 시작 전까지 확인합니다. AutoBlinkerControl=2, 토크 확인 없음 필요. BSD·코너 후방 20m 및 우측 차선 확인 후 점등하며 기존 차선변경 코드를 사용합니다.

<!-- CARROT:AUTO:BEGIN AutoTurnControl -->
<!-- CARROT:AUTO:SOURCE facts="02ed088a7ddd999aab3017c94764fb96a45a47b2e86cde012376b0360858d67d" semantic="171bd3d28ba9fc32f0b4656f2e324a2b7c90b67e8509e4b3ad2e537f80eb687c" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **종류:** 선택
- **기본값:** `0`
- **범위:** `0` ~ `4`
- **변경 단위:** `1`
- **메뉴:** 주행 제어 \> 차량 조향 \> 차로 변경 (자동 턴)
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END AutoTurnControl -->

<!-- CARROT:MANUAL:BEGIN AutoTurnControl -->
<!-- CARROT:REVIEW reviewed-for="" -->
<!-- CARROT:SECTION:BEGIN BEHAVIOR -->
### 동작

- `0`: 사용하지 않습니다.
- `1`: 기존 ATC 차선변경 기능입니다.
- `2`: 기존 ATC 차선변경과 속도 제어를 사용합니다.
- `3`: ATC 속도 제어만 사용합니다.
- `4`: 차선변경 가능 속도이면서 TBT 우회전까지 250m 이내일 때 턴 시작 전까지 우측 깜박이만 켭니다. 기존 차선변경 코드가 실제 램프 입력을 처리합니다. 2번의 속도 제어를 함께 켜지 않습니다.
<!-- CARROT:SECTION:END BEHAVIOR -->

<!-- CARROT:SECTION:BEGIN USAGE -->
### 사용

4번은 지원하는 Ioniq 5 PE·Jetson USB2CAN 구성, 깜박이 자동제어 2번, 토크 확인 없이 차선변경 설정이 필요합니다. 우측 차선·BSD·신선한 후방 거리 조건을 확인하고, 20m 미만·포화값·무효 입력은 막습니다. 차선변경 완료와 램프 꺼짐 후 재확인하며 운전자 핸들 조작은 취소합니다.
<!-- CARROT:SECTION:END USAGE -->

<!-- CARROT:SECTION:BEGIN REFERENCE -->
### 참고

거리 기준은 고정 250m이며 속도를 더하지 않습니다. 미검출은 후방 공간이 비었다는 보장이 아니며 실제 도로에서의 안전성이 검증된 기능은 아닙니다. 기존 수동·리모컨 차선변경 조건은 바꾸지 않습니다.
<!-- CARROT:SECTION:END REFERENCE -->

<!-- CARROT:MANUAL:END AutoTurnControl -->

<!-- CARROT:SETTING:END AutoTurnControl -->

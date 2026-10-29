<!-- CARROT:GENERATED schema="1" locale="ko" group="STEER_LANECHANGE" param="AutoTurnControl" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# ATC: AutoTurnControl(0)

**메뉴:** 주행 제어 \> 차량 조향 \> 차로 변경 (자동 턴)

---

<!-- CARROT:SETTING:BEGIN AutoTurnControl -->
<a id="AutoTurnControl"></a>

## ATC: AutoTurnControl(0)

`AutoTurnControl`

0:사용안함 1:차선변경·턴 2:차선변경·턴+속도 3:속도 우회전 전 250m 자동 차선변경은 세부 설정에서 별도로 켭니다. 추가 기능은 1·2번에서만 작동합니다.

<!-- CARROT:AUTO:BEGIN AutoTurnControl -->
<!-- CARROT:AUTO:SOURCE facts="8191c4a0ab2af886725bf4a1aed5d386b6a50793127ce64b45a1a04546e79ebb" semantic="58458e90d4761aa634870cc02797cd8fb5a9471568f5abcc919b09f281813461" review="current" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **종류:** 구간 선택
- **기본값:** `0`
- **범위:** `0` ~ `3`
- **변경 단위:** `1`
- **메뉴:** 주행 제어 \> 차량 조향 \> 차로 변경 (자동 턴)
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END AutoTurnControl -->

<!-- CARROT:MANUAL:BEGIN AutoTurnControl -->
<!-- CARROT:REVIEW reviewed-for="58458e90d4761aa634870cc02797cd8fb5a9471568f5abcc919b09f281813461" -->
<!-- CARROT:SECTION:BEGIN BEHAVIOR -->
### 동작

0: 끔. 1: ATC 차선변경·턴. 2: ATC 차선변경·턴과 속도 제어. 3: 속도 제어만.

분기점뿐 아니라 ATC 좌·우 변경 준비로 전환될 때도 차선변경 준비 음성을 냅니다. 준비는 250m 추가 옵션과 별개이며, 실제 조향 시작에는 기존 차선·도로경계·측면 차량 조건을 적용합니다.
<!-- CARROT:SECTION:END BEHAVIOR -->

<!-- CARROT:SECTION:BEGIN USAGE -->
### 사용

우회전 전 250m 기능은 ATC 세부 설정에서 별도로 켭니다. 1·2번에서만 추가되며 기존 턴·차선변경을 유지합니다.
<!-- CARROT:SECTION:END USAGE -->

<!-- CARROT:SECTION:BEGIN REFERENCE -->
### 참고

이전 4번은 재시작 시 1번과 추가 옵션 켜짐으로 전환됩니다. 추가 옵션을 이미 지정했다면 그 값을 유지하며 속도 제어를 새로 켜지 않습니다.
<!-- CARROT:SECTION:END REFERENCE -->

<!-- CARROT:MANUAL:END AutoTurnControl -->

<!-- CARROT:SETTING:END AutoTurnControl -->

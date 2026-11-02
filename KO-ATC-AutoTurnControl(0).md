<!-- CARROT:GENERATED schema="1" locale="ko" group="STEER_LANECHANGE" param="AutoTurnControl" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# ATC: AutoTurnControl(0)

**메뉴:** 주행 제어 \> 차량 조향 \> 차로 변경 (자동 턴)

---

<!-- CARROT:SETTING:BEGIN AutoTurnControl -->
<a id="AutoTurnControl"></a>

## ATC: AutoTurnControl(0)

`AutoTurnControl`

0:사용안함 1:차선변경·턴 2:차선변경·턴+속도 3:속도 우회전 전 자동 차선변경 거리는 세부 설정에서 조정합니다. 0m는 끄기입니다. 추가 기능은 1·2번에서만 작동합니다.

<!-- CARROT:AUTO:BEGIN AutoTurnControl -->
<!-- CARROT:AUTO:SOURCE facts="f3a8a67a911690494be79e9e0b046b4346d4b8086ea1221974ce23bdcc281b70" semantic="e075079f91a03599fc073d2fd981a0d2f880dba4f6b9252ca9cc7782a5ecb64d" review="needs_review" -->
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

기존 준비·음성·차선변경 판단은 250m 기능 추가 전 구현을 유지합니다. 별도 250m 옵션은 우측 물리 깜박이만 요청하며 이 ATC 조건을 바꾸지 않습니다.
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

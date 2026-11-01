<!-- CARROT:GENERATED schema="1" locale="ko" group="STEER_LANECHANGE" param="ModelDesireIndicator" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# 모델 desire 자동깜박이(시험)

**메뉴:** 주행 제어 \> 차량 조향 \> 차로 변경 (자동 턴)

---

<!-- CARROT:SETTING:BEGIN ModelDesireIndicator -->
<a id="ModelDesireIndicator"></a>

## 모델 desire 자동깜박이(시험)

`ModelDesireIndicator`

모델 출력의 턴·차선변경 확률이 50% 이상이고 직진·반대 방향보다 우세한 상태를 반복 확인하면 깜박이를 표시합니다. 턴은 10km/h, 차선변경은 30km/h 이상이며 횡제어 활성 상태에서만 시작합니다. 자동 조향 요청은 추가하지 않습니다. 기본 꺼짐. 아이오닉5 PE·Jetson USB2CAN 및 자동 깜박이 1·2번에서 지원합니다. 실제 램프와 주행 검증은 별도로 필요합니다.

<!-- CARROT:AUTO:BEGIN ModelDesireIndicator -->
<!-- CARROT:AUTO:SOURCE facts="c260e3a6cb023e03f14d7aae007e7ae7a952a753cbb0add867785dc1d5a49602" semantic="d2564c08996092d2dc40a95249656536f914993f25e9a86b8e2b09d8a84f5e0f" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **종류:** 토글
- **기본값:** `0`
- **범위:** `0` ~ `1`
- **메뉴:** 주행 제어 \> 차량 조향 \> 차로 변경 (자동 턴)
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END ModelDesireIndicator -->

<!-- CARROT:MANUAL:BEGIN ModelDesireIndicator -->
<!-- CARROT:REVIEW reviewed-for="d2564c08996092d2dc40a95249656536f914993f25e9a86b8e2b09d8a84f5e0f" reviewed-at="2026-11-01T02:30:35.275679+00:00" -->
<!-- CARROT:SECTION:BEGIN BEHAVIOR -->
### 동작

모델의 턴·차선변경 확률이 충분히 우세한 상태를 반복 확인하여 신호를 표시합니다. 횡제어 활성 상태에서 시작하며, 기존 ATC 동작을 바꾸거나 추가 조향 요청을 만들지 않습니다.

같은 방향의 다른 신호 원인이 생겨도 중복 누르기 없이 이어받습니다. 실차 점등과 검출률은 별도 확인이 필요합니다.
<!-- CARROT:SECTION:END BEHAVIOR -->
<!-- CARROT:MANUAL:END ModelDesireIndicator -->

<!-- CARROT:SETTING:END ModelDesireIndicator -->

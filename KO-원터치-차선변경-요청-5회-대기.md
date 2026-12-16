<!-- CARROT:GENERATED schema="1" locale="ko" group="INDICATOR_LEVER" param="LaneChangeLeverWait" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# 원터치 차선변경 요청 5회 대기

**메뉴:** 차량·하드웨어 \> 깜박이 제어 \> 레버 동작

---

<!-- CARROT:SETTING:BEGIN LaneChangeLeverWait -->
<a id="LaneChangeLeverWait"></a>

## 원터치 차선변경 요청 5회 대기

`LaneChangeLeverWait`

원터치 후 깜박이 5회(약 4초) 동안 차선변경 조건을 기다림. 조건을 충족하지 못하면 취소함. 현대 CAN-FD 지원 차량 전용.

<!-- CARROT:AUTO:BEGIN LaneChangeLeverWait -->
<!-- CARROT:AUTO:SOURCE facts="fcba0a22affd5003fc4010deebf5ec672f28ea00b8a07ce461a3db9c1e5409ce" semantic="ae33831bc0e5141171b75224bf864786e7903e5addc1ddf98a8150add9c62d6d" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **종류:** 토글
- **기본값:** `0`
- **범위:** `0` ~ `1`
- **메뉴:** 차량·하드웨어 \> 깜박이 제어 \> 레버 동작
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END LaneChangeLeverWait -->

<!-- CARROT:MANUAL:BEGIN LaneChangeLeverWait -->
<!-- CARROT:REVIEW reviewed-for="ea223332818ad995bfa4b772614a0e20f4c64f676f70ec1be8afd5eb871ae2db" reviewed-at="2026-10-14T00:00:00+09:00" -->
<!-- CARROT:SECTION:BEGIN BEHAVIOR -->
### 동작

켜면 원터치 차선변경이 BSD·차선 등의 조건으로 막혔을 때 방향지시등과 요청을 약 4초 동안 유지합니다. 차선변경 지연 시간은 별도로 더하며, 시간이 지나면 요청을 버립니다. 끄면 기존 램프 기반 대기를 사용합니다.
<!-- CARROT:SECTION:END BEHAVIOR -->

<!-- CARROT:SECTION:BEGIN USAGE -->
### 사용

레버를 고정하면 시간제한 없이 기존 조건을 기다립니다. 대기가 끝난 뒤에는 새 조작으로 다시 요청합니다.
<!-- CARROT:SECTION:END USAGE -->
<!-- CARROT:MANUAL:END LaneChangeLeverWait -->

<!-- CARROT:SETTING:END LaneChangeLeverWait -->

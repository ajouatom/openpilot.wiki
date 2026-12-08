<!-- CARROT:GENERATED schema="1" locale="ko" group="STEER_LANECHANGE" param="AtcPreLaneChange" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# ATC 분기 사전 차로 이동(0)

**메뉴:** 주행 제어 \> 차량 조향 \> 차로 변경 (자동 턴)

---

<!-- CARROT:SETTING:BEGIN AtcPreLaneChange -->
<a id="AtcPreLaneChange"></a>

## ATC 분기 사전 차로 이동(0)

`AtcPreLaneChange`

기본 꺼짐입니다. 고속도로·자동차전용도로의 분기 2km 이내에서 분기 방향으로 한 차로씩 이동합니다. 일반도로 회전 준비는 500m 이내이며 검증된 현재 차로·전체 차로 정보가 필요합니다(현재 EV4). 좌측 ATC 자동 차로변경도 허용합니다. 좌우 모두 최신 차량·차선 입력, 알려진 점선, 전방 간격, 후측방 정보와 연속 확인을 요구하며 정보가 없으면 시작하지 않습니다.

<!-- CARROT:AUTO:BEGIN AtcPreLaneChange -->
<!-- CARROT:AUTO:SOURCE facts="953e0078640ee238886a84542d0dc172caff580986b0d50aa8549ff4f75a1960" semantic="5ebc7ca25ca58ca6d2281fa9b329cf81453050f7ec8966df4bf8d4b047bdfb8b" review="current" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **종류:** 토글
- **기본값:** `0`
- **범위:** `0` ~ `1`
- **메뉴:** 주행 제어 \> 차량 조향 \> 차로 변경 (자동 턴)
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END AtcPreLaneChange -->

<!-- CARROT:MANUAL:BEGIN AtcPreLaneChange -->
<!-- CARROT:REVIEW reviewed-for="5ebc7ca25ca58ca6d2281fa9b329cf81453050f7ec8966df4bf8d4b047bdfb8b" reviewed-at="2026-12-08T00:00:00+09:00" -->
<!-- CARROT:SECTION:BEGIN BEHAVIOR -->
### 동작

고속도로·자동차전용도로의 분기 2km 이내에서 분기 방향으로 한 차로씩 이동합니다. 일반도로 회전 준비는 500m 이내이며 검증된 현재 차로·전체 차로 정보가 필요합니다(현재 EV4). 좌측 ATC 자동 차로변경도 허용합니다. 좌우 모두 최신 차량·차선 입력, 알려진 점선, 전방 간격, 후측방 정보와 연속 확인을 요구하며 정보가 없으면 시작하지 않습니다.
<!-- CARROT:SECTION:END BEHAVIOR -->
<!-- CARROT:SECTION:BEGIN USAGE -->
### 사용

당근내비 ATC와 전용 설정을 끈 vNAVI에서 사용합니다. 끄면 새 사전 이동 요청을 만들지 않습니다. 입력 정보가 부족한 차량에서는 켜도 자동 시작하지 않습니다.
<!-- CARROT:SECTION:END USAGE -->
<!-- CARROT:SECTION:BEGIN REFERENCE -->
### 참고

실차 CAN 수신과 실제 주행 검증은 별도입니다. [참고](https://github.com/ajouatom/openpilot/blob/carrot-wip/docs/user/ko/lane-change.md).
<!-- CARROT:SECTION:END REFERENCE -->
<!-- CARROT:MANUAL:END AtcPreLaneChange -->

<!-- CARROT:SETTING:END AtcPreLaneChange -->

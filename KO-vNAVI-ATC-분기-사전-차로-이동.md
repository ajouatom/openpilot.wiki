<!-- CARROT:GENERATED schema="1" locale="ko" group="VNAVI_TBT" param="VehicleNaviAtcPreLaneChange" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# vNAVI ATC 분기 사전 차로 이동

**메뉴:** ATC · 자동회전 \> 순정 내비 ATC \> TBT · ATC 연동

---

<!-- CARROT:SETTING:BEGIN VehicleNaviAtcPreLaneChange -->
<a id="VehicleNaviAtcPreLaneChange"></a>

## vNAVI ATC 분기 사전 차로 이동

`VehicleNaviAtcPreLaneChange`

기본 꺼짐입니다. 고속도로·자동차전용도로의 분기 2km 이내에서 분기 방향으로 한 차로씩 이동합니다. 일반도로 회전 준비는 500m 이내이며 검증된 현재 차로·전체 차로 정보가 필요합니다(현재 EV4). 좌측 ATC 자동 차로변경도 허용합니다. 좌우 모두 최신 차량·차선 입력, 알려진 점선, 전방 간격, 후측방 정보와 연속 확인을 요구하며 정보가 없으면 시작하지 않습니다.

<!-- CARROT:AUTO:BEGIN VehicleNaviAtcPreLaneChange -->
<!-- CARROT:AUTO:SOURCE facts="c31f1f93e136e34b0da33f69f92e30875b6ff3ec9e808a18e8e85e957125f4bd" semantic="d13f8b9c981798b57e5011696ef5e0310aaa88bad5b228968fad8f708a2bfd00" review="current" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **종류:** 토글
- **기본값:** `0`
- **범위:** `0` ~ `1`
- **메뉴:** ATC · 자동회전 \> 순정 내비 ATC \> TBT · ATC 연동
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END VehicleNaviAtcPreLaneChange -->

<!-- CARROT:MANUAL:BEGIN VehicleNaviAtcPreLaneChange -->
<!-- CARROT:REVIEW reviewed-for="d13f8b9c981798b57e5011696ef5e0310aaa88bad5b228968fad8f708a2bfd00" reviewed-at="2026-12-08T00:00:00+09:00" -->
<!-- CARROT:SECTION:BEGIN BEHAVIOR -->
### 동작

고속도로·자동차전용도로의 분기 2km 이내에서 분기 방향으로 한 차로씩 이동합니다. 일반도로 회전 준비는 500m 이내이며 검증된 현재 차로·전체 차로 정보가 필요합니다(현재 EV4). 좌측 ATC 자동 차로변경도 허용합니다. 좌우 모두 최신 차량·차선 입력, 알려진 점선, 전방 간격, 후측방 정보와 연속 확인을 요구하며 정보가 없으면 시작하지 않습니다.
<!-- CARROT:SECTION:END BEHAVIOR -->
<!-- CARROT:SECTION:BEGIN USAGE -->
### 사용

vNAVI 경로주행과 vNAVI 전용 설정을 켠 경우에 적용합니다. 전용 설정이 꺼져 있으면 당근내비 ATC 값을 사용합니다. 변경 후 실제 안내와 동작을 확인하십시오.
<!-- CARROT:SECTION:END USAGE -->
<!-- CARROT:SECTION:BEGIN REFERENCE -->
### 참고

실차 CAN 수신과 실제 주행 검증은 별도입니다. [참고](https://github.com/ajouatom/openpilot/blob/carrot-wip/docs/user/ko/lane-change.md).
<!-- CARROT:SECTION:END REFERENCE -->
<!-- CARROT:MANUAL:END VehicleNaviAtcPreLaneChange -->

<!-- CARROT:SETTING:END VehicleNaviAtcPreLaneChange -->

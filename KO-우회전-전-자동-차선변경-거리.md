<!-- CARROT:GENERATED schema="1" locale="ko" group="VNAVI_TBT" param="VehicleNaviAtcRightLaneChange" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# 우회전 전 자동 차선변경 거리

**메뉴:** ATC · 자동회전 \> 순정 내비 ATC \> TBT · ATC 연동

---

<!-- CARROT:SETTING:BEGIN VehicleNaviAtcRightLaneChange -->
<a id="VehicleNaviAtcRightLaneChange"></a>

## 우회전 전 자동 차선변경 거리

`VehicleNaviAtcRightLaneChange`

0m는 끄기입니다. 최신 고속도로 정보가 확인되면 설정 거리, 일반도로 또는 도로 정보 미확인 시에는 최대 500m를 사용합니다. 기존 ATC 차선변경 조건을 적용합니다.

<!-- CARROT:AUTO:BEGIN VehicleNaviAtcRightLaneChange -->
<!-- CARROT:AUTO:SOURCE facts="74cd73382b10f774809cc76184bc886d214c52b4ebb4b79f76bbe9487d497795" semantic="435e5e28e5fb045828d6c77be2cd1115e5a5ca99734fce80b19f33000354fc04" review="current" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **종류:** 숫자
- **기본값:** `0m`
- **범위:** `0m` ~ `2000m`
- **변경 단위:** `50`
- **표시 단위:** `m`
- **메뉴:** ATC · 자동회전 \> 순정 내비 ATC \> TBT · ATC 연동
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END VehicleNaviAtcRightLaneChange -->

<!-- CARROT:MANUAL:BEGIN VehicleNaviAtcRightLaneChange -->
<!-- CARROT:REVIEW reviewed-for="435e5e28e5fb045828d6c77be2cd1115e5a5ca99734fce80b19f33000354fc04" reviewed-at="2026-12-08T00:00:00+09:00" -->
<!-- CARROT:SECTION:BEGIN BEHAVIOR -->
### 동작

0m는 끄기입니다. 최신 고속도로 정보가 확인되면 설정 거리, 일반도로 또는 도로 정보 미확인 시에는 최대 500m를 사용합니다. 기존 ATC 차선변경 조건을 적용합니다.
<!-- CARROT:SECTION:END BEHAVIOR -->
<!-- CARROT:SECTION:BEGIN USAGE -->
### 사용

vNAVI 경로주행과 vNAVI 전용 설정을 켠 경우에 적용합니다. 전용 설정이 꺼져 있으면 당근내비 ATC 값을 사용합니다. 변경 후 실제 안내와 동작을 확인하십시오.
<!-- CARROT:SECTION:END USAGE -->
<!-- CARROT:SECTION:BEGIN REFERENCE -->
### 참고

실차 CAN 수신과 실제 주행 검증은 별도입니다. [참고](https://github.com/ajouatom/openpilot/blob/carrot-wip/docs/user/ko/speed-deceleration.md).
<!-- CARROT:SECTION:END REFERENCE -->
<!-- CARROT:MANUAL:END VehicleNaviAtcRightLaneChange -->

<!-- CARROT:SETTING:END VehicleNaviAtcRightLaneChange -->

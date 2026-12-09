<!-- CARROT:GENERATED schema="1" locale="ko" group="VNAVI_TBT" param="VehicleNaviRouteDrive" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# vNAVI 경로주행

**메뉴:** ATC · 자동회전 \> 순정 내비 ATC \> TBT · ATC 연동

---

<!-- CARROT:SETTING:BEGIN VehicleNaviRouteDrive -->
<a id="VehicleNaviRouteDrive"></a>

## vNAVI 경로주행

`VehicleNaviRouteDrive`

호환되는 순정 안내를 ATC와 지도 도로로 구성한 주변 경로에 사용합니다. 기본 꺼짐이며 외부 내비가 우선합니다. 현대·기아 CAN-FD는 유효한 24바이트 TBT를 우선하며, TBT가 없는 차량은 선택된 ADASIS 안내 경로의 뚜렷한 좌·우회전도 사용합니다. 목적지 없는 예상 경로는 제외하고 재탐색·안내 종료·수신 만료 시 후보를 버립니다. 차종명 대신 프로토콜로 판단하며 순정 내비의 전체 경로를 가져오지는 않습니다.

<!-- CARROT:AUTO:BEGIN VehicleNaviRouteDrive -->
<!-- CARROT:AUTO:SOURCE facts="6601f2a50964a11c84a03fb6dc5f5c83f51b1735b01345b7182e9e00c553e7c0" semantic="844f395cf7d1e1c335bb192a3648a1fdffe0241a9a5980cda588e11eeb4798c9" review="current" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **종류:** 토글
- **기본값:** `0`
- **범위:** `0` ~ `1`
- **메뉴:** ATC · 자동회전 \> 순정 내비 ATC \> TBT · ATC 연동
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END VehicleNaviRouteDrive -->

<!-- CARROT:MANUAL:BEGIN VehicleNaviRouteDrive -->
<!-- CARROT:REVIEW reviewed-for="844f395cf7d1e1c335bb192a3648a1fdffe0241a9a5980cda588e11eeb4798c9" reviewed-at="2026-12-09T12:00:00+09:00" -->
<!-- CARROT:SECTION:BEGIN BEHAVIOR -->
### 동작

켜면 순정 안내를 기존 ATC에 연결하고, 끄면 이 입력을 사용하지 않습니다. 외부 내비 연결과 외부 목적지 안내가 우선합니다.

유효한 24바이트 TBT를 우선합니다. TBT가 없는 차량은 같은 ADASIS 프로토콜의 실제 안내 경로에 포함된 뚜렷한 좌·우회전을 사용합니다. 목적지 없는 예상 경로는 제외하며 재탐색·안내 종료·수신 만료 때 후보를 버립니다.
<!-- CARROT:SECTION:END BEHAVIOR -->
<!-- CARROT:SECTION:BEGIN USAGE -->
### 사용

관련 상위 설정과 안내 상태를 함께 확인하십시오. 기능을 켠 뒤 안내 방향·거리·목표속도를 먼저 확인하고, 예상과 다르면 끄십시오.
<!-- CARROT:SECTION:END USAGE -->
<!-- CARROT:SECTION:BEGIN REFERENCE -->
### 참고

ADASIS 보조 입력은 일반 도로의 45~135도 회전에 한정하며, 완만한 분기·유턴·복합 교차로·회전교차로는 추정하지 않습니다. 새 후보는 1초 확인하고 통과 후 최대 35m·8초까지만 유지합니다. 기존 TBT 수신 후 통신이 끊겨도 이 보조 입력으로 전환하지 않습니다.

순정 전체 경로를 복원하지 않으며 기존 ATC의 조향·차선변경 조건을 따릅니다. 실차 CAN 수신과 주행 검증은 별도입니다. [안내](https://github.com/ajouatom/openpilot/blob/carrot-wip/docs/user/ko/lane-change.md).
<!-- CARROT:SECTION:END REFERENCE -->
<!-- CARROT:MANUAL:END VehicleNaviRouteDrive -->

<!-- CARROT:SETTING:END VehicleNaviRouteDrive -->

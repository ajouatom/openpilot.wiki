<!-- CARROT:GENERATED schema="1" locale="ko" group="VNAVI_TBT" param="VehicleNaviRouteDrive" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# vNAVI 경로주행

**메뉴:** 주행 제어 \> 순정 내비 (vNAVI) \> TBT · ATC 연동

---

<!-- CARROT:SETTING:BEGIN VehicleNaviRouteDrive -->
<a id="VehicleNaviRouteDrive"></a>

## vNAVI 경로주행

`VehicleNaviRouteDrive`

호환되는 순정 TBT를 ATC와 지도 도로로 구성한 주변 경로에 사용합니다. 기본 꺼짐이며 외부 내비가 우선합니다. 현대·기아 CAN-FD는 차종명 제한 없이 유효한 24바이트 TBT를 받으며, 없거나 형식이 다르면 동작하지 않습니다. 순정 내비의 전체 경로를 가져오는 기능은 아닙니다.

<!-- CARROT:AUTO:BEGIN VehicleNaviRouteDrive -->
<!-- CARROT:AUTO:SOURCE facts="2f51ab4ef8c68bf27d479ed8f75ea8424e8c1b646164d64c16c9df6053eeffe7" semantic="89e87d7476b94325502d2c4a58874de5de23cff6022c44197c5b36fec812e9e1" review="current" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **종류:** 토글
- **기본값:** `0`
- **범위:** `0` ~ `1`
- **메뉴:** 주행 제어 \> 순정 내비 (vNAVI) \> TBT · ATC 연동
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END VehicleNaviRouteDrive -->

<!-- CARROT:MANUAL:BEGIN VehicleNaviRouteDrive -->
<!-- CARROT:REVIEW reviewed-for="89e87d7476b94325502d2c4a58874de5de23cff6022c44197c5b36fec812e9e1" reviewed-at="2026-12-08T00:00:00+09:00" -->
<!-- CARROT:SECTION:BEGIN BEHAVIOR -->
### 동작

호환되는 순정 TBT를 ATC와 지도 도로로 구성한 주변 경로에 사용합니다. 기본 꺼짐이며 외부 내비가 우선합니다. 현대·기아 CAN-FD는 차종명 제한 없이 유효한 24바이트 TBT를 받으며, 없거나 형식이 다르면 동작하지 않습니다. 순정 내비의 전체 경로를 가져오는 기능은 아닙니다.
<!-- CARROT:SECTION:END BEHAVIOR -->
<!-- CARROT:SECTION:BEGIN USAGE -->
### 사용

관련 상위 설정과 안내 상태를 함께 확인하십시오. 기능을 켠 뒤 안내 방향·거리·목표속도를 먼저 확인하고, 예상과 다르면 끄십시오.
<!-- CARROT:SECTION:END USAGE -->
<!-- CARROT:SECTION:BEGIN REFERENCE -->
### 참고

실차 CAN 수신과 실제 주행 검증은 별도입니다. [참고](https://github.com/ajouatom/openpilot/blob/carrot-wip/docs/user/ko/lane-change.md).
<!-- CARROT:SECTION:END REFERENCE -->
<!-- CARROT:MANUAL:END VehicleNaviRouteDrive -->

<!-- CARROT:SETTING:END VehicleNaviRouteDrive -->

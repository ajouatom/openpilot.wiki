<!-- CARROT:GENERATED schema="1" locale="ko" group="VNAVI_SETTINGS" param="VehicleNaviAtcSeparateSettings" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# vNAVI 전용 ATC 설정 사용

**메뉴:** ATC · 자동회전 \> 순정 내비 ATC \> ATC 설정 출처

---

<!-- CARROT:SETTING:BEGIN VehicleNaviAtcSeparateSettings -->
<a id="VehicleNaviAtcSeparateSettings"></a>

## vNAVI 전용 ATC 설정 사용

`VehicleNaviAtcSeparateSettings`

켜면 아래 TBT·ATC 섹션의 vNAVI 전용 값을 사용합니다. 끄면 당근내비의 ATC 설정을 따릅니다. 순정 내비 경로 사용 여부는 vNAVI 경로주행에서 조절합니다.

<!-- CARROT:AUTO:BEGIN VehicleNaviAtcSeparateSettings -->
<!-- CARROT:AUTO:SOURCE facts="8033220791f7d883f63bd5deedfc41d1482c26f9a3a543d2a09062021b319ba6" semantic="c01f523b5c5a9a93dec28b6031752d3b25edd0cdce0ea8ee56ff812fe5924779" review="current" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **종류:** 토글
- **기본값:** `0`
- **범위:** `0` ~ `1`
- **메뉴:** ATC · 자동회전 \> 순정 내비 ATC \> ATC 설정 출처
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END VehicleNaviAtcSeparateSettings -->

<!-- CARROT:MANUAL:BEGIN VehicleNaviAtcSeparateSettings -->
<!-- CARROT:REVIEW reviewed-for="c01f523b5c5a9a93dec28b6031752d3b25edd0cdce0ea8ee56ff812fe5924779" reviewed-at="2026-12-08T00:00:00+09:00" -->
<!-- CARROT:SECTION:BEGIN BEHAVIOR -->
### 동작

켜면 아래 TBT·ATC 섹션의 vNAVI 전용 값을 사용합니다. 끄면 당근내비의 ATC 설정을 따릅니다. 순정 내비 경로 사용 여부는 vNAVI 경로주행에서 조절합니다.
<!-- CARROT:SECTION:END BEHAVIOR -->
<!-- CARROT:SECTION:BEGIN USAGE -->
### 사용

관련 상위 설정과 안내 상태를 함께 확인하십시오. 기능을 켠 뒤 안내 방향·거리·목표속도를 먼저 확인하고, 예상과 다르면 끄십시오.
<!-- CARROT:SECTION:END USAGE -->
<!-- CARROT:SECTION:BEGIN REFERENCE -->
### 참고

실차 CAN 수신과 실제 주행 검증은 별도입니다. [참고](https://github.com/ajouatom/openpilot/blob/carrot-wip/docs/user/ko/speed-deceleration.md).
<!-- CARROT:SECTION:END REFERENCE -->
<!-- CARROT:MANUAL:END VehicleNaviAtcSeparateSettings -->

<!-- CARROT:SETTING:END VehicleNaviAtcSeparateSettings -->

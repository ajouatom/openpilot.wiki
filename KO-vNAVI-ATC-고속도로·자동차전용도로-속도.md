<!-- CARROT:GENERATED schema="1" locale="ko" group="VNAVI_TBT" param="VehicleNaviAtcHighwaySpeed" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# vNAVI ATC 고속도로·자동차전용도로 속도

**메뉴:** ATC · 자동회전 \> 순정 내비 ATC \> TBT · ATC 연동

---

<!-- CARROT:SETTING:BEGIN VehicleNaviAtcHighwaySpeed -->
<a id="VehicleNaviAtcHighwaySpeed"></a>

## vNAVI ATC 고속도로·자동차전용도로 속도

`VehicleNaviAtcHighwaySpeed`

고속도로·자동차전용도로의 회전·분기 목표속도를 설정함. 0: 기존 속도 설정 사용

<!-- CARROT:AUTO:BEGIN VehicleNaviAtcHighwaySpeed -->
<!-- CARROT:AUTO:SOURCE facts="46d1c17a076374e0e9083cc0afbaaf4553393c0452f2cd21eea063aab4a6f5bf" semantic="19e25737b4a157711c33243e83328d8b50c94c2874bee060dea58347af988956" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **종류:** 숫자
- **기본값:** `0km/h`
- **범위:** `0km/h` ~ `120km/h`
- **변경 단위:** `5`
- **표시 단위:** `km/h`
- **메뉴:** ATC · 자동회전 \> 순정 내비 ATC \> TBT · ATC 연동
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END VehicleNaviAtcHighwaySpeed -->

<!-- CARROT:MANUAL:BEGIN VehicleNaviAtcHighwaySpeed -->
<!-- CARROT:REVIEW reviewed-for="ecf917dc8b785c71270d8fd2076707ec3705c1e74c2c8cda7a4e9e6b5fb20cc0" reviewed-at="2026-12-08T00:00:00+09:00" -->
<!-- CARROT:SECTION:BEGIN BEHAVIOR -->
### 동작

확인된 고속도로·자동차전용도로에서 ATC 회전·분기 목표속도에 적용합니다. 0은 기존 속도 설정을 따릅니다.
<!-- CARROT:SECTION:END BEHAVIOR -->
<!-- CARROT:SECTION:BEGIN USAGE -->
### 사용

vNAVI 경로주행과 vNAVI 전용 설정을 켠 경우에 적용합니다. 전용 설정이 꺼져 있으면 당근내비 ATC 값을 사용합니다. 변경 후 실제 안내와 동작을 확인하십시오.
<!-- CARROT:SECTION:END USAGE -->
<!-- CARROT:SECTION:BEGIN REFERENCE -->
### 참고

실차 CAN 수신과 실제 주행 검증은 별도입니다. [참고](https://github.com/ajouatom/openpilot/blob/carrot-wip/docs/user/ko/speed-deceleration.md).
<!-- CARROT:SECTION:END REFERENCE -->
<!-- CARROT:MANUAL:END VehicleNaviAtcHighwaySpeed -->

<!-- CARROT:SETTING:END VehicleNaviAtcHighwaySpeed -->

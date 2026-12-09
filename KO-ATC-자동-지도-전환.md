<!-- CARROT:GENERATED schema="1" locale="ko" group="VNAVI_TBT" param="VehicleNaviAtcMapChange" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# ATC 자동 지도 전환

**메뉴:** ATC · 자동회전 \> 순정 내비 ATC \> TBT · ATC 연동

---

<!-- CARROT:SETTING:BEGIN VehicleNaviAtcMapChange -->
<a id="VehicleNaviAtcMapChange"></a>

## ATC 자동 지도 전환

`VehicleNaviAtcMapChange`

ATC 작동시 자동맵전환

<!-- CARROT:AUTO:BEGIN VehicleNaviAtcMapChange -->
<!-- CARROT:AUTO:SOURCE facts="9d1f14e6f5ae9f45d6573a9a772fcebc7204728fffa97cfc7eeac654cce6894a" semantic="32820db617dd772645bc3efd3816db50b157350fd7a06db7d4aa3b38f4736e4e" review="current" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **종류:** 토글
- **기본값:** `0`
- **범위:** `0` ~ `1`
- **메뉴:** ATC · 자동회전 \> 순정 내비 ATC \> TBT · ATC 연동
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END VehicleNaviAtcMapChange -->

<!-- CARROT:MANUAL:BEGIN VehicleNaviAtcMapChange -->
<!-- CARROT:REVIEW reviewed-for="32820db617dd772645bc3efd3816db50b157350fd7a06db7d4aa3b38f4736e4e" reviewed-at="2026-12-08T00:00:00+09:00" -->
<!-- CARROT:SECTION:BEGIN BEHAVIOR -->
### 동작

켜면 ATC 안내에 맞춰 지도 표시 전환을 요청합니다. 끄면 이 자동 표시 전환을 하지 않으며 조향이나 감속 모드를 켜는 설정은 아닙니다.
<!-- CARROT:SECTION:END BEHAVIOR -->
<!-- CARROT:SECTION:BEGIN USAGE -->
### 사용

vNAVI 경로주행과 vNAVI 전용 설정을 켠 경우에 적용합니다. 전용 설정이 꺼져 있으면 당근내비 ATC 값을 사용합니다. 변경 후 실제 안내와 동작을 확인하십시오.
<!-- CARROT:SECTION:END USAGE -->
<!-- CARROT:SECTION:BEGIN REFERENCE -->
### 참고

실차 CAN 수신과 실제 주행 검증은 별도입니다. [참고](https://github.com/ajouatom/openpilot/blob/carrot-wip/docs/user/ko/speed-deceleration.md).
<!-- CARROT:SECTION:END REFERENCE -->
<!-- CARROT:MANUAL:END VehicleNaviAtcMapChange -->

<!-- CARROT:SETTING:END VehicleNaviAtcMapChange -->

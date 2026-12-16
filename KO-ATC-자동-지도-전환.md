<!-- CARROT:GENERATED schema="1" locale="ko" group="VNAVI_TBT" param="VehicleNaviAtcMapChange" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# ATC 자동 지도 전환

**메뉴:** ATC · 자동회전 \> 순정 내비 ATC \> TBT · ATC 연동

---

<!-- CARROT:SETTING:BEGIN VehicleNaviAtcMapChange -->
<a id="VehicleNaviAtcMapChange"></a>

## ATC 자동 지도 전환

`VehicleNaviAtcMapChange`

ATC 작동 시 지도로 자동 전환함.

<!-- CARROT:AUTO:BEGIN VehicleNaviAtcMapChange -->
<!-- CARROT:AUTO:SOURCE facts="58b1a71bef7f80a6cd3502ada9a1b808ab858af9dce5f45fb7c68a0a34d6127a" semantic="e1041c74abefddc4c5aff32303494b8f5d38590906ef16871523d0c52eeaafca" review="needs_review" -->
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

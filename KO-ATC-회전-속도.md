<!-- CARROT:GENERATED schema="1" locale="ko" group="VNAVI_TBT" param="VehicleNaviAtcTurnSpeed" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# ATC 회전 속도

**메뉴:** ATC · 자동회전 \> 순정 내비 ATC \> TBT · ATC 연동

---

<!-- CARROT:SETTING:BEGIN VehicleNaviAtcTurnSpeed -->
<a id="VehicleNaviAtcTurnSpeed"></a>

## ATC 회전 속도

`VehicleNaviAtcTurnSpeed`

회전 시 목표속도를 설정함. 0: 사용 안 함

<!-- CARROT:AUTO:BEGIN VehicleNaviAtcTurnSpeed -->
<!-- CARROT:AUTO:SOURCE facts="45200bdb24a427be02a2c2c7c960fc942806ccf0e26442f872a02d1ba9cd1c3f" semantic="d1f1bac7c9ea51d0d1e57b6891e5330fcb0b701c4a3c283f52cd7261b19daba6" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **종류:** 숫자
- **기본값:** `20km/h`
- **범위:** `0km/h` ~ `100km/h`
- **변경 단위:** `5`
- **표시 단위:** `km/h`
- **메뉴:** ATC · 자동회전 \> 순정 내비 ATC \> TBT · ATC 연동
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END VehicleNaviAtcTurnSpeed -->

<!-- CARROT:MANUAL:BEGIN VehicleNaviAtcTurnSpeed -->
<!-- CARROT:REVIEW reviewed-for="57eb983725480aec4a10f3c177f8a0945723bb9905cbdbbdfd08c671e37a68d9" reviewed-at="2026-12-08T00:00:00+09:00" -->
<!-- CARROT:SECTION:BEGIN BEHAVIOR -->
### 동작

회전 시 목표속도를 정합니다. 높이면 더 빠르게, 낮추면 더 느리게 회전하도록 요청하며 0은 이 속도 설정을 사용하지 않습니다.
<!-- CARROT:SECTION:END BEHAVIOR -->
<!-- CARROT:SECTION:BEGIN USAGE -->
### 사용

vNAVI 경로주행과 vNAVI 전용 설정을 켠 경우에 적용합니다. 전용 설정이 꺼져 있으면 당근내비 ATC 값을 사용합니다. 변경 후 실제 안내와 동작을 확인하십시오.
<!-- CARROT:SECTION:END USAGE -->
<!-- CARROT:SECTION:BEGIN REFERENCE -->
### 참고

실차 CAN 수신과 실제 주행 검증은 별도입니다. [참고](https://github.com/ajouatom/openpilot/blob/carrot-wip/docs/user/ko/speed-deceleration.md).
<!-- CARROT:SECTION:END REFERENCE -->
<!-- CARROT:MANUAL:END VehicleNaviAtcTurnSpeed -->

<!-- CARROT:SETTING:END VehicleNaviAtcTurnSpeed -->

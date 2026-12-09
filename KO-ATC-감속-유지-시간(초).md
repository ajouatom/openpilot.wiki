<!-- CARROT:GENERATED schema="1" locale="ko" group="VNAVI_TBT" param="VehicleNaviAtcTurnEnd" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# ATC 감속 유지 시간(초)

**메뉴:** ATC · 자동회전 \> 순정 내비 ATC \> TBT · ATC 연동

---

<!-- CARROT:SETTING:BEGIN VehicleNaviAtcTurnEnd -->
<a id="VehicleNaviAtcTurnEnd"></a>

## ATC 감속 유지 시간(초)

`VehicleNaviAtcTurnEnd`

NOO완료 시간거리(속도\*시간)

<!-- CARROT:AUTO:BEGIN VehicleNaviAtcTurnEnd -->
<!-- CARROT:AUTO:SOURCE facts="4626c03262a46ca3e7fdd5cfde7068ce0237bc3d5343946b8fece04861ab4af1" semantic="f89d0e30a1a4cc50918448fc738c5aeb4fd663adc5060e25a1416b829629c3bb" review="current" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **종류:** 숫자
- **기본값:** `6`
- **범위:** `0` ~ `30`
- **변경 단위:** `1`
- **메뉴:** ATC · 자동회전 \> 순정 내비 ATC \> TBT · ATC 연동
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END VehicleNaviAtcTurnEnd -->

<!-- CARROT:MANUAL:BEGIN VehicleNaviAtcTurnEnd -->
<!-- CARROT:REVIEW reviewed-for="f89d0e30a1a4cc50918448fc738c5aeb4fd663adc5060e25a1416b829629c3bb" reviewed-at="2026-12-08T00:00:00+09:00" -->
<!-- CARROT:SECTION:BEGIN BEHAVIOR -->
### 동작

차속과 시간을 곱해 ATC 감속 완료 여유 거리를 정합니다. 높이면 더 일찍 목표속도에 도달하도록 요청하고, 낮추면 회전에 더 가까워진 뒤 완료합니다.
<!-- CARROT:SECTION:END BEHAVIOR -->
<!-- CARROT:SECTION:BEGIN USAGE -->
### 사용

vNAVI 경로주행과 vNAVI 전용 설정을 켠 경우에 적용합니다. 전용 설정이 꺼져 있으면 당근내비 ATC 값을 사용합니다. 변경 후 실제 안내와 동작을 확인하십시오.
<!-- CARROT:SECTION:END USAGE -->
<!-- CARROT:SECTION:BEGIN REFERENCE -->
### 참고

실차 CAN 수신과 실제 주행 검증은 별도입니다. [참고](https://github.com/ajouatom/openpilot/blob/carrot-wip/docs/user/ko/speed-deceleration.md).
<!-- CARROT:SECTION:END REFERENCE -->
<!-- CARROT:MANUAL:END VehicleNaviAtcTurnEnd -->

<!-- CARROT:SETTING:END VehicleNaviAtcTurnEnd -->

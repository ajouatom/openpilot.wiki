<!-- CARROT:GENERATED schema="1" locale="ko" group="VNAVI_CURVE" param="VehicleNaviJunctionAssist" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# 차량 내비 분기·합류부 주행 보조

**메뉴:** 주행 제어 \> 순정 내비 (vNAVI) \> 커브·램프·분기

---

<!-- CARROT:SETTING:BEGIN VehicleNaviJunctionAssist -->
<a id="VehicleNaviJunctionAssist"></a>

## 차량 내비 분기·합류부 주행 보조

`VehicleNaviJunctionAssist`

외부 내비가 연결되지 않고 순정 내비가 확인한 분기·합류 지점이 300m 이내일 때, 36km/h를 넘으면 최대 가속을 0.8m/s²로 제한합니다. 가속 페달을 밟으면 해제합니다. 차로변경이나 자동 추월 기능은 추가하지 않습니다.

<!-- CARROT:AUTO:BEGIN VehicleNaviJunctionAssist -->
<!-- CARROT:AUTO:SOURCE facts="1f31c71dafbd9b19e89bf00a0af41921dc387b05efd096f96ecc5f5f592f1368" semantic="af8d63142093f468ba2da5049bd36818d6ccbb3f8111c7ec479ab8db3f336aa5" review="current" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **종류:** 토글
- **기본값:** `0`
- **범위:** `0` ~ `1`
- **메뉴:** 주행 제어 \> 순정 내비 (vNAVI) \> 커브·램프·분기
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END VehicleNaviJunctionAssist -->

<!-- CARROT:MANUAL:BEGIN VehicleNaviJunctionAssist -->
<!-- CARROT:REVIEW reviewed-for="af8d63142093f468ba2da5049bd36818d6ccbb3f8111c7ec479ab8db3f336aa5" reviewed-at="2026-11-27T03:38:19Z" -->
<!-- CARROT:SECTION:BEGIN BEHAVIOR -->
### 동작

켜면 순정 내비가 확인한 가까운 분기·합류에서 가속 상한을 낮춥니다. 끄거나 가속 페달을 밟으면 이 제한을 해제합니다.
<!-- CARROT:SECTION:END BEHAVIOR -->

<!-- CARROT:SECTION:BEGIN USAGE -->
### 사용

커브 감속 스위치와 별도로 사용합니다. 외부 내비 연결 중이거나 순정 내비·도로 정보가 유효하지 않으면 적용하지 않습니다.
<!-- CARROT:SECTION:END USAGE -->

<!-- CARROT:SECTION:BEGIN REFERENCE -->
### 참고

분기·합류를 이유로 차로변경이나 자동 추월을 시작하거나 취소하는 기능은 아닙니다.
<!-- CARROT:SECTION:END REFERENCE -->

<!-- CARROT:MANUAL:END VehicleNaviJunctionAssist -->

<!-- CARROT:SETTING:END VehicleNaviJunctionAssist -->

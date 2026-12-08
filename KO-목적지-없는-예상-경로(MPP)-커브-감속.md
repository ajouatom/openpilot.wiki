<!-- CARROT:GENERATED schema="1" locale="ko" group="VNAVI_CURVE" param="VehicleNaviCurveMppControl" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# 목적지 없는 예상 경로(MPP) 커브 감속

**메뉴:** 주행 제어 \> 순정 내비 (vNAVI) \> 커브·램프·분기

---

<!-- CARROT:SETTING:BEGIN VehicleNaviCurveMppControl -->
<a id="VehicleNaviCurveMppControl"></a>

## 목적지 없는 예상 경로(MPP) 커브 감속

`VehicleNaviCurveMppControl`

차량 내비 커브 감속을 켠 상태에서 목적지가 없는 예상 경로에도 감속을 허용합니다. 끄면 목적지 안내 경로에만 적용합니다. 고속도로·램프 및 경로 유효 조건은 계속 적용됩니다.

<!-- CARROT:AUTO:BEGIN VehicleNaviCurveMppControl -->
<!-- CARROT:AUTO:SOURCE facts="b6ea79664f8f553743a6189b79f53966a71e61ed869d9c0ba9f8b3a0ea986f5f" semantic="f2bc892c64eb962d067a221b6525848640d49c1862ae2671480f736fcd7770e8" review="current" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **종류:** 토글
- **기본값:** `1`
- **범위:** `0` ~ `1`
- **메뉴:** 주행 제어 \> 순정 내비 (vNAVI) \> 커브·램프·분기
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END VehicleNaviCurveMppControl -->

<!-- CARROT:MANUAL:BEGIN VehicleNaviCurveMppControl -->
<!-- CARROT:REVIEW reviewed-for="f2bc892c64eb962d067a221b6525848640d49c1862ae2671480f736fcd7770e8" reviewed-at="2026-11-27T03:38:19Z" -->
<!-- CARROT:SECTION:BEGIN BEHAVIOR -->
### 동작

켜면 목적지가 없는 예상 경로도 허용합니다. 끄면 목적지 안내 경로의 커브만 사용합니다.
<!-- CARROT:SECTION:END BEHAVIOR -->

<!-- CARROT:SECTION:BEGIN USAGE -->
### 사용

차량 내비 커브 감속 제어를 먼저 켜야 합니다. 경로를 확인할 수 없으면 어느 상태에서도 감속하지 않습니다.
<!-- CARROT:SECTION:END USAGE -->

<!-- CARROT:SECTION:BEGIN REFERENCE -->
### 참고

예상 경로는 실제 진출 의사를 뜻하지 않습니다. 램프는 별도의 방향 확인 조건을 만족해야 합니다.
<!-- CARROT:SECTION:END REFERENCE -->

<!-- CARROT:MANUAL:END VehicleNaviCurveMppControl -->

<!-- CARROT:SETTING:END VehicleNaviCurveMppControl -->

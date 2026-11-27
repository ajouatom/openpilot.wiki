<!-- CARROT:GENERATED schema="1" locale="ko" group="SPEED_CURVE" param="VehicleNaviCurveMppControl" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# 목적지 없는 예상 경로(MPP) 커브 감속

**메뉴:** 주행 제어 \> 속도·감속 \> 커브·턴

---

<!-- CARROT:SETTING:BEGIN VehicleNaviCurveMppControl -->
<a id="VehicleNaviCurveMppControl"></a>

## 목적지 없는 예상 경로(MPP) 커브 감속

`VehicleNaviCurveMppControl`

차량 내비 커브 감속을 켠 상태에서 목적지가 없는 예상 경로에도 감속을 허용합니다. 끄면 목적지 안내 경로에만 적용합니다. 고속도로·램프 및 경로 유효 조건은 계속 적용됩니다.

<!-- CARROT:AUTO:BEGIN VehicleNaviCurveMppControl -->
<!-- CARROT:AUTO:SOURCE facts="a6e9030adaed6073f9d0c1d2d52bb0e98e8d171d47ebee740d4cfb37f37a4192" semantic="f2bc892c64eb962d067a221b6525848640d49c1862ae2671480f736fcd7770e8" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **종류:** 토글
- **기본값:** `1`
- **범위:** `0` ~ `1`
- **메뉴:** 주행 제어 \> 속도·감속 \> 커브·턴
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END VehicleNaviCurveMppControl -->

<!-- CARROT:MANUAL:BEGIN VehicleNaviCurveMppControl -->
<!-- CARROT:REVIEW reviewed-for="f2bc892c64eb962d067a221b6525848640d49c1862ae2671480f736fcd7770e8" reviewed-at="2026-11-27T04:00:00Z" -->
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

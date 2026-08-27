<!-- CARROT:GENERATED schema="1" locale="ko" group="SPEED_CURVE" param="VehicleNaviCurveMppControl" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# 목적지 없는 예상 경로 커브 감속

**메뉴:** 주행 제어 \> 속도·감속 \> 커브·턴

---

<!-- CARROT:SETTING:BEGIN VehicleNaviCurveMppControl -->
<a id="VehicleNaviCurveMppControl"></a>

## 목적지 없는 예상 경로 커브 감속

`VehicleNaviCurveMppControl`

목적지를 탐색하지 않은 상태의 MPP(가장 가능성 높은 예상 경로) 곡률도 감속에 사용합니다. 교차로나 분기점에서 실제 진행 경로와 예상 경로가 다르면 불필요하게 감속할 수 있으므로 주의하세요. 주행 중 변경하면 즉시 적용됩니다.

<!-- CARROT:AUTO:BEGIN VehicleNaviCurveMppControl -->
<!-- CARROT:AUTO:SOURCE facts="c28f0e06b30f1b2354535afc633994b7d3316e71dcd56a45a97947cab39cb721" semantic="c12982224ff5c350510c6ef0a84c3570e0ca8ffecb21fe3c54a0b894579e87dd" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **종류:** 토글
- **기본값:** `0`
- **범위:** `0` ~ `1`
- **메뉴:** 주행 제어 \> 속도·감속 \> 커브·턴
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END VehicleNaviCurveMppControl -->

<!-- CARROT:MANUAL:BEGIN VehicleNaviCurveMppControl -->
<!-- CARROT:REVIEW reviewed-for="" -->
<!-- CARROT:MANUAL:END VehicleNaviCurveMppControl -->

<!-- CARROT:SETTING:END VehicleNaviCurveMppControl -->

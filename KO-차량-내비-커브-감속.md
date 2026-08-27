<!-- CARROT:GENERATED schema="1" locale="ko" group="SPEED_CURVE" param="VehicleNaviCurveControl" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# 차량 내비 커브 감속

**메뉴:** 주행 제어 \> 속도·감속 \> 커브·턴

---

<!-- CARROT:SETTING:BEGIN VehicleNaviCurveControl -->
<a id="VehicleNaviCurveControl"></a>

## 차량 내비 커브 감속

`VehicleNaviCurveControl`

차량 순정 내비 CAN의 0x4BA 전방 곡률 프로파일로 커브 안전속도를 계산하여 자동 감속에 반영합니다. 기본적으로 목적지 탐색 경로(0x4B9 CalculatedRoute)에서만 적용합니다. 실험 기능이므로 검증된 차량에서만 사용하세요.

<!-- CARROT:AUTO:BEGIN VehicleNaviCurveControl -->
<!-- CARROT:AUTO:SOURCE facts="57b76e20c783fe48fec4e33b55b5b08b7794d0d148fd0fb186fc6d0732bb3019" semantic="a627f0c7068330878882447d2b0c5063fa025d3104d7f6229999205b1f2c9ff3" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **종류:** 토글
- **기본값:** `0`
- **범위:** `0` ~ `1`
- **메뉴:** 주행 제어 \> 속도·감속 \> 커브·턴
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END VehicleNaviCurveControl -->

<!-- CARROT:MANUAL:BEGIN VehicleNaviCurveControl -->
<!-- CARROT:REVIEW reviewed-for="" -->
<!-- CARROT:MANUAL:END VehicleNaviCurveControl -->

<!-- CARROT:SETTING:END VehicleNaviCurveControl -->

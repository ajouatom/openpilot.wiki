<!-- CARROT:GENERATED schema="1" locale="ko" group="VEH_RADAR" param="CarrotRadarMode" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# 당근레이더모드

**메뉴:** 차량·하드웨어 \> 레이더

---

<!-- CARROT:SETTING:BEGIN CarrotRadarMode -->
<a id="CarrotRadarMode"></a>

## 당근레이더모드

`CarrotRadarMode`

켜면 전방·코너 레이더로 차량의 움직임을 계속 추적해 끼어드는 차량을 감지하고, 카메라 영상과 레이더 정보를 당근레이더만의 새로운 방식으로 맞춰 앞차를 선택합니다. 코너 레이더와 레이더 트랙 기능이 모두 없는 차량에서는 기존 방식과 동일하게 동작합니다. 차량의 가감속 동작이 달라질 수 있으므로 검증된 차량에서만 사용하세요. 변경 후 현재 주행을 끝내고 차량을 재시동하거나 기기를 재부팅해야 적용됩니다.

<!-- CARROT:AUTO:BEGIN CarrotRadarMode -->
<!-- CARROT:AUTO:SOURCE facts="718e45ef401c936770eef2178f6a4a4352b181d3e88743739d5682f438f9fab3" semantic="9661db6bf89f3c2ba20eaffcf435ba6d8b1d0541244a5c1fe6c25c6415955202" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **종류:** 토글
- **기본값:** `0`
- **범위:** `0` ~ `1`
- **메뉴:** 차량·하드웨어 \> 레이더
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END CarrotRadarMode -->

<!-- CARROT:MANUAL:BEGIN CarrotRadarMode -->
<!-- CARROT:REVIEW reviewed-for="" -->
<!-- CARROT:MANUAL:END CarrotRadarMode -->

<!-- CARROT:SETTING:END CarrotRadarMode -->

<!-- CARROT:GENERATED schema="1" locale="ko" group="SPEED_BUMP" param="AutoNaviSpeedBumpEndDistance" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# 방지턱 감속 조기 종료 거리(200cm)

**메뉴:** 주행 제어 \> 속도·감속 \> 방지턱

---

<!-- CARROT:SETTING:BEGIN AutoNaviSpeedBumpEndDistance -->
<a id="AutoNaviSpeedBumpEndDistance"></a>

## 방지턱 감속 조기 종료 거리(200cm)

`AutoNaviSpeedBumpEndDistance`

차량 순정 내비 또는 Carrot Navi가 보낸 방지턱의 남은 거리가 이 값 이하가 되면 방지턱 감속 제한을 먼저 해제합니다. 저장값과 표시 단위는 cm이며 0은 수신 지점까지 유지합니다. 지도상 방지턱 위치가 실제 위치보다 뒤에 있을 때 통과 후 속도 복원이 늦는 현상을 보정합니다. 값을 너무 크게 설정하면 실제 방지턱 전에 가속할 수 있습니다.

<!-- CARROT:AUTO:BEGIN AutoNaviSpeedBumpEndDistance -->
<!-- CARROT:AUTO:SOURCE facts="5a8e982c4e550b505277f66a378904f9236312bea90bb70cf36559e1903e1d1e" semantic="6f19ea865948f3c3439908f41e40ef9d89efa9193114f71ca6de403d9ed4e4f6" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **종류:** 숫자
- **기본값:** `200cm`
- **범위:** `0cm` ~ `5000cm`
- **변경 단위:** `10`
- **표시 단위:** `cm`
- **메뉴:** 주행 제어 \> 속도·감속 \> 방지턱
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END AutoNaviSpeedBumpEndDistance -->

<!-- CARROT:MANUAL:BEGIN AutoNaviSpeedBumpEndDistance -->
<!-- CARROT:REVIEW reviewed-for="" -->
<!-- CARROT:MANUAL:END AutoNaviSpeedBumpEndDistance -->

<!-- CARROT:SETTING:END AutoNaviSpeedBumpEndDistance -->

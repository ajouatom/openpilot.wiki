<!-- CARROT:GENERATED schema="1" locale="ko" group="STEER_LANECHANGE" param="ShareData" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# ONNX 차선·BSD 인식

**메뉴:** 주행 제어 \> 차량 조향 \> 차로 변경 (자동 턴)

---

<!-- CARROT:SETTING:BEGIN ShareData -->
<a id="ShareData"></a>

## ONNX 차선·BSD 인식

`ShareData`

켜면 comma 장치에서 실선·점선과 카메라 사각지대를 인식합니다. BSD는 30~120km/h, 차로 변경 방향 지정, 대상 차로 폭 3m 이상일 때 해당 방향만 검사합니다. 끄면 비전 서비스가 중지되며 차량 자체 BSD는 유지됩니다. mici에는 차선 종류·처리 시간과 BSD 상태가 표시됩니다.

<!-- CARROT:AUTO:BEGIN ShareData -->
<!-- CARROT:AUTO:SOURCE facts="03e5cf8872f6dcaad5d24384ac27b2233569c09f65fdc3afa6f0f26813ff1ba7" semantic="a67663a83cbf6b512d805363503b54993ba9ef957d82be9a436632fd3871df50" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **종류:** 토글
- **기본값:** `0`
- **범위:** `0` ~ `1`
- **메뉴:** 주행 제어 \> 차량 조향 \> 차로 변경 (자동 턴)
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END ShareData -->

<!-- CARROT:MANUAL:BEGIN ShareData -->
<!-- CARROT:REVIEW reviewed-for="" -->
<!-- CARROT:MANUAL:END ShareData -->

<!-- CARROT:SETTING:END ShareData -->

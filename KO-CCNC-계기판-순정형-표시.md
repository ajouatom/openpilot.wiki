<!-- CARROT:GENERATED schema="1" locale="ko" group="VEH_CANFD" param="CcncClusterDisplay" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# CCNC 계기판 순정형 표시

**메뉴:** 차량·하드웨어 \> CANFD·HDA

---

<!-- CARROT:SETTING:BEGIN CcncClusterDisplay -->
<a id="CcncClusterDisplay"></a>

## CCNC 계기판 순정형 표시

`CcncClusterDisplay`

지원 차량의 CCNC 계기판에 차선·조향 상태·앞차 간격·경고를 순정 방식으로 표시함. 표시 항목은 차종에 따라 다름.

<!-- CARROT:AUTO:BEGIN CcncClusterDisplay -->
<!-- CARROT:AUTO:SOURCE facts="0c9a4b75fc298258b6386bf9690e637bb60d5470dd90a2576eb4b698e535dfa5" semantic="056f0f091ae1c9f01d86c440eaa47f827961d6f11e69cd47b837ff145a617ea9" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **종류:** 토글
- **기본값:** `0`
- **범위:** `0` ~ `1`
- **메뉴:** 차량·하드웨어 \> CANFD·HDA
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END CcncClusterDisplay -->

<!-- CARROT:MANUAL:BEGIN CcncClusterDisplay -->
<!-- CARROT:REVIEW reviewed-for="51f05ac1b11c155f7bc0190c1fc950a3b08c18761a77b6a68f9ed9e16b394137" reviewed-at="2026-11-16T08:00:00+09:00" -->
<!-- CARROT:SECTION:BEGIN BEHAVIOR -->
### 동작

켜면 CCNC 계기판에 차선 가시성, 조향 상태, 목표 차간 링과 연결·해제 안내 및 일부 경고를 표시합니다. 점선과 HDP 아이콘은 확인된 차종 목록을 따릅니다.
<!-- CARROT:SECTION:END BEHAVIOR -->

<!-- CARROT:SECTION:BEGIN USAGE -->
### 사용

카메라 SCC CAN-FD와 오픈파일럿 종방향 제어에서 적용됩니다. 순정 계기판 프레임 수신이 필요합니다.
<!-- CARROT:SECTION:END USAGE -->
<!-- CARROT:MANUAL:END CcncClusterDisplay -->

<!-- CARROT:SETTING:END CcncClusterDisplay -->

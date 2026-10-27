<!-- CARROT:GENERATED schema="1" locale="ko" group="BASIC_START" param="TeslaAutoTurnSignals" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# Tesla 자동 방향지시등

**메뉴:** 주행 제어 \> 시작·오토 \> 시작 동작

---

<!-- CARROT:SETTING:BEGIN TeslaAutoTurnSignals -->
<a id="TeslaAutoTurnSignals"></a>

## Tesla 자동 방향지시등

`TeslaAutoTurnSignals`

차량 CAN 버스와 유효한 실제 스토크 입력이 있는 Model 3/Y에서 기존 ATC 회전·차로변경 요청에 따라 방향지시등을 제어합니다. 운전자 조작을 우선하며 조향·출발 권한은 변경하지 않습니다. 기본 꺼짐, 변경 후 재부팅이 필요합니다. 실차 검증 전 일반 도로에서 사용하지 마세요.

<!-- CARROT:AUTO:BEGIN TeslaAutoTurnSignals -->
<!-- CARROT:AUTO:SOURCE facts="6dd33203dd6588ddc807e10f17992bfb2351f93415d003288d1b8b2c2f0ffdf5" semantic="0912f991df949c07965f756aeb9ad220d8f0c74259752c5a26e626eca1a077c8" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **종류:** 토글
- **기본값:** `0`
- **범위:** `0` ~ `1`
- **메뉴:** 주행 제어 \> 시작·오토 \> 시작 동작
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END TeslaAutoTurnSignals -->

<!-- CARROT:MANUAL:BEGIN TeslaAutoTurnSignals -->
<!-- CARROT:REVIEW reviewed-for="" -->
<!-- CARROT:MANUAL:END TeslaAutoTurnSignals -->

<!-- CARROT:SETTING:END TeslaAutoTurnSignals -->

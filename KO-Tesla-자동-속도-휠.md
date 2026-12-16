<!-- CARROT:GENERATED schema="1" locale="ko" group="TESLA_FEATURES" param="TeslaAutoSpeedLimit" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# Tesla 자동 속도 휠

**메뉴:** 주행 제어 \> Tesla 전용 \> Tesla 기능

---

<!-- CARROT:SETTING:BEGIN TeslaAutoSpeedLimit -->
<a id="TeslaAutoSpeedLimit"></a>

## Tesla 자동 속도 휠

`TeslaAutoSpeedLimit`

차량 제한속도에 맞춰 크루즈 설정속도를 한 단계씩 조절함. 수동 휠 조작 시 중지함. 추가 CAN·알파 종제어 필요. 전체 재시작 필요. 실차 미검증.

<!-- CARROT:AUTO:BEGIN TeslaAutoSpeedLimit -->
<!-- CARROT:AUTO:SOURCE facts="a80d92b931e30c46ebd68e4562d5b653d23abceceacba274e09c9404d0ff496c" semantic="83e3a059d8559b6c78cd8686c0aa2105a4c8f47ed43f0380812d8cc837edbadb" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **종류:** 토글
- **기본값:** `0`
- **범위:** `0` ~ `1`
- **메뉴:** 주행 제어 \> Tesla 전용 \> Tesla 기능
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END TeslaAutoSpeedLimit -->

<!-- CARROT:MANUAL:BEGIN TeslaAutoSpeedLimit -->
<!-- CARROT:REVIEW reviewed-for="7cf8d68622e7057fffed9a2c92aaa4cf80e187ea9e0f2dde2386de259b6ef2ef" -->
내비 감속 중에도 차량 DAS 제한속도를 따라 크루즈 설정속도를 조절합니다. 계기판 설정속도가 내비 감속 목표보다 높게 표시될 수 있지만 실제 주행 목표에는 기존 내비 제한을 계속 적용합니다. 내비가 시작되거나 끝나도 수동 휠 조작에 따른 중지를 해제하지 않으며, 차량의 속도 변경 응답을 기다리는 상태도 유지합니다.

기본 꺼짐과 추가 차량 CAN·alpha 종제어 조건은 그대로입니다. 설정 변경 후 전체 재시작해야 합니다.
<!-- CARROT:MANUAL:END TeslaAutoSpeedLimit -->

<!-- CARROT:SETTING:END TeslaAutoSpeedLimit -->

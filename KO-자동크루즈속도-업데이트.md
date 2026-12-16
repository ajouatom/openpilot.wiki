<!-- CARROT:GENERATED schema="1" locale="ko" group="BASIC_AUTOCRUISE" param="AutoGasSyncSpeed" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# 자동크루즈속도 업데이트

**메뉴:** 주행 제어 \> 시작·오토 \> 오토크루즈

---

<!-- CARROT:SETTING:BEGIN AutoGasSyncSpeed -->
<a id="AutoGasSyncSpeed"></a>

## 자동크루즈속도 업데이트

`AutoGasSyncSpeed`

가속페달로 설정속도를 넘으면 현재 속도로 설정속도를 갱신함.

<!-- CARROT:AUTO:BEGIN AutoGasSyncSpeed -->
<!-- CARROT:AUTO:SOURCE facts="002615357a8c58a5b62b4cdce01f2cc123600efde7dd0175ecc65b1a19f2c1ec" semantic="4933a220534a0fb1b00709a5f7d60cca8b0b9127760288d720dea4b64bf4ca94" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **종류:** 토글
- **기본값:** `0`
- **범위:** `0` ~ `1`
- **메뉴:** 주행 제어 \> 시작·오토 \> 오토크루즈
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END AutoGasSyncSpeed -->

<!-- CARROT:MANUAL:BEGIN AutoGasSyncSpeed -->
<!-- CARROT:REVIEW reviewed-for="b7d50e021ae02dfaf5a91c4919bed99b902eecbb6a56c177e5cbdc093c729db0" reviewed-at="2026-07-24T16:44:29+09:00" -->
<!-- CARROT:SECTION:BEGIN BEHAVIOR -->
### 동작

- **켜짐:** 가속 페달을 밟아 실제 속도가 크루즈 설정 속도보다 높아지면 설정 속도를 현재 속도까지 올립니다.
- **꺼짐:** 가속 페달 사용 후에도 기존 설정 속도를 유지합니다.
<!-- CARROT:SECTION:END BEHAVIOR -->

<!-- CARROT:SECTION:BEGIN USAGE -->
### 사용

같은 출발·가속 페달·선행차 조건에서 한 항목씩 변경하고, 크루즈 활성화 시점과 설정 속도를 확인합니다.
<!-- CARROT:SECTION:END USAGE -->
<!-- CARROT:MANUAL:END AutoGasSyncSpeed -->

<!-- CARROT:SETTING:END AutoGasSyncSpeed -->

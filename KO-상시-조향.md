<!-- CARROT:GENERATED schema="1" locale="ko" group="BASIC_START" param="AlwaysLateral" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# 상시 조향

**메뉴:** 주행 제어 \> 시작·오토 \> 시작 동작

---

<!-- CARROT:SETTING:BEGIN AlwaysLateral -->
<a id="AlwaysLateral"></a>

## 상시 조향

`AlwaysLateral`

크루즈가 켜져있지 않아도 조향제어를 허용합니다. 0: 끄기, 1: 켜기

<!-- CARROT:AUTO:BEGIN AlwaysLateral -->
<!-- CARROT:AUTO:SOURCE facts="ecec783ff8c574789fa0e15aa10cf918f4efa9dcc8267029a534bbc7a7b9fd65" semantic="38681f75ee63f695b5060214c5ba1cc0a756f2637ebb3b25e6a7f938d45d22b6" review="current" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **종류:** 토글
- **기본값:** `0`
- **범위:** `0` ~ `1`
- **메뉴:** 주행 제어 \> 시작·오토 \> 시작 동작
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END AlwaysLateral -->

<!-- CARROT:MANUAL:BEGIN AlwaysLateral -->
<!-- CARROT:REVIEW reviewed-for="38681f75ee63f695b5060214c5ba1cc0a756f2637ebb3b25e6a7f938d45d22b6" reviewed-at="2026-07-24T16:44:29+09:00" -->
<!-- CARROT:SECTION:BEGIN BEHAVIOR -->
### 동작

- **켜짐:** 전진 가능한 기어에서 조향 상태가 켜져 있으면, 크루즈가 비활성화되어도 차선 경로를 따라 조향할 수 있습니다.
- **꺼짐:** 주행 제어가 활성 상태일 때만 조향할 수 있습니다.

가속과 제동은 이 설정의 영향을 받지 않습니다.
<!-- CARROT:SECTION:END BEHAVIOR -->

<!-- CARROT:SECTION:BEGIN USAGE -->
### 사용

차량을 안전하게 정차한 상태에서 변경하고, 다음 주행 시작 시 조향·크루즈 상태가 의도대로 전환되는지 확인합니다.
<!-- CARROT:SECTION:END USAGE -->

<!-- CARROT:SECTION:BEGIN REFERENCE -->
### 참고

<!-- CARROT:NOTICE level="IMPORTANT" -->
> [!IMPORTANT]
> 이 설정은 조향 상태를 강제로 켜지 않습니다. 조향 상태가 꺼져 있으면 차량 버튼이나 자동 활성화 설정으로 먼저 켜야 합니다.
<!-- CARROT:NOTICE:END -->

정차·차량별 최소 조향 속도·조향 고장·운전자 조향으로 인한 일시 정지 조건에서는 조향 출력이 제한됩니다.
<!-- CARROT:SECTION:END REFERENCE -->
<!-- CARROT:MANUAL:END AlwaysLateral -->

<!-- CARROT:SETTING:END AlwaysLateral -->

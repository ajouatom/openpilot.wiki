<!-- CARROT:GENERATED schema="1" locale="ko" group="BASIC_START" param="AutoEngage" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# 오토인게이지

**메뉴:** 주행 제어 \> 시작·오토 \> 시작 동작

---

<!-- CARROT:SETTING:BEGIN AutoEngage -->
<a id="AutoEngage"></a>

## 오토인게이지

`AutoEngage`

주행시작시 자동 시작 1:조향ON, 2:조향ON + 크루즈 대기

<!-- CARROT:AUTO:BEGIN AutoEngage -->
<!-- CARROT:AUTO:SOURCE facts="f03382159d276206806a5bbe259e5c4fcf6cd9ea9a50e955bd3bc9f5ffe006a1" semantic="5d795f951b628b849d1157749c4b492dddea109419cdb315856d2246614b812e" review="current" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **종류:** 구간 선택
- **기본값:** `0`
- **범위:** `0` ~ `2`
- **변경 단위:** `1`
- **메뉴:** 주행 제어 \> 시작·오토 \> 시작 동작
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END AutoEngage -->

<!-- CARROT:MANUAL:BEGIN AutoEngage -->
<!-- CARROT:REVIEW reviewed-for="5d795f951b628b849d1157749c4b492dddea109419cdb315856d2246614b812e" reviewed-at="2026-07-24T16:44:29+09:00" -->
<!-- CARROT:SECTION:BEGIN BEHAVIOR -->
### 동작

- `0` — 주행 시작 시 조향 상태를 자동으로 켜지 않습니다.
- `1` — 조향 상태를 켭니다.
- `2` — 조향 상태를 켜고 크루즈 대기 상태로 시작합니다.
<!-- CARROT:SECTION:END BEHAVIOR -->

<!-- CARROT:SECTION:BEGIN USAGE -->
### 사용

차량을 안전하게 정차한 상태에서 변경하고, 다음 주행 시작 시 조향·크루즈 상태가 의도대로 전환되는지 확인합니다.
<!-- CARROT:SECTION:END USAGE -->

<!-- CARROT:SECTION:BEGIN REFERENCE -->
### 참고

<!-- CARROT:NOTICE level="NOTE" -->
> [!NOTE]
> 이 설정은 주행 시작 시 조향 상태의 초기값을 정합니다. 크루즈 활성화 조건과 가속·제동 제어는 별도로 판단됩니다.
<!-- CARROT:NOTICE:END -->
<!-- CARROT:SECTION:END REFERENCE -->
<!-- CARROT:MANUAL:END AutoEngage -->

<!-- CARROT:SETTING:END AutoEngage -->

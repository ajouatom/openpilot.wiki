<!-- CARROT:GENERATED schema="1" locale="ko" group="DISP_SCREEN" param="ShowDebugUI" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# 디버그정보 표시

**메뉴:** 화면 표시 \> 정보 표시

---

<!-- CARROT:SETTING:BEGIN ShowDebugUI -->
<a id="ShowDebugUI"></a>

## 디버그정보 표시

`ShowDebugUI`

0: 표시 안 함 1·2: 디버그 정보 표시

<!-- CARROT:AUTO:BEGIN ShowDebugUI -->
<!-- CARROT:AUTO:SOURCE facts="6bad6506a7c46b874b28f516feaf23fd3f743a37457af23dbdc6e92d13a885b5" semantic="7e044c864c08b7504e1bc53a50b893a40f0cc220de7ae9bffaaa917446a26198" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **종류:** 구간 선택
- **기본값:** `1`
- **범위:** `0` ~ `2`
- **변경 단위:** `1`
- **메뉴:** 화면 표시 \> 정보 표시
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END ShowDebugUI -->

<!-- CARROT:MANUAL:BEGIN ShowDebugUI -->
<!-- CARROT:REVIEW reviewed-for="5427f7c6ad263c8644a81441bc61043f741eccdf5c7938a34fb92f7a0320090d" reviewed-at="2026-07-24T16:44:29+09:00" -->
<!-- CARROT:SECTION:BEGIN BEHAVIOR -->
### 동작

- `0` — 디버그 정보를 숨깁니다.
- `1`, `2` — 현재 구현에서는 모두 주행 화면의 디버그 정보를 표시합니다.
<!-- CARROT:SECTION:END BEHAVIOR -->

<!-- CARROT:SECTION:BEGIN USAGE -->
### 사용

주행 화면에서 정보의 위치와 가독성을 확인하고, 필요한 정보만 표시되도록 선택합니다.
<!-- CARROT:SECTION:END USAGE -->
<!-- CARROT:MANUAL:END ShowDebugUI -->

<!-- CARROT:SETTING:END ShowDebugUI -->

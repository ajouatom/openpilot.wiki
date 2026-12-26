<!-- CARROT:GENERATED schema="1" locale="ko" group="DISP_BRIGHT" param="CarrotUiRenderer" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# 온로드 그래픽(0)

**메뉴:** 화면 표시 \> 밝기·주행화면

---

<!-- CARROT:SETTING:BEGIN CarrotUiRenderer -->
<a id="CarrotUiRenderer"></a>

## 온로드 그래픽(0)

`CarrotUiRenderer`

0: 레거시(기본) 1: 모던(실험) 재부팅 후 적용. 모던을 시작할 수 없으면 레거시로 복귀

<!-- CARROT:AUTO:BEGIN CarrotUiRenderer -->
<!-- CARROT:AUTO:SOURCE facts="750a8b98c029748654f1e80895d7c182245672b2ad399da4cacc89f163e180c7" semantic="ac1a6324f1da8bf95fe5a2640caf61d06fa94a4e2e5a65a3721b3ed2bfa4f743" review="current" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **종류:** 선택
- **기본값:** 0 레거시 (`0`)
- **범위:** 0 레거시 (`0`) ~ 1 모던 (`1`)
- **변경 단위:** `1`
- **선택지:** `0` 0 레거시, `1` 1 모던
- **메뉴:** 화면 표시 \> 밝기·주행화면
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END CarrotUiRenderer -->

<!-- CARROT:MANUAL:BEGIN CarrotUiRenderer -->
<!-- CARROT:REVIEW reviewed-for="ac1a6324f1da8bf95fe5a2640caf61d06fa94a4e2e5a65a3721b3ed2bfa4f743" reviewed-at="2026-12-26T05:51:12Z" -->
<!-- CARROT:SECTION:BEGIN BEHAVIOR -->
### 동작

`0`은 기존 주행화면을 표시합니다. `1`은 속도, 앞차 거리, 차선, 회전 안내와 경고 표시를 다시 배치한 모던 화면을 사용합니다. 홈과 설정 화면은 그대로입니다.
<!-- CARROT:SECTION:END BEHAVIOR -->

<!-- CARROT:SECTION:BEGIN USAGE -->
### 사용

주차 상태에서 설정을 저장하고 기기를 재부팅하세요. 화면과 경고 표시, 터치 반응을 확인하세요. 이전 화면으로 돌아가려면 `0`을 저장하고 재부팅하세요.
<!-- CARROT:SECTION:END USAGE -->

<!-- CARROT:SECTION:BEGIN REFERENCE -->
### 참고

실험 기능입니다. 모던 화면을 시작할 수 없으면 기존 화면으로 복귀합니다. 웹 화면은 별도로 선택합니다.
<!-- CARROT:SECTION:END REFERENCE -->
<!-- CARROT:MANUAL:END CarrotUiRenderer -->

<!-- CARROT:SETTING:END CarrotUiRenderer -->

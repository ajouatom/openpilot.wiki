<!-- CARROT:GENERATED schema="1" locale="ko" group="DISP_BRIGHT" param="CarrotUiRenderer" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# 온로드 그래픽(1)

**메뉴:** 화면 표시 \> 밝기·주행화면

---

<!-- CARROT:SETTING:BEGIN CarrotUiRenderer -->
<a id="CarrotUiRenderer"></a>

## 온로드 그래픽(1)

`CarrotUiRenderer`

주행화면 선택 0: 레거시(복구용) 1: 모던(기본) 재부팅 후 적용. 모던 시작 실패 시 레거시로 복귀

<!-- CARROT:AUTO:BEGIN CarrotUiRenderer -->
<!-- CARROT:AUTO:SOURCE facts="cb26a5155804305132182ad79454059c5663da8b02f711ae55ab149e5a6016f2" semantic="8558d7cb9faf9d8c8d6e9d7ca9111a077df87149d2d886ed0fbedb705db61056" review="current" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **종류:** 선택
- **기본값:** 1 모던 (`1`)
- **범위:** 0 레거시 (`0`) ~ 1 모던 (`1`)
- **변경 단위:** `1`
- **선택지:** `0` 0 레거시, `1` 1 모던
- **메뉴:** 화면 표시 \> 밝기·주행화면
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END CarrotUiRenderer -->

<!-- CARROT:MANUAL:BEGIN CarrotUiRenderer -->
<!-- CARROT:REVIEW reviewed-for="8558d7cb9faf9d8c8d6e9d7ca9111a077df87149d2d886ed0fbedb705db61056" reviewed-at="2026-12-26T07:55:10Z" -->
<!-- CARROT:SECTION:BEGIN BEHAVIOR -->
### 동작

`0`은 기존 주행화면을 표시합니다. `1`은 속도, 앞차 거리, 차선, 회전 안내와 경고 표시를 다시 배치한 모던 화면을 사용합니다. 홈과 설정 화면은 그대로입니다.
<!-- CARROT:SECTION:END BEHAVIOR -->

<!-- CARROT:SECTION:BEGIN USAGE -->
### 사용

주차 상태에서 설정을 저장하고 기기를 재부팅하세요. 화면과 경고 표시, 터치 반응을 확인하세요. 이전 화면으로 돌아가려면 `0`을 저장하고 재부팅하세요. 이 변경이 포함된 버전으로 처음 부팅하면 당근웹과 주행화면이 모두 모던으로 한 번 전환됩니다. 이후 업데이트에서는 각각 저장한 값을 유지합니다.
<!-- CARROT:SECTION:END USAGE -->

<!-- CARROT:SECTION:BEGIN REFERENCE -->
### 참고

모던 화면을 시작할 수 없으면 기존 화면으로 복귀합니다. 웹 화면은 별도로 선택합니다.
<!-- CARROT:SECTION:END REFERENCE -->
<!-- CARROT:MANUAL:END CarrotUiRenderer -->

<!-- CARROT:SETTING:END CarrotUiRenderer -->

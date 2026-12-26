<!-- CARROT:GENERATED schema="1" locale="ko" group="DISP_BRIGHT" param="CarrotWebMode" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# 당근웹 선택(0)

**메뉴:** 화면 표시 \> 밝기·주행화면

---

<!-- CARROT:SETTING:BEGIN CarrotWebMode -->
<a id="CarrotWebMode"></a>

## 당근웹 선택(0)

`CarrotWebMode`

0: 기존 당근웹(기본) 1: 새 당근웹(실험) 재부팅 후 같은 주소에서 사용. 새 웹에서는 AR 표시와 외부 터미널 원격 지원 미제공

<!-- CARROT:AUTO:BEGIN CarrotWebMode -->
<!-- CARROT:AUTO:SOURCE facts="1565b66bda5e20877fd78b25a4c863fc5156e389ac04c195b7dcf18834c34a1a" semantic="1e6d798e4d495a1dc86f98e8673090af8c6fb63a686191d8196347b2e7a47b58" review="current" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **종류:** 선택
- **기본값:** 0 레거시 (`0`)
- **범위:** 0 레거시 (`0`) ~ 1 모던 (`1`)
- **변경 단위:** `1`
- **선택지:** `0` 0 레거시, `1` 1 모던
- **메뉴:** 화면 표시 \> 밝기·주행화면
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END CarrotWebMode -->

<!-- CARROT:MANUAL:BEGIN CarrotWebMode -->
<!-- CARROT:REVIEW reviewed-for="1e6d798e4d495a1dc86f98e8673090af8c6fb63a686191d8196347b2e7a47b58" reviewed-at="2026-12-26T05:51:12Z" -->
<!-- CARROT:SECTION:BEGIN BEHAVIOR -->
### 동작

`0`은 기존 당근웹을 유지합니다. `1`은 콤마 3·3X·4의 기본 외부 웹 서버에서 새 당근웹을 실행합니다. 본체의 주행화면은 별도로 선택합니다.
<!-- CARROT:SECTION:END BEHAVIOR -->

<!-- CARROT:SECTION:BEGIN USAGE -->
### 사용

주차 상태에서 설정을 저장하고 기기를 재부팅하세요. 같은 사설 네트워크에서 기기의 현재 IP와 포트 7000으로 접속합니다. 기존 화면으로 돌아가려면 `0`을 저장하고 재부팅하세요.
<!-- CARROT:SECTION:END USAGE -->

<!-- CARROT:SECTION:BEGIN REFERENCE -->
### 참고

AR 표시와 외부 터미널 원격 지원은 기존 웹에서 사용하세요. 기존 복구 포트 6999는 유지됩니다.
<!-- CARROT:SECTION:END REFERENCE -->
<!-- CARROT:MANUAL:END CarrotWebMode -->

<!-- CARROT:SETTING:END CarrotWebMode -->

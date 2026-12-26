<!-- CARROT:GENERATED schema="1" locale="ko" group="DISP_BRIGHT" param="CarrotWebMode" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# 당근웹 선택(1)

**메뉴:** 화면 표시 \> 밝기·주행화면

---

<!-- CARROT:SETTING:BEGIN CarrotWebMode -->
<a id="CarrotWebMode"></a>

## 당근웹 선택(1)

`CarrotWebMode`

당근웹 버전 선택 0: 기존 당근웹(복구용) 1: 새 당근웹(기본) 재부팅 후 같은 주소에서 사용. AR 표시와 외부 터미널 원격 지원은 기존 웹에서만 제공

<!-- CARROT:AUTO:BEGIN CarrotWebMode -->
<!-- CARROT:AUTO:SOURCE facts="ab62312b9d03cb22eaa7d6b785d4b294c2bf39735346559017961d4acdcf8820" semantic="80f621314df77d178fcfd8901a9944f3adb8027cf5b8a68e09e5a6786e40a278" review="current" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **종류:** 선택
- **기본값:** 1 모던 (`1`)
- **범위:** 0 레거시 (`0`) ~ 1 모던 (`1`)
- **변경 단위:** `1`
- **선택지:** `0` 0 레거시, `1` 1 모던
- **메뉴:** 화면 표시 \> 밝기·주행화면
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END CarrotWebMode -->

<!-- CARROT:MANUAL:BEGIN CarrotWebMode -->
<!-- CARROT:REVIEW reviewed-for="80f621314df77d178fcfd8901a9944f3adb8027cf5b8a68e09e5a6786e40a278" reviewed-at="2026-12-26T07:55:10Z" -->
<!-- CARROT:SECTION:BEGIN BEHAVIOR -->
### 동작

`0`은 기존 당근웹을 유지합니다. `1`은 콤마 3·3X·4의 기본 외부 웹 서버에서 새 당근웹을 실행합니다. 본체의 주행화면은 별도로 선택합니다.
<!-- CARROT:SECTION:END BEHAVIOR -->

<!-- CARROT:SECTION:BEGIN USAGE -->
### 사용

주차 상태에서 설정을 저장하고 기기를 재부팅하세요. 같은 사설 네트워크에서 기기의 현재 IP와 포트 7000으로 접속합니다. 기존 화면으로 돌아가려면 `0`을 저장하고 재부팅하세요. 이 변경이 포함된 버전으로 처음 부팅하면 당근웹과 주행화면이 모두 모던으로 한 번 전환됩니다. 이후 업데이트에서는 각각 저장한 값을 유지합니다.
<!-- CARROT:SECTION:END USAGE -->

<!-- CARROT:SECTION:BEGIN REFERENCE -->
### 참고

AR 표시와 외부 터미널 원격 지원은 기존 웹에서 사용하세요. 기존 복구 포트 6999는 유지됩니다.
<!-- CARROT:SECTION:END REFERENCE -->
<!-- CARROT:MANUAL:END CarrotWebMode -->

<!-- CARROT:SETTING:END CarrotWebMode -->

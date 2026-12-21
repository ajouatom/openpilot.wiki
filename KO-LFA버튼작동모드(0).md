<!-- CARROT:GENERATED schema="1" locale="ko" group="BUTTON_MODE" param="LfaButtonMode" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# LFA버튼작동모드(0)

**메뉴:** 주행 제어 \> 버튼·프리셋 \> 버튼 모드

---

<!-- CARROT:SETTING:BEGIN LfaButtonMode -->
<a id="LfaButtonMode"></a>

## LFA버튼작동모드(0)

`LfaButtonMode`

0: 조향 보조 켜기·끄기 1: 감속 정지 후 대기 2: 당근크루즈 버튼으로 사용 짧게 눌렀다 떼면 당근크루즈모드 0은 켜기, 1·2는 켜기·끄기, 3은 Carrot 대기·해제. 모드 3에서 일반 크루즈는 별도로 켜야 함. 길게 누르면 레인모드 속도 조건 전환.

<!-- CARROT:AUTO:BEGIN LfaButtonMode -->
<!-- CARROT:AUTO:SOURCE facts="1ee0084aa3b4e79db89b1b7ba1d650ee360de77580c3c5b93b6ca94d54b06d2d" semantic="1ec718c9319bd036a161d67b63e469fe930c82efd3bd025358a5decc94b2f9ba" review="current" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **종류:** 구간 선택
- **기본값:** `0`
- **범위:** `0` ~ `2`
- **변경 단위:** `1`
- **메뉴:** 주행 제어 \> 버튼·프리셋 \> 버튼 모드
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END LfaButtonMode -->

<!-- CARROT:MANUAL:BEGIN LfaButtonMode -->
<!-- CARROT:REVIEW reviewed-for="1ec718c9319bd036a161d67b63e469fe930c82efd3bd025358a5decc94b2f9ba" reviewed-at="2026-12-21T01:09:40+00:00" -->
<!-- CARROT:SECTION:BEGIN BEHAVIOR -->
### 동작

짧게 눌렀다 떼면 0은 조향 보조를 전환하고, 1은 감속 정지 대기를 선택하며, 2는 당근크루즈 버튼으로 사용합니다.
<!-- CARROT:SECTION:END BEHAVIOR -->
<!-- CARROT:SECTION:BEGIN USAGE -->
### 사용

2를 선택하면 당근크루즈모드 0에서는 켜기, 1·2에서는 켜기와 끄기, 3에서는 대기와 해제를 전환합니다. 모드 3에서 회색 **Carrot**이 보이면 버튼이 인식된 상태입니다. 일반 크루즈는 별도로 켜세요.
<!-- CARROT:SECTION:END USAGE -->
<!-- CARROT:SECTION:BEGIN REFERENCE -->
### 참고

길게 누르면 레인모드 속도 조건이 바뀝니다. 짧게 눌러도 아무 표시가 없으면 홀드 표시와 해당 차종의 LFA 입력 지원 여부를 확인하세요.

[관련 사용자 가이드](https://github.com/ajouatom/openpilot/blob/carrot-wip/docs/user/ko/buttons-presets.md)
<!-- CARROT:SECTION:END REFERENCE -->
<!-- CARROT:MANUAL:END LfaButtonMode -->

<!-- CARROT:SETTING:END LfaButtonMode -->

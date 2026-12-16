<!-- CARROT:GENERATED schema="1" locale="ko" group="INDICATOR_LEVER" param="BlinkerLatchedTurn" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# 깜빡이 레버로 회전/차선변경 구분 (km/h, 0=끔)

**메뉴:** 차량·하드웨어 \> 깜박이 제어 \> 레버 동작

---

<!-- CARROT:SETTING:BEGIN BlinkerLatchedTurn -->
<a id="BlinkerLatchedTurn"></a>

## 깜빡이 레버로 회전/차선변경 구분 (km/h, 0=끔)

`BlinkerLatchedTurn`

0: 사용 안 함 설정속도 이하에서 원터치로 두 번 점등 후 레버를 고정하면 회전으로 판단함. 그 외에는 차선변경으로 판단함. 현대 CAN-FD 지원 차량 전용.

<!-- CARROT:AUTO:BEGIN BlinkerLatchedTurn -->
<!-- CARROT:AUTO:SOURCE facts="e6bc9799dc7883b5a88430271ece2716fe3f523103ba18b285128dd846dcc43e" semantic="deb60f74d520e0d4a00b8d3120d23d6918e9ed0d9e53ee22c1d8c04447846804" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **종류:** 숫자
- **기본값:** `0km/h`
- **범위:** `0km/h` ~ `80km/h`
- **변경 단위:** `5`
- **표시 단위:** `km/h`
- **메뉴:** 차량·하드웨어 \> 깜박이 제어 \> 레버 동작
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END BlinkerLatchedTurn -->

<!-- CARROT:MANUAL:BEGIN BlinkerLatchedTurn -->
<!-- CARROT:REVIEW reviewed-for="76514ada656e4e01d74e337bcc01f3dc8948509aca88bc57278eade000b25502" reviewed-at="2026-10-14T00:00:00+09:00" -->
<!-- CARROT:SECTION:BEGIN BEHAVIOR -->
### 동작

설정 속도 이하에서 원터치 후 램프가 켜짐·꺼짐·다시 켜짐을 거친 뒤 레버를 고정하면 회전으로 판정합니다. 단순 고정이나 원터치는 차선변경이며, 값을 높이면 이 회전 조작을 사용할 속도 범위가 넓어집니다. 0은 기존 판정을 유지합니다.
<!-- CARROT:SECTION:END BEHAVIOR -->

<!-- CARROT:SECTION:BEGIN USAGE -->
### 사용

현대 CAN-FD 레버 신호 지원 차량에서 사용합니다. 설정 속도를 넘으면 같은 조작도 차선변경으로 처리합니다.
<!-- CARROT:SECTION:END USAGE -->

<!-- CARROT:SECTION:BEGIN REFERENCE -->
### 참고

미터법을 끄면 웹 표시·숫자 입력·+/− 조정에 mph를 사용합니다. 입력은 기존 저장 정밀도로 반올림하여 다시 표시하며, 설명의 명시된 단위 예시는 그대로 읽습니다. 기존 저장값과 프로필은 자동 변환하지 않습니다.
<!-- CARROT:SECTION:END REFERENCE -->
<!-- CARROT:MANUAL:END BlinkerLatchedTurn -->

<!-- CARROT:SETTING:END BlinkerLatchedTurn -->

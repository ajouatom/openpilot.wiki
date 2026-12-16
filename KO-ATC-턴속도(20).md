<!-- CARROT:GENERATED schema="1" locale="ko" group="ATC_GENERAL" param="AutoTurnControlSpeedTurn" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# ATC: 턴속도(20)

**메뉴:** ATC · 자동회전 \> 공통 ATC

---

<!-- CARROT:SETTING:BEGIN AutoTurnControlSpeedTurn -->
<a id="AutoTurnControlSpeedTurn"></a>

## ATC: 턴속도(20)

`AutoTurnControlSpeedTurn`

회전 시 목표속도를 설정함. 0: 사용 안 함

<!-- CARROT:AUTO:BEGIN AutoTurnControlSpeedTurn -->
<!-- CARROT:AUTO:SOURCE facts="b486b2263412a2e8f4e6e995b6a7faa1ba3e9c54ed6196f2a60d4c9edd98f40b" semantic="343ab947f2017113e8b11038c40baf40d708b938439fde241f23947ddcde4049" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **종류:** 숫자
- **기본값:** `20km/h`
- **범위:** `0km/h` ~ `100km/h`
- **변경 단위:** `5`
- **표시 단위:** `km/h`
- **메뉴:** ATC · 자동회전 \> 공통 ATC
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END AutoTurnControlSpeedTurn -->

<!-- CARROT:MANUAL:BEGIN AutoTurnControlSpeedTurn -->
<!-- CARROT:REVIEW reviewed-for="faad48b2a790f2c99af8ac2842c96d8e3a430972367fdf5e0eb2fa6ebfc3f18f" reviewed-at="2026-07-24T16:44:29+09:00" -->
<!-- CARROT:SECTION:BEGIN BEHAVIOR -->
### 동작

ATC 턴시 적용속도.

- **값을 높이면:** 적용되는 속도 또는 속도 기준이 높아집니다.
- **값을 낮추면:** 속도 또는 속도 기준이 낮아집니다.
<!-- CARROT:SECTION:END BEHAVIOR -->

<!-- CARROT:SECTION:BEGIN USAGE -->
### 사용

차선이 명확하고 주변 차량이 없는 구간에서 방향지시등 작동 후 대기·차선 확인·완료 시점을 확인합니다.
<!-- CARROT:SECTION:END USAGE -->

<!-- CARROT:SECTION:BEGIN REFERENCE -->
### 참고

<!-- CARROT:NOTICE level="NOTE" -->
> [!NOTE]
> `0`은 ATC 턴 목표 속도를 사용하지 않습니다.
<!-- CARROT:NOTICE:END -->

미터법을 끄면 웹 표시·숫자 입력·+/− 조정에 mph를 사용합니다. 입력은 기존 저장 정밀도로 반올림하여 다시 표시하며, 설명의 명시된 단위 예시는 그대로 읽습니다. 기존 저장값과 프로필은 자동 변환하지 않습니다.
<!-- CARROT:SECTION:END REFERENCE -->
<!-- CARROT:MANUAL:END AutoTurnControlSpeedTurn -->

<!-- CARROT:SETTING:END AutoTurnControlSpeedTurn -->

<!-- CARROT:GENERATED schema="1" locale="ko" group="BASIC_AUTOCRUISE" param="CruiseOnDist" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# 크루즈ON거리(0cm)

**메뉴:** 주행 제어 \> 시작·오토 \> 오토크루즈

---

<!-- CARROT:SETTING:BEGIN CruiseOnDist -->
<a id="CruiseOnDist"></a>

## 크루즈ON거리(0cm)

`CruiseOnDist`

0보다 크면 페달을 놓고 앞차가 설정 거리 안에 들어올 때 크루즈를 켬. 오토크루즈 1에서는 서행 중 감속하는 앞차에 접근할 때 더 일찍 켜질 수 있음.

<!-- CARROT:AUTO:BEGIN CruiseOnDist -->
<!-- CARROT:AUTO:SOURCE facts="81c09391307e2422d55062c4f4b42acabfe4af9b7e204001d23a4e23f20fb367" semantic="d6377d0568395e386b2687b8e95221b9c58002cf3060ea29d839fe64703a30b8" review="current" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **종류:** 숫자
- **기본값:** `0cm`
- **범위:** `0cm` ~ `2500cm`
- **변경 단위:** `50`
- **표시 단위:** `cm`
- **메뉴:** 주행 제어 \> 시작·오토 \> 오토크루즈
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END CruiseOnDist -->

<!-- CARROT:MANUAL:BEGIN CruiseOnDist -->
<!-- CARROT:REVIEW reviewed-for="d6377d0568395e386b2687b8e95221b9c58002cf3060ea29d839fe64703a30b8" reviewed-at="2026-12-22T00:49:08.326935+00:00" -->
<!-- CARROT:SECTION:BEGIN BEHAVIOR -->
### 동작

값이 클수록 페달을 놓은 뒤 더 먼 거리에서도 크루즈가 켜질 수 있습니다. 0이면 이 거리 조건과 저속 조기 복귀를 끄며 다른 자동 복귀 조건은 유지됩니다.

오토크루즈 1에서 조향 보조가 작동하고 두 페달을 놓은 채 감속 중인 앞차를 따라 서행하면 설정 거리 밖에서도 자동 복귀할 수 있습니다. 차량이 직접 크루즈 활성화를 담당하면 이 조기 복귀는 작동하지 않습니다.
<!-- CARROT:SECTION:END BEHAVIOR -->

<!-- CARROT:SECTION:BEGIN USAGE -->
### 사용

같은 출발·가속 페달·선행차 조건에서 한 항목씩 변경하고, 크루즈 활성화 시점과 설정 속도를 확인합니다.
<!-- CARROT:SECTION:END USAGE -->

<!-- CARROT:SECTION:BEGIN REFERENCE -->
### 참고

미터법을 끄면 웹 표시·숫자 입력·+/− 조정에 ft를 사용합니다. 입력은 기존 저장 정밀도로 반올림하여 다시 표시하며, 설명의 명시된 단위 예시는 그대로 읽습니다. 기존 저장값과 프로필은 자동 변환하지 않습니다.
<!-- CARROT:SECTION:END REFERENCE -->
<!-- CARROT:MANUAL:END CruiseOnDist -->

<!-- CARROT:SETTING:END CruiseOnDist -->

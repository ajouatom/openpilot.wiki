<!-- CARROT:GENERATED schema="1" locale="ko" group="CRUISE_CARROT" param="CruiseEcoControl" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# 크루즈연비제어(2km/h)

**메뉴:** 주행 제어 \> 크루즈·차간 \> 당근 크루즈

---

<!-- CARROT:SETTING:BEGIN CruiseEcoControl -->
<a id="CruiseEcoControl"></a>

## 크루즈연비제어(2km/h)

`CruiseEcoControl`

하이브리드 차량의 EV 모드 진입을 위해 목표속도를 잠시 높임.

<!-- CARROT:AUTO:BEGIN CruiseEcoControl -->
<!-- CARROT:AUTO:SOURCE facts="ac843ab89e9b26f4c370d14ff58aee039ff2c63ba3f2109a66c69d4cee255c76" semantic="904cc51fb49f0b8f7be1a526ecde0b3ae973c383943c31922bba25f267f33b65" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **종류:** 숫자
- **기본값:** `2km/h`
- **범위:** `0km/h` ~ `10km/h`
- **변경 단위:** `1`
- **표시 단위:** `km/h`
- **메뉴:** 주행 제어 \> 크루즈·차간 \> 당근 크루즈
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END CruiseEcoControl -->

<!-- CARROT:MANUAL:BEGIN CruiseEcoControl -->
<!-- CARROT:REVIEW reviewed-for="246d47bc61ed89bbb5fb72086ee161e3d96147de49d94b9b9459f285b9fc06e3" reviewed-at="2026-07-24T16:44:29+09:00" -->
<!-- CARROT:SECTION:BEGIN BEHAVIOR -->
### 동작

HEV 차량의 EV모드 개입을 위해 일시적으로 목표 속도를 증가시킵니다.

- **값을 높이면:** 연비 제어가 일시적으로 올릴 수 있는 목표 속도 폭이 커집니다.
- **값을 낮추면:** 목표 속도 증가 폭이 줄어듭니다.
<!-- CARROT:SECTION:END BEHAVIOR -->

<!-- CARROT:SECTION:BEGIN USAGE -->
### 사용

지원 차량과 해당 주행 모드에서 한 항목씩 변경하고, 목표 속도와 실제 가감속 요청을 확인합니다.
<!-- CARROT:SECTION:END USAGE -->

<!-- CARROT:SECTION:BEGIN REFERENCE -->
### 참고

[관련 사용자 가이드](https://github.com/ajouatom/openpilot/blob/carrot-wip/docs/user/ko/cruise-gap.md)

미터법을 끄면 웹 표시·숫자 입력·+/− 조정에 mph를 사용합니다. 입력은 기존 저장 정밀도로 반올림하여 다시 표시하며, 설명의 명시된 단위 예시는 그대로 읽습니다. 기존 저장값과 프로필은 자동 변환하지 않습니다.
<!-- CARROT:SECTION:END REFERENCE -->
<!-- CARROT:MANUAL:END CruiseEcoControl -->

<!-- CARROT:SETTING:END CruiseEcoControl -->

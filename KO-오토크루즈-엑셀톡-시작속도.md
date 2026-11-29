<!-- CARROT:GENERATED schema="1" locale="ko" group="BASIC_AUTOCRUISE" param="AutoGasTokSpeed" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# 오토크루즈: 엑셀톡 시작속도

**메뉴:** 주행 제어 \> 시작·오토 \> 오토크루즈

---

<!-- CARROT:SETTING:BEGIN AutoGasTokSpeed -->
<a id="AutoGasTokSpeed"></a>

## 오토크루즈: 엑셀톡 시작속도

`AutoGasTokSpeed`

엑셀톡기능:가속페달을 톡 밟았다가 뗌 설정속도 이상에서 작동

<!-- CARROT:AUTO:BEGIN AutoGasTokSpeed -->
<!-- CARROT:AUTO:SOURCE facts="e5e479e5fa4dd05172f1aaf73beb1ea6270acad094c7aa69adc86fb85dae4e53" semantic="ae769754e777b27a749c1e0be9cdeff0c0eca782acf3e7e945a1d27b023e3bd7" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **종류:** 숫자
- **기본값:** `0km/h / mph (IsMetric)`
- **범위:** `0km/h / mph (IsMetric)` ~ `200km/h / mph (IsMetric)`
- **변경 단위:** `5`
- **표시 단위:** `km/h / mph (IsMetric)`
- **메뉴:** 주행 제어 \> 시작·오토 \> 오토크루즈
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END AutoGasTokSpeed -->

<!-- CARROT:MANUAL:BEGIN AutoGasTokSpeed -->
<!-- CARROT:REVIEW reviewed-for="566c9988c19eba63fd6ef647f6a0e4a6d6ba01d071de04c633eb540cc2cf4441" reviewed-at="2026-07-24T16:44:29+09:00" -->
<!-- CARROT:SECTION:BEGIN BEHAVIOR -->
### 동작

엑셀톡기능:가속페달을 톡 밟았다가 뗌 / 설정속도 이상에서 작동.

- **값을 높이면:** 적용되는 속도 또는 속도 기준이 높아집니다.
- **값을 낮추면:** 속도 또는 속도 기준이 낮아집니다.
<!-- CARROT:SECTION:END BEHAVIOR -->

<!-- CARROT:SECTION:BEGIN USAGE -->
### 사용

같은 출발·가속 페달·선행차 조건에서 한 항목씩 변경하고, 크루즈 활성화 시점과 설정 속도를 확인합니다.
<!-- CARROT:SECTION:END USAGE -->

<!-- CARROT:SECTION:BEGIN REFERENCE -->
### 참고

이 항목은 기기의 미터법 선택에 따라 km/h 또는 mph로 해석합니다. 웹에서도 같은 단위로 표시·입력하며 기존 저장값과 프로필 숫자는 바꾸지 않습니다.
<!-- CARROT:SECTION:END REFERENCE -->
<!-- CARROT:MANUAL:END AutoGasTokSpeed -->

<!-- CARROT:SETTING:END AutoGasTokSpeed -->

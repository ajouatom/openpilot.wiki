<!-- CARROT:GENERATED schema="1" locale="ko" group="BASIC_AUTOCRUISE" param="CruiseOnDist" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# 크루즈ON거리(0cm)

**메뉴:** 주행 제어 \> 시작·오토 \> 오토크루즈

---

<!-- CARROT:SETTING:BEGIN CruiseOnDist -->
<a id="CruiseOnDist"></a>

## 크루즈ON거리(0cm)

`CruiseOnDist`

페달을 놓고 앞차와의 거리가 설정값 이내가 되면 크루즈를 켬.

<!-- CARROT:AUTO:BEGIN CruiseOnDist -->
<!-- CARROT:AUTO:SOURCE facts="f493e0fcc2e1fc0081ca12f98644963ae05d148a47b70119e4ad596ccc4ad669" semantic="e6cf6f4b96d2d519b8dc750382f69f8dddafe8fe2066280dad5254dce107f88a" review="needs_review" -->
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
<!-- CARROT:REVIEW reviewed-for="0c44a52dc53d02fb2b5c312b7ff88bdfab957c811fecd2c138ecd67868f032bb" reviewed-at="2026-07-24T16:44:29+09:00" -->
<!-- CARROT:SECTION:BEGIN BEHAVIOR -->
### 동작

페달을 땠을 때, 앞차가 가까워지면 크루즈ON.

- **값을 높이면:** 적용 거리 또는 간격이 커집니다.
- **값을 낮추면:** 거리 또는 간격이 줄어듭니다.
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

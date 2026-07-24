<!-- CARROT:GENERATED schema="1" locale="ko" group="CRUISE_GAP" param="EnableSpeedTF" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# 속도별 차간거리 설정(0)

**메뉴:** 주행 제어 \> 크루즈·차간 \> 차간거리

---

<!-- CARROT:SETTING:BEGIN EnableSpeedTF -->
<a id="EnableSpeedTF"></a>

## 속도별 차간거리 설정(0)

`EnableSpeedTF`

-1:0/30/60/90km/h 단계 -2:0/40/80/120km/h 단계 -3:0/50/100/150km/h 단계 1~50%:100km/h 이하 TF 감소

<!-- CARROT:AUTO:BEGIN EnableSpeedTF -->
<!-- CARROT:AUTO:SOURCE facts="1d63293aaa4ea3855761eda3157345fb5639720273e592899e2f03f6c84e4bd2" semantic="936afeb6e20410a85a46cb8123acf46ac36cd72c93952ac44c98fa4387392713" review="current" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **종류:** 숫자
- **기본값:** `0`
- **범위:** `-3` ~ `50`
- **변경 단위:** `1`
- **메뉴:** 주행 제어 \> 크루즈·차간 \> 차간거리
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END EnableSpeedTF -->

<!-- CARROT:MANUAL:BEGIN EnableSpeedTF -->
<!-- CARROT:REVIEW reviewed-for="936afeb6e20410a85a46cb8123acf46ac36cd72c93952ac44c98fa4387392713" reviewed-at="2026-07-24T16:44:29+09:00" -->
<!-- CARROT:SECTION:BEGIN BEHAVIOR -->
### 동작

선택값에 따라 다음과 같이 동작합니다.

- `-1` — 0/30/60/90km/h 단계
- `-2` — 0/40/80/120km/h 단계
- `-3` — 0/50/100/150km/h 단계 / 1~50%:100km/h 이하 TF 감소
<!-- CARROT:SECTION:END BEHAVIOR -->

<!-- CARROT:SECTION:BEGIN USAGE -->
### 사용

같은 속도와 선행차 조건에서 표시된 차간 단계와 실제 유지 간격을 비교합니다.
<!-- CARROT:SECTION:END USAGE -->

<!-- CARROT:SECTION:BEGIN REFERENCE -->
### 참고

[관련 사용자 가이드](https://github.com/ajouatom/openpilot/blob/carrot-wip/docs/user/ko/cruise-gap.md)
<!-- CARROT:SECTION:END REFERENCE -->
<!-- CARROT:MANUAL:END EnableSpeedTF -->

<!-- CARROT:SETTING:END EnableSpeedTF -->

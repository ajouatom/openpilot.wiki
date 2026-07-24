<!-- CARROT:GENERATED schema="1" locale="ko" group="VEH_RADAR" param="RadarLeadModelMode" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# 레이더 리드 방식(0)

**메뉴:** 차량·하드웨어 \> 레이더

---

<!-- CARROT:SETTING:BEGIN RadarLeadModelMode -->
<a id="RadarLeadModelMode"></a>

## 레이더 리드 방식(0)

`RadarLeadModelMode`

0: 기존 방식 1: 독립 하이브리드 (vision-radar leadOne + 모델 cut-in/external, 차량 재시동 또는 기기 재부팅 후 적용)

<!-- CARROT:AUTO:BEGIN RadarLeadModelMode -->
<!-- CARROT:AUTO:SOURCE facts="49135992f86aee997c0184fc47f49e1624205e4c98e4b18b02247963afbf1d32" semantic="1f9b7556d4729d7847722784b52db983f43cb24126f6edfe4aa0602c07218b05" review="current" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **종류:** 토글
- **기본값:** `0`
- **범위:** `0` ~ `1`
- **메뉴:** 차량·하드웨어 \> 레이더
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END RadarLeadModelMode -->

<!-- CARROT:MANUAL:BEGIN RadarLeadModelMode -->
<!-- CARROT:REVIEW reviewed-for="1f9b7556d4729d7847722784b52db983f43cb24126f6edfe4aa0602c07218b05" reviewed-at="2026-07-24T16:44:29+09:00" -->
<!-- CARROT:SECTION:BEGIN BEHAVIOR -->
### 동작

선택값에 따라 다음과 같이 동작합니다.

- `0` — 기존 방식
- `1` — 독립 하이브리드 (vision-radar leadOne + 모델 cut-in/external, 차량 재시동 또는 기기 재부팅 후 적용)
<!-- CARROT:SECTION:END BEHAVIOR -->

<!-- CARROT:SECTION:BEGIN USAGE -->
### 사용

지원되는 레이더 구성에서 한 항목씩 변경하고, 같은 선행차·끼어들기 조건에서 탐지와 추적을 확인합니다.
<!-- CARROT:SECTION:END USAGE -->

<!-- CARROT:SECTION:BEGIN REFERENCE -->
### 참고

<!-- CARROT:NOTICE level="IMPORTANT" -->
> [!IMPORTANT]
> 차량 시동을 다시 켜거나 기기를 재부팅한 뒤 적용됩니다.
<!-- CARROT:NOTICE:END -->

[관련 사용자 가이드](https://github.com/ajouatom/openpilot/blob/carrot-wip/docs/user/ko/radar.md)
<!-- CARROT:SECTION:END REFERENCE -->
<!-- CARROT:MANUAL:END RadarLeadModelMode -->

<!-- CARROT:SETTING:END RadarLeadModelMode -->

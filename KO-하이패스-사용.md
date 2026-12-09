<!-- CARROT:GENERATED schema="1" locale="ko" group="VNAVI_TBT" param="UseHiPass" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# 하이패스 사용

**메뉴:** ATC · 자동회전 \> 순정 내비 ATC \> TBT · ATC 연동

---

<!-- CARROT:SETTING:BEGIN UseHiPass -->
<a id="UseHiPass"></a>

## 하이패스 사용

`UseHiPass`

켜면 톨게이트 구간에서 ATC 강제 감속을 끕니다(앞차·커브·운전자 속도에 맡김). 끄면 기존처럼 톨게이트 제한속도에 맞춰 ATC 감속합니다.

<!-- CARROT:AUTO:BEGIN UseHiPass -->
<!-- CARROT:AUTO:SOURCE facts="246c40d21a316be1abfaab8dbff5d05e82f17ebaf006bf591c116e03d51dd505" semantic="d6396051cb9020c58643cea6ed2af5e883c017ac7e919048685b30f3d0b0e8a6" review="current" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **종류:** 토글
- **기본값:** `0`
- **범위:** `0` ~ `1`
- **메뉴:** ATC · 자동회전 \> 순정 내비 ATC \> TBT · ATC 연동
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END UseHiPass -->

<!-- CARROT:MANUAL:BEGIN UseHiPass -->
<!-- CARROT:REVIEW reviewed-for="d6396051cb9020c58643cea6ed2af5e883c017ac7e919048685b30f3d0b0e8a6" reviewed-at="2026-12-08T00:00:00+09:00" -->
<!-- CARROT:SECTION:BEGIN BEHAVIOR -->
### 동작

켜면 톨게이트 구간에서 ATC 강제 감속을 끕니다(앞차·커브·운전자 속도에 맡김). 끄면 기존처럼 톨게이트 제한속도에 맞춰 ATC 감속합니다.
<!-- CARROT:SECTION:END BEHAVIOR -->
<!-- CARROT:SECTION:BEGIN USAGE -->
### 사용

관련 상위 설정과 안내 상태를 함께 확인하십시오. 기능을 켠 뒤 안내 방향·거리·목표속도를 먼저 확인하고, 예상과 다르면 끄십시오.
<!-- CARROT:SECTION:END USAGE -->
<!-- CARROT:SECTION:BEGIN REFERENCE -->
### 참고

실차 CAN 수신과 실제 주행 검증은 별도입니다. [참고](https://github.com/ajouatom/openpilot/blob/carrot-wip/docs/user/ko/speed-deceleration.md).
<!-- CARROT:SECTION:END REFERENCE -->
<!-- CARROT:MANUAL:END UseHiPass -->

<!-- CARROT:SETTING:END UseHiPass -->

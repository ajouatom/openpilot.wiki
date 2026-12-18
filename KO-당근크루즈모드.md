<!-- CARROT:GENERATED schema="1" locale="ko" group="CRUISE_CARROT" param="CarrotCruiseMode" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# 당근크루즈모드

**메뉴:** 주행 제어 \> 크루즈·차간 \> 당근 크루즈

---

<!-- CARROT:SETTING:BEGIN CarrotCruiseMode -->
<a id="CarrotCruiseMode"></a>

## 당근크루즈모드

`CarrotCruiseMode`

당근크루즈 활성 중 Parallax 적용 범위 0: 기존 방식 1: 가감속만 2: 가감속과 조향 Springbock 선택 후 콤마와 Jetson 모두 재부팅 필요. 첫 준비 시 인터넷 필요. 준비 전과 오류 시 기존 방식으로 작동함. 실험용.

<!-- CARROT:AUTO:BEGIN CarrotCruiseMode -->
<!-- CARROT:AUTO:SOURCE facts="e1f9adc68d15827ebf742187490ec616676ff511741da65038b7a936c2175ed5" semantic="fdcb31ce52c6c4b27c6e61e44ee8e2a694507d935fb778d7aead8aed7a827eab" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **종류:** 구간 선택
- **기본값:** `0`
- **범위:** `0` ~ `2`
- **변경 단위:** `1`
- **메뉴:** 주행 제어 \> 크루즈·차간 \> 당근 크루즈
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END CarrotCruiseMode -->

<!-- CARROT:MANUAL:BEGIN CarrotCruiseMode -->
<!-- CARROT:REVIEW reviewed-for="" -->
<!-- CARROT:MANUAL:END CarrotCruiseMode -->

<!-- CARROT:SETTING:END CarrotCruiseMode -->

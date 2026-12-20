<!-- CARROT:GENERATED schema="1" locale="ko" group="CRUISE_CARROT" param="CarrotCruiseMode" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# 당근크루즈모드

**메뉴:** 주행 제어 \> 크루즈·차간 \> 당근 크루즈

---

<!-- CARROT:SETTING:BEGIN CarrotCruiseMode -->
<a id="CarrotCruiseMode"></a>

## 당근크루즈모드

`CarrotCruiseMode`

당근크루즈 활성 중 Parallax 적용 범위 0: 기존 방식 1: 가감속만 2: 가감속과 조향 3: 신호 정지·회전·분기 안내 구간에서만 자동 가감속과 조향 (일반 크루즈 작동 중) Springbock 선택 후 콤마와 Jetson 모두 재부팅 필요. 첫 준비 시 인터넷 필요. 준비 전과 오류 시 기존 방식으로 작동함. 실험용.

<!-- CARROT:AUTO:BEGIN CarrotCruiseMode -->
<!-- CARROT:AUTO:SOURCE facts="0159508fec62b523a935021fd2f29474986dd5220d21980c19111ddbfe2a3f85" semantic="f51e92e08aee708d0103665d0317c19b8fcbd7bd8cf1195c541d31e9571baf89" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **종류:** 구간 선택
- **기본값:** `0`
- **범위:** `0` ~ `3`
- **변경 단위:** `1`
- **메뉴:** 주행 제어 \> 크루즈·차간 \> 당근 크루즈
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END CarrotCruiseMode -->

<!-- CARROT:MANUAL:BEGIN CarrotCruiseMode -->
<!-- CARROT:REVIEW reviewed-for="" -->
<!-- CARROT:MANUAL:END CarrotCruiseMode -->

<!-- CARROT:SETTING:END CarrotCruiseMode -->

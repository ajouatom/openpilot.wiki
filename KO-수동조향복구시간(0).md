<!-- CARROT:GENERATED schema="1" locale="ko" group="STEER_FEEL" param="SteerOverrideRecoverySec" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# 수동조향복구시간(0)

**메뉴:** 주행 제어 \> 차량 조향 \> 조향감

---

<!-- CARROT:SETTING:BEGIN SteerOverrideRecoverySec -->
<a id="SteerOverrideRecoverySec"></a>

## 수동조향복구시간(0)

`SteerOverrideRecoverySec`

수동 조향 후 자동 조향 토크가 100%까지 회복되는 시간입니다. 0은 도로 인식 상태에 따른 자동복구이며, 고정 복구를 원하면 50(0.50초)처럼 설정하세요.

<!-- CARROT:AUTO:BEGIN SteerOverrideRecoverySec -->
<!-- CARROT:AUTO:SOURCE facts="5f1ee3602bd01a7205a4a0a30a81011a5ddda6af27d6c47c21c2752f89bea8e2" semantic="550b2348b3ad6b475bf8fe844de20cff1b5a3256aa43c6b830204e72dd743199" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **종류:** 숫자
- **기본값:** `0`
- **범위:** `0` ~ `300`
- **변경 단위:** `5`
- **메뉴:** 주행 제어 \> 차량 조향 \> 조향감
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END SteerOverrideRecoverySec -->

<!-- CARROT:MANUAL:BEGIN SteerOverrideRecoverySec -->
<!-- CARROT:REVIEW reviewed-for="" -->
<!-- CARROT:MANUAL:END SteerOverrideRecoverySec -->

<!-- CARROT:SETTING:END SteerOverrideRecoverySec -->

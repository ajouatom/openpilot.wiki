<!-- CARROT:GENERATED schema="1" locale="ko" group="STEER_FEEL" param="CenterToFrontRatio" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# 무게중심 비율

**메뉴:** 주행 제어 \> 차량 조향 \> 조향감

---

<!-- CARROT:SETTING:BEGIN CenterToFrontRatio -->
<a id="CenterToFrontRatio"></a>

## 무게중심 비율

`CenterToFrontRatio`

40%=휠베이스×0.40, 1단계=0.01. 재시작 후 적용. 진입이 늦으면 ↑, 초입에 안쪽으로 파고들면 ↓를 소폭 비교하세요. 효과는 차선 모드·차량에 따라 다릅니다. SAD는 지연 보상, 이 값은 차량의 움직임 예측입니다. SAD·SR은 유지하고 하나씩 조절하세요. 직진 흔들림만으로 방향을 정하지 마세요. 악화되면 이전 값으로, 차량 기본값은 직접 설정을 끄세요.

<!-- CARROT:AUTO:BEGIN CenterToFrontRatio -->
<!-- CARROT:AUTO:SOURCE facts="1217dee63687c888c7036e30e716e26636b0baa858b4f708d4be5b2469edd9a4" semantic="7824f84e064584ab26854f86c690f3abf38f091e63f17d3ece942333a1daeb88" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **종류:** 숫자
- **기본값:** `40%`
- **범위:** `31%` ~ `69%`
- **변경 단위:** `1`
- **표시 단위:** `%`
- **메뉴:** 주행 제어 \> 차량 조향 \> 조향감
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END CenterToFrontRatio -->

<!-- CARROT:MANUAL:BEGIN CenterToFrontRatio -->
<!-- CARROT:REVIEW reviewed-for="" -->
<!-- CARROT:MANUAL:END CenterToFrontRatio -->

<!-- CARROT:SETTING:END CenterToFrontRatio -->

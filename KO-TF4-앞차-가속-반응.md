<!-- CARROT:GENERATED schema="1" locale="ko" group="CRUISE_GAP" param="LeadAccelResponseTF4" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# TF4 앞차 가속 반응

**메뉴:** 주행 제어 \> 크루즈·차간 \> 차간거리

---

<!-- CARROT:SETTING:BEGIN LeadAccelResponseTF4 -->
<a id="LeadAccelResponseTF4"></a>

## TF4 앞차 가속 반응

`LeadAccelResponseTF4`

크루즈갭 4단계의 앞차 가속 반응입니다. -1은 공통값 사용, 0~5는 이 단계에만 적용합니다. 기본 TF가 같아도 반응을 다르게 설정할 수 있습니다. 공통값 또는 TF별 선택값을 정한 뒤 에코는 최대 2, 안전은 최대 3으로 적용합니다. 일반·고속은 선택값을 유지하며 더 낮은 값과 0은 올리지 않습니다. 저장값은 바꾸지 않습니다.

<!-- CARROT:AUTO:BEGIN LeadAccelResponseTF4 -->
<!-- CARROT:AUTO:SOURCE facts="9070e06a3e4ad320abc9db7622b9ee0511351cf3f3d9a78a9249c1d2ce247123" semantic="0aea64c2038dff978c4d6ebe4f74c010869ca86c2de3a3b804c468e65419813e" review="current" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **종류:** 선택
- **기본값:** 공통값 사용 (`-1`)
- **범위:** 공통값 사용 (`-1`) ~ 5 최대 추종(시험) (`5`)
- **변경 단위:** `1`
- **선택지:** `-1` 공통값 사용, `0` 0 여유로운 추종, `1` 1 가장 완만함, `2` 2 완만한 추종, `3` 3 균형 추종, `4` 4 급한 추종, `5` 5 최대 추종(시험)
- **메뉴:** 주행 제어 \> 크루즈·차간 \> 차간거리
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END LeadAccelResponseTF4 -->

<!-- CARROT:MANUAL:BEGIN LeadAccelResponseTF4 -->
<!-- CARROT:REVIEW reviewed-for="0aea64c2038dff978c4d6ebe4f74c010869ca86c2de3a3b804c468e65419813e" reviewed-at="2026-09-13T10:16:28.802623+00:00" -->
<!-- CARROT:SECTION:BEGIN BEHAVIOR -->
### 동작

크루즈갭 4단계에서 공통값 또는 별도로 선택한 반응을 사용합니다. 높이면 더 빠르게 따라가며, 낮추면 간격을 더 여유 있게 회복합니다.

공통값 또는 TF별 반응을 정한 뒤 에코는 최대 2, 안전은 최대 3으로 적용합니다. 일반·고속은 선택값을 유지하며 낮은 값과 0을 올리거나 저장값을 바꾸지 않습니다.
<!-- CARROT:SECTION:END BEHAVIOR -->

<!-- CARROT:SECTION:BEGIN REFERENCE -->
### 참고

기본 TF가 같은 두 단계에 서로 다른 반응을 설정할 수 있습니다. 가속 강화와 추가 간격 회복에 같은 반응값을 사용하며 속도별 TF 배율은 유지합니다.
<!-- CARROT:SECTION:END REFERENCE -->

<!-- CARROT:MANUAL:END LeadAccelResponseTF4 -->

<!-- CARROT:SETTING:END LeadAccelResponseTF4 -->

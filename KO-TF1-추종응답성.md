<!-- CARROT:GENERATED schema="1" locale="ko" group="CRUISE_GAP" param="LeadAccelResponseTF1" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# TF1 추종응답성

**메뉴:** 주행 제어 \> 크루즈·차간 \> 차간거리

---

<!-- CARROT:SETTING:BEGIN LeadAccelResponseTF1 -->
<a id="LeadAccelResponseTF1"></a>

## TF1 추종응답성

`LeadAccelResponseTF1`

-1: 공통값 사용 0~5: 갭 1단계에만 적용. 높을수록 앞차에 빠르게 반응함.

<!-- CARROT:AUTO:BEGIN LeadAccelResponseTF1 -->
<!-- CARROT:AUTO:SOURCE facts="28f9fc3d6b5d9cd337c8a54a18791d7e64d1a885ca178dc89989dcf6be8f4a45" semantic="48504bfde3cbd3b692701ba4c961d428a5251c6c2b42394c01127c19216242b0" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **종류:** 선택
- **기본값:** 공통값 사용 (`-1`)
- **범위:** 공통값 사용 (`-1`) ~ 5 최대 추종(시험) (`5`)
- **변경 단위:** `1`
- **선택지:** `-1` 공통값 사용, `0` 0 여유로운 추종, `1` 1 가장 완만함, `2` 2 완만한 추종, `3` 3 균형 추종, `4` 4 급한 추종, `5` 5 최대 추종(시험)
- **메뉴:** 주행 제어 \> 크루즈·차간 \> 차간거리
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END LeadAccelResponseTF1 -->

<!-- CARROT:MANUAL:BEGIN LeadAccelResponseTF1 -->
<!-- CARROT:REVIEW reviewed-for="48504bfde3cbd3b692701ba4c961d428a5251c6c2b42394c01127c19216242b0" reviewed-at="2026-12-22T00:49:08.145273+00:00" -->
<!-- CARROT:SECTION:BEGIN BEHAVIOR -->
### 동작

크루즈갭 1단계에서 공통값 또는 별도로 선택한 반응을 사용합니다. 높이면 더 빠르게 따라가며, 낮추면 간격을 더 여유 있게 회복합니다.

공통값 또는 TF별 반응을 정한 뒤 에코만 최대 2로 제한합니다. 안전·일반·고속은 선택값을 유지하며 낮은 값과 0을 올리거나 저장값을 바꾸지 않습니다.

0~4단계의 추가 여유 유지에는 거리 범위를 적용합니다. 기준 거리 D는 속도×기본 TF＋설정된 정지거리이며 추가 여유를 제외합니다.

- 1.2D 이내: 기존 유지·회수 조건을 적용합니다.
- 1.2~1.5D: 유지할 여유와 보충 속도를 줄이고 저속 회수 제한을 점차 풉니다.
- 1.5D 이상: 멀어지는 앞차나 정지차에도 선택 단계의 속도로 여유를 회수합니다.

여유를 즉시 없애거나 가속을 직접 추가하지 않습니다. 기본 TF·정지거리·제동 제한과 5단계의 추가 여유 없음은 유지합니다.
1단계에서 응답성 5를 사용하면 같은 앞차를 따라 서행하고 여유가 있을 때 추종 목표를 최대 0.5m 줄입니다. 정지 중에는 거리 보정을 끄며 신호에 따른 출발 보류를 유지합니다.
<!-- CARROT:SECTION:END BEHAVIOR -->

<!-- CARROT:SECTION:BEGIN REFERENCE -->
### 참고

기본 TF가 같은 두 단계에 서로 다른 반응을 설정할 수 있습니다. 가속 강화와 추가 간격 회복에 같은 반응값을 사용하며 속도별 TF 배율은 유지합니다.
<!-- CARROT:SECTION:END REFERENCE -->

<!-- CARROT:MANUAL:END LeadAccelResponseTF1 -->

<!-- CARROT:SETTING:END LeadAccelResponseTF1 -->

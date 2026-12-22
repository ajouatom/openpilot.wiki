<!-- CARROT:GENERATED schema="1" locale="ko" group="CRUISE_GAP" param="LeadAccelResponse" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# 추종응답성 · 공통

**메뉴:** 주행 제어 \> 크루즈·차간 \> 차간거리

---

<!-- CARROT:SETTING:BEGIN LeadAccelResponse -->
<a id="LeadAccelResponse"></a>

## 추종응답성 · 공통

`LeadAccelResponse`

0: 추가 가속 없음 1~5: 높을수록 앞차에 빠르게 반응함. 에코는 최대 2, 안전은 최대 3으로 제한함.

<!-- CARROT:AUTO:BEGIN LeadAccelResponse -->
<!-- CARROT:AUTO:SOURCE facts="94065c947aecae77afc817c945295e603ab2e62ef7a0bd54fddfd13f5b7e5304" semantic="f871996335a6eb53de6afcb9d5904b0df4193d4c347b841da23678cdec6ef883" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **종류:** 선택
- **기본값:** 0 여유로운 추종 (`0`)
- **범위:** 0 여유로운 추종 (`0`) ~ 5 최대 추종(시험) (`5`)
- **변경 단위:** `1`
- **선택지:** `0` 0 여유로운 추종, `1` 1 가장 완만함, `2` 2 완만한 추종, `3` 3 균형 추종, `4` 4 급한 추종, `5` 5 최대 추종(시험)
- **메뉴:** 주행 제어 \> 크루즈·차간 \> 차간거리
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END LeadAccelResponse -->

<!-- CARROT:MANUAL:BEGIN LeadAccelResponse -->
<!-- CARROT:REVIEW reviewed-for="70336c8ba64d5c4e9a26ab98144a6d12657a9fbbfac91488fd2370cc9fc12748" reviewed-at="2026-12-22T00:49:08.188677+00:00" -->
<!-- CARROT:SECTION:BEGIN BEHAVIOR -->
### 동작

공통값 사용으로 설정한 크루즈갭 단계에 적용합니다. 낮추면 더 여유 있게 간격을 회복하고 높이면 더 빠르게 따라갑니다. 가속 강화와 추가 간격 회복을 함께 조절합니다.

공통값 또는 TF별 반응을 정한 뒤 에코만 최대 2로 제한합니다. 안전·일반·고속은 선택값을 유지하며 낮은 값과 0을 올리거나 저장값을 바꾸지 않습니다.

0~4단계의 추가 여유 유지에는 거리 범위를 적용합니다. 기준 거리 D는 속도×기본 TF＋설정된 정지거리이며 추가 여유를 제외합니다.

- 1.2D 이내: 기존 유지·회수 조건을 적용합니다.
- 1.2~1.5D: 유지할 여유와 보충 속도를 줄이고 저속 회수 제한을 점차 풉니다.
- 1.5D 이상: 멀어지는 앞차나 정지차에도 선택 단계의 속도로 여유를 회수합니다.

여유를 즉시 없애거나 가속을 직접 추가하지 않습니다. 5단계는 이 벌어지는 간격의 여유를 적용하지 않습니다. 감속 시작 거리는 별도로 기억하지 않습니다.

실측·예측 여유가 충분하면 편안한 추종을 위한 TF 기준을 최대 0.4초 일시 완화하되 기준 하한은 0.7초입니다. 저장 설정과 실제 장애물 제약을 유지하는 자동 동작이며 감속 제한이나 안전 차간 보장이 아닙니다. 실제 차량 간격과 승차감은 아직 검증하지 않았습니다.
1단계에서 응답성 5를 사용하면 같은 앞차를 따라 서행하고 여유가 있을 때 추종 목표를 최대 0.5m 줄입니다. 정지 중에는 거리 보정을 끄며 신호에 따른 출발 보류를 유지합니다.
<!-- CARROT:SECTION:END BEHAVIOR -->

<!-- CARROT:SECTION:BEGIN REFERENCE -->
### 참고

모든 반응 단계는 속도 배율과 주행 모드 보정이 적용된 TF를 기준으로 합니다. 4~5가 속도별 TF를 건너뛰던 특례는 제거됐습니다. 필요한 제동과 기존 가속 제한은 유지됩니다.
<!-- CARROT:SECTION:END REFERENCE -->

<!-- CARROT:MANUAL:END LeadAccelResponse -->

<!-- CARROT:SETTING:END LeadAccelResponse -->

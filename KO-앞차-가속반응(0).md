<!-- CARROT:GENERATED schema="1" locale="ko" group="CRUISE_GAP" param="LeadAccelResponse" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# 앞차 가속반응(0)

**메뉴:** 주행 제어 \> 크루즈·차간 \> 차간거리

---

<!-- CARROT:SETTING:BEGIN LeadAccelResponse -->
<a id="LeadAccelResponse"></a>

## 앞차 가속반응(0)

`LeadAccelResponse`

모든 차간거리 단계에서 앞차 출발·가속을 따라가는 강도를 설정합니다. 1~3단계는 작은 변화와 목표 간격 부근의 반응을 완화하고, 4단계는 빠르게, 5단계는 기존 최대 강도로 즉시 반응합니다. 1~4단계의 강화는 0.80/0.60/0.40/0.15초에 걸쳐 증가하며 입력이 약해지면 바로 줄어듭니다. 최대 강화 시 aChangeCost는 190/170/130/36/10, jerk 비용 배율은 95/85/70/35/15%입니다. 3~5단계는 안정된 레이더 앞차가 있으면 cruise 소스에서도 동작하고, 4~5단계는 앞차 가속 중 선택한 TFollowGap을 우선합니다. 설정 TF에 도달하거나 앞차 가속이 끝나거나 빠르게 접근하면 즉시 강화를 해제합니다. MPC 뒤에 가속을 별도로 더하지 않으며 CruiseMaxVals, 곡선, 끼어들기와 위험거리 제한은 유지합니다. 차로 변경 시작·마무리 중에는 강화와 4~5단계 TF 예외를 끕니다. 0~4단계는 새 레이더 앞차를 만났거나 정지 후 출발할 때 기본 거리보다 큰 여유의 50%를 추가 TF로 받아들입니다. 기본 TF와 합한 여유 상한은 2.5초이며, 기본 TF가 더 크면 줄이지 않습니다. 추가 TF는 1차 필터로 회수하며 0단계가 가장 느립니다. 정지한 앞차에는 유지하고 저속차에는 더 천천히 회수합니다. 5단계에는 추가 TF를 적용하지 않습니다. 기존 상대 접근속도 기반 추가 거리는 이 기능으로 대체하며 중복 적용하지 않습니다. Safe 모드의 4~5단계는 기존 출발 반응과 가속 강화 시작을 유지합니다. 자차가 앞차보다 강하게 가속하면서 목표 간격을 따라잡을 때만 미래의 양의 가속 상한을 점진적으로 낮춥니다. 앞차가 다시 가속하거나 간격이 충분히 벌어지면 추가 제한을 해제합니다. 이 Safe 가속 상한 보정 자체는 차간 여유를 추가하지 않으며, 기존 Safe 가속 상한·TF 처리와 제동 제한은 유지합니다.

<!-- CARROT:AUTO:BEGIN LeadAccelResponse -->
<!-- CARROT:AUTO:SOURCE facts="bb7685065a01767bb68f2559eb804403b36f698cb0cc7a8b51ef48f66b3b5283" semantic="c4bf2f626b19fb5a98cb617edf4fdd07bfe9f9ef2f9332945277ddcab888c666" review="needs_review" -->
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
<!-- CARROT:REVIEW reviewed-for="800b4964644a18c0032ca308130abdc798af7db0e1674cff682d4e708e7d45e1" reviewed-at="2026-09-09T10:04:07.009060+00:00" -->
<!-- CARROT:SECTION:BEGIN BEHAVIOR -->
### 동작

앞차 출발·가속 추종을 조절합니다. 낮은 단계는 작은 가속 변화와 목표 간격 근처의 반응을 줄이고 강화 시작을 완만하게 적용합니다. 높은 단계는 더 빠르게 따라가며 최대 단계는 기존 최대 강도로 즉시 반응합니다.

앞차 감속, 거리 부족, 빠른 접근이나 대상 상실 때는 강화를 즉시 해제합니다. 차로 변경 시작·마무리 중에도 강화를 끄며, 상위 두 단계의 선택 TF 우선 조건과 기존 거리·가속 제한을 유지합니다.
접근 중에는 낮은 단계일수록 더 큰 한시적 거리 여유를 MPC 목표에 반영합니다. 1~4단계는 같은 속도가 되면 이 여유를 해제하고, 0과 5는 접근 보정을 적용하지 않습니다.

새 앞차에는 여유를 점진적으로 적용하며, 가까운 정지차처럼 필요한 감속이 큰 상황에서는 추가 여유를 줄입니다. 기존 TF와 실제 앞차 위치·위험거리 제약을 유지하며, 정해진 약한 감속만 사용하도록 제한하지 않습니다.
Safe 모드의 4~5단계는 기존 출발 반응과 가속 강화 시작을 유지합니다. 자차가 앞차보다 강하게 가속하면서 목표 간격을 따라잡을 때만 미래의 양의 가속 상한을 점진적으로 낮춥니다. 앞차가 다시 가속하거나 간격이 충분히 벌어지면 추가 제한을 해제합니다. 새 차간 여유는 추가하지 않으며, 기존 Safe 가속 상한·TF 처리와 제동 제한은 유지합니다.
<!-- CARROT:SECTION:END BEHAVIOR -->

<!-- CARROT:SECTION:BEGIN USAGE -->
### 사용

편안한 추종은 낮은 단계에서 확인하고 한 단계씩 조절합니다. 최대 단계는 가속 강화의 시작 지연을 추가하지 않습니다.
<!-- CARROT:SECTION:END USAGE -->

<!-- CARROT:MANUAL:END LeadAccelResponse -->

<!-- CARROT:SETTING:END LeadAccelResponse -->

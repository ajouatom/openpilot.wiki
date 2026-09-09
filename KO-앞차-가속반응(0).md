<!-- CARROT:GENERATED schema="1" locale="ko" group="CRUISE_GAP" param="LeadAccelResponse" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# 앞차 가속반응(0)

**메뉴:** 주행 제어 \> 크루즈·차간 \> 차간거리

---

<!-- CARROT:SETTING:BEGIN LeadAccelResponse -->
<a id="LeadAccelResponse"></a>

## 앞차 가속반응(0)

`LeadAccelResponse`

모든 차간거리 단계에서 앞차 출발·가속을 따라가는 강도를 설정합니다. 1~3단계는 작은 변화와 목표 간격 부근의 반응을 완화하고, 4단계는 빠르게, 5단계는 기존 최대 강도로 즉시 반응합니다. 1~4단계의 강화는 0.80/0.60/0.40/0.15초에 걸쳐 증가하며 입력이 약해지면 바로 줄어듭니다. 최대 강화 시 aChangeCost는 190/170/130/36/10, jerk 비용 배율은 95/85/70/35/15%입니다. 3~5단계는 안정된 레이더 앞차가 있으면 cruise 소스에서도 동작하고, 4~5단계는 앞차 가속 중 선택한 TFollowGap을 우선합니다. 설정 TF에 도달하거나 앞차 가속이 끝나거나 빠르게 접근하면 즉시 강화를 해제합니다. MPC 뒤에 가속을 별도로 더하지 않으며 CruiseMaxVals, 곡선, 끼어들기와 위험거리 제한은 유지합니다. 차로 변경 시작·마무리 중에는 강화와 4~5단계 TF 예외를 끕니다.

<!-- CARROT:AUTO:BEGIN LeadAccelResponse -->
<!-- CARROT:AUTO:SOURCE facts="ec8500ab1990d0a9cf65935a48c0e8b630deeeaaee5982a86b7a32ebecc87853" semantic="2f0913f9a9623a985c15f39a63802e7007818c374e3892491e7b8ae0626be185" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **종류:** 선택
- **기본값:** 사용 안 함 (`0`)
- **범위:** 사용 안 함 (`0`) ~ 5 최대 추종(시험) (`5`)
- **변경 단위:** `1`
- **선택지:** `0` 사용 안 함, `1` 1 가장 완만함, `2` 2 완만한 추종, `3` 3 균형 추종, `4` 4 급한 추종, `5` 5 최대 추종(시험)
- **메뉴:** 주행 제어 \> 크루즈·차간 \> 차간거리
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END LeadAccelResponse -->

<!-- CARROT:MANUAL:BEGIN LeadAccelResponse -->
<!-- CARROT:REVIEW reviewed-for="2f0913f9a9623a985c15f39a63802e7007818c374e3892491e7b8ae0626be185" reviewed-at="2026-09-09T08:56:50.255910+00:00" -->
<!-- CARROT:SECTION:BEGIN BEHAVIOR -->
### 동작

앞차 출발·가속 추종을 조절합니다. 낮은 단계는 작은 가속 변화와 목표 간격 근처의 반응을 줄이고 강화 시작을 완만하게 적용합니다. 높은 단계는 더 빠르게 따라가며 최대 단계는 기존 최대 강도로 즉시 반응합니다.

앞차 감속, 거리 부족, 빠른 접근이나 대상 상실 때는 강화를 즉시 해제합니다. 차로 변경 시작·마무리 중에도 강화를 끄며, 상위 두 단계의 선택 TF 우선 조건과 기존 거리·가속 제한을 유지합니다.
<!-- CARROT:SECTION:END BEHAVIOR -->

<!-- CARROT:SECTION:BEGIN USAGE -->
### 사용

편안한 추종은 낮은 단계에서 확인하고 한 단계씩 조절합니다. 최대 단계는 가속 강화의 시작 지연을 추가하지 않습니다.
<!-- CARROT:SECTION:END USAGE -->

<!-- CARROT:MANUAL:END LeadAccelResponse -->

<!-- CARROT:SETTING:END LeadAccelResponse -->

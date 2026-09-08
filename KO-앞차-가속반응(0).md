<!-- CARROT:GENERATED schema="1" locale="ko" group="CRUISE_GAP" param="LeadAccelResponse" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# 앞차 가속반응(0)

**메뉴:** 주행 제어 \> 크루즈·차간 \> 차간거리

---

<!-- CARROT:SETTING:BEGIN LeadAccelResponse -->
<a id="LeadAccelResponse"></a>

## 앞차 가속반응(0)

`LeadAccelResponse`

모든 차간거리 단계에서 운전자 성향에 맞게 앞차 출발·가속의 MPC 추종 민첩성을 설정합니다. 선택한 차간 단계의 TF를 기준으로 동작하며, 반응 강도 4~5는 앞차 가속 중 해당 단계의 TFollowGap 설정을 우선합니다. 단계별 활성 aChangeCost는 170/130/80/36/10, 기존 jerk 비용 추가 배율은 95/80/60/35/15%입니다. 1~2단계는 완만하고 3단계는 일상적으로 경쾌하며, 4단계는 급한 추종, 5단계는 최대 시험 추종입니다. 안정된 레이더 앞차가 있으면 3/4/5단계는 MPC 소스가 cruise여도 동작합니다. MPC 뒤에 가속을 별도로 더하지 않으며 CruiseMaxVals, 곡선, 끼어들기와 위험거리 제한은 유지합니다. 설정 TF에 도달하거나 앞차 가속이 끝나면 즉시 기존 MPC 비용과 감속 제어로 돌아갑니다. 차로 변경 시작·마무리 중에는 이 가속 반응 강화와 4~5단계 TF 예외를 끄고 일반 기본 차간을 유지합니다.

<!-- CARROT:AUTO:BEGIN LeadAccelResponse -->
<!-- CARROT:AUTO:SOURCE facts="327d25fe7723ce53bf30920d0d16161343c8bec4aca558389c6d9fb99abbcf5c" semantic="25482ccb4a27e4afd689397ead6f7cb8fbdc8fd67e0b6313e9acc12b57916f80" review="current" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **종류:** 선택
- **기본값:** 사용 안 함 (`0`)
- **범위:** 사용 안 함 (`0`) ~ 5 최대 추종(시험) (`5`)
- **변경 단위:** `1`
- **선택지:** `0` 사용 안 함, `1` 1 약한 반응, `2` 2 완만한 반응, `3` 3 경쾌함(추천), `4` 4 급한 추종, `5` 5 최대 추종(시험)
- **메뉴:** 주행 제어 \> 크루즈·차간 \> 차간거리
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END LeadAccelResponse -->

<!-- CARROT:MANUAL:BEGIN LeadAccelResponse -->
<!-- CARROT:REVIEW reviewed-for="25482ccb4a27e4afd689397ead6f7cb8fbdc8fd67e0b6313e9acc12b57916f80" reviewed-at="2026-09-08T22:51:07.229696+00:00" -->
<!-- CARROT:MANUAL:END LeadAccelResponse -->

<!-- CARROT:SETTING:END LeadAccelResponse -->

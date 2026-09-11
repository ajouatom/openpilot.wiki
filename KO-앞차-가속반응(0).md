<!-- CARROT:GENERATED schema="1" locale="ko" group="CRUISE_GAP" param="LeadAccelResponse" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# 앞차 가속반응(0)

**메뉴:** 주행 제어 \> 크루즈·차간 \> 차간거리

---

<!-- CARROT:SETTING:BEGIN LeadAccelResponse -->
<a id="LeadAccelResponse"></a>

## 앞차 가속반응(0)

`LeadAccelResponse`

모든 차간거리 단계에서 앞차 출발·가속을 따라가는 강도를 설정합니다. 1~3단계는 작은 변화와 목표 간격 부근의 반응을 완화하고, 4단계는 빠르게, 5단계는 기존 최대 강도로 즉시 반응합니다. 1~4단계의 강화는 0.80/0.60/0.40/0.15초에 걸쳐 증가하며 입력이 약해지면 바로 줄어듭니다. 최대 강화 시 aChangeCost는 190/170/130/36/10, jerk 비용 배율은 95/85/70/35/15%입니다. 3~5단계는 안정된 레이더 앞차가 있으면 cruise 소스에서도 동작하고, 4~5단계는 앞차 가속 중 선택한 TFollowGap을 우선합니다. 설정 TF에 도달하거나 앞차 가속이 끝나거나 빠르게 접근하면 즉시 강화를 해제합니다. MPC 뒤에 가속을 별도로 더하지 않으며 CruiseMaxVals, 곡선, 끼어들기와 위험거리 제한은 유지합니다. 차로 변경 시작·마무리 중에는 강화와 4~5단계 TF 예외를 끕니다. 0~4단계는 새 레이더 앞차를 만나면 기본 거리보다 큰 여유의 50%를 추가 TF 후보로 받아들입니다. 이후에는 실제 간격 증가로 새로 생긴 후보 증가분만 보충하며, 같은 여유를 반복해서 채우지 않습니다. 기본 TF와 추가 여유의 합은 최대 2.5초이며 더 큰 기본 TF는 줄이지 않습니다. 추가 TF의 회수 속도는 두 단계 필터로 완만하게 이어지고 0단계가 가장 느립니다. MPC 미래 예측에도 같은 수용·회수 규칙을 적용합니다. 정지한 앞차에는 유지하고 저속차에는 더 천천히 회수합니다. 5단계에는 추가 TF를 적용하지 않습니다. 기존 상대 접근속도 기반 추가 거리는 이 기능으로 대체하며 중복 적용하지 않습니다. Safe 모드의 4~5단계는 기존 출발 반응과 가속 강화 시작을 유지합니다. 자차가 앞차보다 강하게 가속하면서 목표 간격을 따라잡을 때만 미래의 양의 가속 상한을 점진적으로 낮춥니다. 앞차가 다시 가속하거나 간격이 충분히 벌어지면 추가 제한을 해제합니다. 이 Safe 가속 상한 보정 자체는 차간 여유를 추가하지 않으며, 기존 Safe 가속 상한·TF 처리와 제동 제한은 유지합니다. 감속 미리보기는 반응 단계와 별도로 동작합니다. 상대 가속도가 줄거나 앞차가 레이더·비전 사이에서 전환되거나 사라져도, 제어 중에는 남은 보정을 점진적으로 해제합니다. 가속·브레이크 페달 개입이나 종방향 제어 종료 시에는 초기화합니다.

<!-- CARROT:AUTO:BEGIN LeadAccelResponse -->
<!-- CARROT:AUTO:SOURCE facts="e4f4ec56ca05b3b0c015ddd72171469bc53efd2e8d61b91be3af2976beb252ea" semantic="75849d33c5333e24a642f0c93e4e8bd1939705898a0fd01d344079a2c9782755" review="needs_review" -->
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
<!-- CARROT:REVIEW reviewed-for="75849d33c5333e24a642f0c93e4e8bd1939705898a0fd01d344079a2c9782755" reviewed-at="2026-09-11T22:54:05.041905+00:00" -->
<!-- CARROT:SECTION:BEGIN BEHAVIOR -->
### 동작

낮은 단계는 차간 여유를 천천히 회수하고, 높은 단계는 앞차 가속에 더 적극적으로 반응합니다. 0은 가속 강화를 끄고 여유 회수를 가장 완만하게 하며, 5는 추가 TF 없이 기존 최대 추종을 유지합니다.

0~4는 새 레이더 앞차에서 기본 목표보다 큰 여유의 절반을 처음 받아들이고, 이후에는 실제 간격 증가로 새로 생긴 후보 증가분만 보충합니다. 같은 여유를 반복해서 채우지 않으며, 추가 TF의 회수 속도는 두 단계 필터로 완만하게 이어집니다.

MPC 미래 예측에도 같은 여유 수용·회수 규칙을 적용합니다. 새 앞차 여유의 적용 시작과 끝도 완만하게 연결합니다.

출발 뒤 앞차 가속이 잠깐 낮아져도 간격 증가가 이어지면 수용할 수 있습니다. 정지차에는 추가 TF를 유지하고 저속차에는 천천히 회수합니다.

1~4의 가속 강화는 점진적으로 시작하며, 4~5는 앞차가 가속하고 간격이 벌어질 때 선택한 차간 설정을 우선합니다. Safe 모드 4~5의 기존 양의 가속 상한 보정도 유지합니다.

감속 미리보기는 반응 단계와 별도로 동작합니다. 상대 가속도가 줄거나 앞차가 레이더·비전 사이에서 전환되거나 사라져도, 제어 중에는 남은 보정을 점진적으로 해제합니다. 가속·브레이크 페달 개입이나 종방향 제어 종료 시에는 초기화합니다.
<!-- CARROT:SECTION:END BEHAVIOR -->
<!-- CARROT:SECTION:BEGIN USAGE -->
### 사용

주행모드와 기본 차간을 고정하고 한 단계씩 비교합니다. 출발 지연, 접근 중 감속과 속도를 맞춘 뒤 간격 회복을 함께 확인합니다.
<!-- CARROT:SECTION:END USAGE -->
<!-- CARROT:SECTION:BEGIN REFERENCE -->
### 참고

추가 TF는 MPC의 거리 선호에만 적용합니다. 기존 접근 여유를 대체하며 실제 앞차 위치, 기본 제동 제약과 가속 한계를 유지합니다.

[선행차 반응 상세 설명](https://github.com/ajouatom/openpilot/blob/carrot-wip/docs/user/ko/cruise-gap.md#lead-response)
<!-- CARROT:SECTION:END REFERENCE -->
<!-- CARROT:MANUAL:END LeadAccelResponse -->

<!-- CARROT:SETTING:END LeadAccelResponse -->

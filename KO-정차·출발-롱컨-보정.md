<!-- CARROT:GENERATED schema="1" locale="ko" group="CRUISE_STOPGO" param="StopGoLongAssist" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# 정차·출발 롱컨 보정

**메뉴:** 주행 제어 \> 크루즈·차간 \> 정차·재출발

---

<!-- CARROT:SETTING:BEGIN StopGoLongAssist -->
<a id="StopGoLongAssist"></a>

## 정차·출발 롱컨 보정

`StopGoLongAssist`

0:끔(기존 동작), 1:감속+정지 보정+굴림 제동, 2:1+출발 보정, 3:2+부드러운 정지 감속·정지·출발·부드러운 정지 보정은 MPC acc 모드에서만 동작합니다(blended 미동작). 굴림 제동과 CAN-FD 출발 jerk는 모드와 무관하게 동작합니다. 감속 보정(1 이상): 목표 차간보다 가깝고 앞차보다 0.3m/s 넘게 빠르게 다가가며 앞차 가속이 0.3m/s² 이하이면, 차간을 최대 +0.3초 늘리고 거리 유지 비중을 최대 4배로 올려 일찍 감속합니다. 45km/h 이하 전부, 65km/h까지 선형 감소, 그 위 미동작입니다. 단, 레이더 앞차와 시간 차간 0.9초 미만에서 1m/s 넘게 다가가면 속도와 무관하게 전부 적용합니다. 앞차가 -0.5m/s²보다 세게 감속하면 반응도 빠르게 합니다(같은 45~65km/h 감소). 차로변경 중에는 늘리지 않습니다. 정지 보정(1 이상): 0.1~3m/s에서 이미 감속 계획 중이고 앞차가 서 있으면(0.3m/s 미만), 정지거리에 서는 등감속 이상으로 제동합니다(최대 -1.5). 굴림 제동(1 이상, 현대·기아 CAN-FD 롱컨): 정지 후 SCC가 hold를 한 번도 확인하지 않은 채 차가 움직이면, StopReq를 유지한 채 hold 확인 때까지 -0.5로 제동합니다. 출발 보정(2 이상): 정지 후 3초 안, 3m/s 미만에서 안정된 레이더 앞차가 0.3m/s 넘게 빠르고 0.1m/s² 넘게 가속 중이며 2.5m보다 멀면, 정지거리보다 가까워도 바로 출발하고 가속을 최소 1.2(가속 상한 이내)로 올립니다. 신호 정지(e2eStop·e2eStopped)·적색 신호 중이거나 Carrot 목표 속도가 0이면 하지 않습니다. 현대·기아 CAN-FD 롱컨은 정지 후 3초 안, 3m/s 미만에서 가속할 때 jerk 상한을 최소 3.0으로 올립니다. 부드러운 정지(3): 0.1~2m/s에서 앞차가 서 있으면 감속 한도를 2m/s의 -1.5에서 0.5m/s의 -0.5까지 선형으로 줄입니다. 정지거리보다 가까이 설 수 있지만 앞차와 2.5m 안쪽으로 들어가지 않는 만큼만 줄입니다. 정지·출발·부드러운 정지 보정은 가속·브레이크 페달, 소프트 홀드, 차로변경 중에는 쉽니다. 출발 가속과 부드러운 정지는 MPC가 첫 번째 앞차를 기준으로 제한하고 두 번째 앞차가 없을 때 적용됩니다. 강제 감속 중에는 기존 제동을 유지하며, 출발 가속은 현재 목표 속도와 가속 상한을 따릅니다.

<!-- CARROT:AUTO:BEGIN StopGoLongAssist -->
<!-- CARROT:AUTO:SOURCE facts="cfffc5614e8441ac249b8e9143bcc6acc6f7d83e84a5dc831e8d3f1986e69c9e" semantic="07bee9db42d08cbb5817328b37e382abb9aee557ad54ff51baf6522df4b94cc8" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **종류:** 구간 선택
- **기본값:** `0`
- **범위:** `0` ~ `3`
- **변경 단위:** `1`
- **메뉴:** 주행 제어 \> 크루즈·차간 \> 정차·재출발
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END StopGoLongAssist -->

<!-- CARROT:MANUAL:BEGIN StopGoLongAssist -->
<!-- CARROT:REVIEW reviewed-for="07bee9db42d08cbb5817328b37e382abb9aee557ad54ff51baf6522df4b94cc8" reviewed-at="2026-11-16T08:00:00+09:00" -->
<!-- CARROT:SECTION:BEGIN BEHAVIOR -->
### 동작

단계 1은 앞차 접근 감속·저속 정지·미확인 홀드 후 굴림 제동을 적용합니다. 단계 2는 출발 가속과 CAN-FD 출발 jerk 보정을 더하고, 단계 3은 마지막 정지 구간의 제동을 완화합니다.
<!-- CARROT:SECTION:END BEHAVIOR -->

<!-- CARROT:SECTION:BEGIN USAGE -->
### 사용

출발 가속과 제동 완화는 첫 번째 앞차가 MPC를 제한하고 두 번째 앞차가 없을 때 적용됩니다. 강제 감속은 기존 제동을 유지하며 출발 가속은 목표 속도와 가속 상한을 따릅니다. 가속·브레이크 입력, 소프트 홀드, 차로변경 중에는 정지·출발 보정이 쉽니다.
<!-- CARROT:SECTION:END USAGE -->
<!-- CARROT:MANUAL:END StopGoLongAssist -->

<!-- CARROT:SETTING:END StopGoLongAssist -->

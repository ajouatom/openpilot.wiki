<!-- CARROT:GENERATED schema="1" locale="ko" group="INDICATOR_AUTO" param="ManualLaneChangeIndicator" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# 수동 차선변경 깜박이(시험)

**메뉴:** 차량·하드웨어 \> 깜박이 제어 \> 자동 점등

---

<!-- CARROT:SETTING:BEGIN ManualLaneChangeIndicator -->
<a id="ManualLaneChangeIndicator"></a>

## 수동 차선변경 깜박이(시험)

`ManualLaneChangeIndicator`

5km/h 이상에서 운전자 조향과 차선 접근을 감지해 깜박이만 켬. 우측은 차선 밖 도로 가장자리까지 2.5m 이상 필요. 좌측은 중앙선에서도 켜질 수 있음.

<!-- CARROT:AUTO:BEGIN ManualLaneChangeIndicator -->
<!-- CARROT:AUTO:SOURCE facts="0d4e66b7df5a5676a7a0fcaf0cb1c35aa064719fa67100ef7147cf6260b35523" semantic="f91b1cd9cd447f87149cf31b1981a8323638db8d66ec03e2465214525366d8cb" review="current" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **종류:** 토글
- **기본값:** `0`
- **범위:** `0` ~ `1`
- **메뉴:** 차량·하드웨어 \> 깜박이 제어 \> 자동 점등
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END ManualLaneChangeIndicator -->

<!-- CARROT:MANUAL:BEGIN ManualLaneChangeIndicator -->
<!-- CARROT:REVIEW reviewed-for="f91b1cd9cd447f87149cf31b1981a8323638db8d66ec03e2465214525366d8cb" reviewed-at="2026-12-18T03:23:26.022247+00:00" -->
<!-- CARROT:SECTION:BEGIN BEHAVIOR -->
### 동작

켜면 수동 조향과 차선 접근을 관찰하여 깜박이를 요청합니다. 끄면 이 수동 차선변경 감지만 중지하며, 수동 턴과 ATC는 각자의 설정을 따릅니다.

수동 차선변경은 우측 차선과 도로 가장자리 사이의 추정 간격을 세 지점에서 확인합니다. 한 곳이라도 2.5m 미만이거나 확인할 수 없으면 우측 점등을 시작하지 않습니다. 접근 중 여유가 생기면 다시 판단합니다. 점등 후 유지와 수동 우회전에는 이 제한을 적용하지 않습니다. 5km/h 이상, 같은 방향 조향 의도와 실제 차선 접근, 차로 폭·경계 연속성·최근 차선 신뢰도 조건은 유지합니다. 자동조향은 요청하지 않습니다. 2초 이내 끝난 접근 신호 뒤에도 같은 방향의 실제 수동 턴을 별도로 확인해 새 요청을 만들며, 반대 방향의 새 차선접근은 연속 1초 소등 후 다시 확인할 수 있습니다. 운전자 레버·반대 램프·입력 오류·취소가 우선하며 자동조향 피드백 격리는 유지합니다. 좌측 중앙선이나 우측의 넓은 갓길에서도 켜질 수 있고, 실제 차로가 있어도 간격이 좁게 추정되면 늦게 켜지거나 켜지지 않을 수 있습니다.
기존 수동 점등 중 최근 0.25초 안에 경계 0.5m 이내까지 접근했다면, 경계가 잠깐 물러나는 현상을 최대 0.25초 확인합니다. 양쪽 차선의 같은 방향 재배정이 확인된 Panda/SPAS 요청은 기존 첫 송신 기준 최소 2초를 적용하고, 재점등 대기는 확인된 차선 넘김 시점을 기준으로 계산합니다. 실제 반대 조향·레버·입력 오류는 즉시 취소합니다.
<!-- CARROT:SECTION:END BEHAVIOR -->
<!-- CARROT:MANUAL:END ManualLaneChangeIndicator -->

<!-- CARROT:SETTING:END ManualLaneChangeIndicator -->

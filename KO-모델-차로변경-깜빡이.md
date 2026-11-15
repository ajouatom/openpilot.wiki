<!-- CARROT:GENERATED schema="1" locale="ko" group="VEH_CANFD" param="CanfdBlinkerKickModelMode" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# 모델 차로변경 깜빡이

**메뉴:** 차량·하드웨어 \> CANFD·HDA

---

<!-- CARROT:SETTING:BEGIN CanfdBlinkerKickModelMode -->
<a id="CanfdBlinkerKickModelMode"></a>

## 모델 차로변경 깜빡이

`CanfdBlinkerKickModelMode`

리모컨·앱·음성·내비가 시작한 모델 차로변경에도 그 방향 깜빡이를 켭니다. 「차로변경 깜빡이 자동」(CanfdBlinkerKick)이 켜져 있어야 하고 같은 송신 방식을 씁니다. 대상 차량·배선도 같습니다(아이오닉5 PE·아이오닉9·그랜저 GN7, 카메라 SCC CAN-FD). 0: 유지(기본). 차로변경 동안 켜 두고, 차 중심이 새 차로로 차로 폭의 60% 들어가면 끕니다(최소 1초, 최대 10초). 1: 끔. 모델 차로변경에는 켜지 않습니다. 2/3/4: 3/5/7번. 순정 원터치처럼 정한 횟수만 깜빡이며, 차로변경이 먼저 끝나도 횟수를 채웁니다. - 운전자가 핸들로 선을 넘을 때의 깜빡임은 이 설정과 무관하게 1초입니다. - 자동 점등의 램프 피드백은 마지막 기록 후 최소 12초와 연속 1초 소등까지 보호합니다. Kick이 외부 출력 종료와 독점 소유권을 확인한 동안, 검증된 실제 레버의 새 조작은 보호시간 중에도 즉시 일반 차로변경 요청으로 전달됩니다. 실제 레버 조작은 Kick 출력을 중단하며, 차로·사각지대·속도·조향 확인 조건을 따릅니다. 레버 신호가 누락되거나 오래되면 해당 보호시간 동안 램프만으로 운전자 요청을 추정하지 않습니다. - 운전자 깜빡이로 시작한 차로변경, 크루즈 CANCEL 중, 시작 순간 램프가 이미 켜져 있을 때는 켜지 않습니다. 차로변경이 취소되면 바로 끕니다.

<!-- CARROT:AUTO:BEGIN CanfdBlinkerKickModelMode -->
<!-- CARROT:AUTO:SOURCE facts="19cfd14cbd2efeceb0024c96e11eb97448b20c9a585c4ebddadd991023dba703" semantic="b02b0ff91272180088cdde30f5960dea6b61b5650f6266f80020dd1250448f3a" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **종류:** 선택
- **기본값:** 유지 (기본) (`0`)
- **범위:** 유지 (기본) (`0`) ~ 7번 (`4`)
- **변경 단위:** `1`
- **선택지:** `0` 유지 (기본), `1` 끔, `2` 3번, `3` 5번, `4` 7번
- **메뉴:** 차량·하드웨어 \> CANFD·HDA
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END CanfdBlinkerKickModelMode -->

<!-- CARROT:MANUAL:BEGIN CanfdBlinkerKickModelMode -->
<!-- CARROT:REVIEW reviewed-for="b02b0ff91272180088cdde30f5960dea6b61b5650f6266f80020dd1250448f3a" reviewed-at="2026-11-16T08:40:00+09:00" -->
<!-- CARROT:SECTION:BEGIN BEHAVIOR -->
### 동작

유지는 모델 차로변경 동안 램프를 유지하고 차 중심이 새 차로 폭의 60%에 도달하면 종료합니다. 끔은 모델 차로변경 출력을 끄며, 3·5·7번 선택은 1회당 0.7초로 계산한 시간 동안 출력합니다.
<!-- CARROT:SECTION:END BEHAVIOR -->

<!-- CARROT:SECTION:BEGIN USAGE -->
### 사용

차로변경 깜빡이 자동이 켜져 있어야 합니다. 차로변경 취소 시 출력이 끝나며, 수동 차선 넘기 출력은 약 1초입니다. 외부 장치 출력 종료와 Kick 독점 소유권을 확인한 상태에서 유효한 새 물리 레버 조작이 들어오면, 자동 점등 피드백 격리 중에도 정상 차로변경 판단에 전달하고 Kick 출력을 중단합니다. 레버 데이터가 없거나 오래되면 해당 격리를 유지합니다.
<!-- CARROT:SECTION:END USAGE -->
<!-- CARROT:MANUAL:END CanfdBlinkerKickModelMode -->

<!-- CARROT:SETTING:END CanfdBlinkerKickModelMode -->

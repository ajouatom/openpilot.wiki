<!-- CARROT:GENERATED schema="1" locale="ko" group="VEH_RADAR" param="EnableRadarTracks" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# 레이더트랙,SCC레이더설정(0)

**메뉴:** 차량·하드웨어 \> 레이더

---

<!-- CARROT:SETTING:BEGIN EnableRadarTracks -->
<a id="EnableRadarTracks"></a>

## 레이더트랙,SCC레이더설정(0)

`EnableRadarTracks`

-2: VOACC 비전 only 시험 -1: 비전매치 없이 SCC 항상 사용, SCC 없으면 비전 0: SCC 비전매치, 실패하면 비전 1: SCC 없이 프런트 레이더 비전매치, 실패하면 비전 2: 프런트 레이더 + 저속 SCC 비전매치, 실패하면 비전 3: 프런트 레이더 비전매치 실패 시 SCC 항상 사용, SCC 없으면 비전 ※ 새 비전은 prob 0.40 이상, 강제 SCC는 횡좌표 무시 ※ 레거시 Mando 32/64슬롯 자동 지원

<!-- CARROT:AUTO:BEGIN EnableRadarTracks -->
<!-- CARROT:AUTO:SOURCE facts="65bf37b4f4af0fac35f2f914fe31f755f02af25110f4ad7c20610b3c7de12f13" semantic="838d81486748755534ae9b3220ce2fdba3cbdd36e00058ce8af5e0820c03b8c0" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **종류:** 선택
- **기본값:** `0`
- **범위:** `-2` ~ `3`
- **변경 단위:** `1`
- **메뉴:** 차량·하드웨어 \> 레이더
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END EnableRadarTracks -->

<!-- CARROT:MANUAL:BEGIN EnableRadarTracks -->
<!-- CARROT:REVIEW reviewed-for="3cf7c6bc1b0e46e53e8ec354e204b3ccc27240cc271b8b53c5acf6007208e881" reviewed-at="2026-07-24T16:44:29+09:00" -->
<!-- CARROT:SECTION:BEGIN BEHAVIOR -->
### 동작

선택값에 따라 L1에 사용할 센서와 비전 매칭 여부가 달라집니다.

- `-2` — 비전 전용 시험입니다.
- `-1` — 비전 매칭 없이 SCC를 사용하고, SCC가 없으면 비전을 사용합니다.
- `0` — SCC와 비전을 매칭하며, 실패하면 비전을 사용합니다.
- `1` — SCC 없이 전방 레이더와 비전을 매칭하며, 실패하면 비전을 사용합니다.
- `2` — 전방 레이더와 저속 SCC를 비전에 매칭하며, 실패하면 비전을 사용합니다.
- `3` — 전방 레이더와 비전 매칭이 실패하면 SCC를 사용하고, SCC가 없으면 비전을 사용합니다.

새 정지 전방 레이더 객체는 대응하는 비전 또는 동일 물체의 코너 검출로 확인해야 L1이 됩니다. 먼 거리에서 오래 관측되거나 트랙 상태가 높다는 이유만으로 승인하지 않으며, 코너 확인은 거리·횡위치·속도 일치가 연속으로 유지돼야 합니다.

비전의 위치·속도와 일치하는 이동 레이더가 별도로 확인되면, 그 비전을 다른 정지 반사체의 승인·유지 근거로 사용하지 않습니다. 가까운 고품질 정지 반사점도 해당 이동 차량과 속도가 모순되면 자체적으로 대응하는 코너 근거가 필요합니다. 코너 확인 이력은 선택한 객체에만 부여합니다. 비전과 거리·속도가 모두 벌어진 프런트 단독 객체는 더 가깝더라도 해제합니다.

동일 객체의 코너 확인이 없는 미확정 정지 프런트의 비전 근거가 허용된 0.10초 공백을 넘겨 끊기면, 객체와 확인 시작 시각을 함께 초기화합니다. 다시 검출되면 3프레임과 새로운 0.25초 확인을 모두 채워야 하며, 이전 검출의 경과시간을 이어 쓰지 않습니다.

이미 L1로 선택한 이동 프런트 차량은 비전보다 8m 넘게 멀다는 이유만으로 버리지 않고, 모델의 거리 불확실도를 함께 반영합니다. 레이더와 비전 모두 속도가 4m/s를 넘고 모델 경로 중앙에 있어야 하며, 같은 프런트가 0.15초를 넘는 공백 없이 실측되고 위치·속도가 연속되어야 합니다. 이때 비전보다 멀어도 허용하는 차이는 `max(8m, min(15m, 비전 거리의 15%, 1.5 × xStd))`입니다. 새 ID, 매칭 소실, 유효하지 않은 경로, 위치·속도 급변, 오차가 작은 가까운 비전에는 이 유지 허용치를 물려주지 않습니다. 별도의 확인 지연을 추가하지 않으며, 더 가까운 프런트가 새로 잘 매칭되면 그 차량이 L1이 됩니다. 유지한 L1의 거리·속도는 레이더 값을 사용하고 비전 값과 평균내지 않습니다.
<!-- CARROT:SECTION:END BEHAVIOR -->

<!-- CARROT:SECTION:BEGIN USAGE -->
### 사용

지원되는 레이더 구성에서 한 항목씩 변경하고, 같은 선행차·끼어들기 조건에서 탐지와 추적을 확인합니다.
<!-- CARROT:SECTION:END USAGE -->

<!-- CARROT:SECTION:BEGIN REFERENCE -->
### 참고

<!-- CARROT:NOTICE level="WARNING" -->
> [!WARNING]
> 물리적 레이더 장착 여부만으로 지원을 판단할 수 없습니다. 동일 차량 구성에서 메시지 수신과 추적 결과를 확인해야 합니다.
<!-- CARROT:NOTICE:END -->

[관련 사용자 가이드](https://github.com/ajouatom/openpilot/blob/carrot-wip/docs/user/ko/radar.md)
<!-- CARROT:SECTION:END REFERENCE -->
<!-- CARROT:MANUAL:END EnableRadarTracks -->

<!-- CARROT:SETTING:END EnableRadarTracks -->

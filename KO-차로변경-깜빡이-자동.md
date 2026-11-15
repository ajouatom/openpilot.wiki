<!-- CARROT:GENERATED schema="1" locale="ko" group="VEH_CANFD" param="CanfdBlinkerKick" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# 차로변경 깜빡이 자동

**메뉴:** 차량·하드웨어 \> CANFD·HDA

---

<!-- CARROT:SETTING:BEGIN CanfdBlinkerKick -->
<a id="CanfdBlinkerKick"></a>

## 차로변경 깜빡이 자동

`CanfdBlinkerKick`

0: 끔(기본), 1: 켬. 운전자가 깜빡이 없이 핸들로 차선을 넘어가기 시작하면 그 방향 깜빡이를 약 1초(2번 정도) 켭니다. - 대상: 아이오닉5 PE·아이오닉9·그랜저 GN7을 카메라 SCC(HyundaiCameraSCC 1~3) CAN-FD로 쓰는 경우만. 네이티브 송신은 이 조건에서 지원됩니다. - 판단: 모델 차선 기준. 최근 3초 안에 양쪽 차선이 보였고, 차가 한쪽 선으로 다가가며, 1초 안에 운전자가 그쪽으로 조향 토크를 줄 때만 켭니다. D단이면 속도·인게이지와 무관합니다. - 켜지 않는 경우: 그쪽에 2초 안에 황색선이 보였을 때, 선 너머가 도로 끝일 때, 모델 차로변경 중, 깜빡이가 이미 켜져 있을 때. - 방식: 자동주차 ECU(0x7B1)에 잠시 멈춤을 요청하고 SPAS2(0x16A) 깜빡이 명령을 보낸 뒤 기본 세션으로 되돌립니다. 송신 방식은 「차로변경 깜빡이 송신 방식」을 따릅니다. - 적용: 켜기는 다음 OnRoad 시작부터, 끄기는 주행 중에도 바로 적용됩니다. 이 기능용 송신을 허용하는 갱신된 panda 펌웨어가 필요합니다. - 「CAN-FD SPAS 깜박이 사용」(CanfdBlinkerControl)과 같은 메시지를 씁니다. 이 설정이 켜져 있으면 다음 OnRoad 시작 때 그 설정을 끕니다. - 리모컨·내비 등 모델 차로변경에도 켜려면 「모델 차로변경 깜빡이」를 설정합니다. USB2CAN·BT2CAN 깜박이 출력은 이 설정을 켜면 차종과 관계없이 즉시 중단됩니다. Kick은 외부 출력의 소유권과 잔여 명령 만료를 확인한 뒤 시작합니다. 자동 점등의 램프 피드백은 마지막 기록 후 최소 12초와 연속 1초 소등까지 보호합니다. Kick이 외부 출력 종료와 독점 소유권을 확인한 동안, 검증된 실제 레버의 새 조작은 보호시간 중에도 즉시 일반 차로변경 요청으로 전달됩니다. 실제 레버 조작은 Kick 출력을 중단하며, 차로·사각지대·속도·조향 확인 조건을 따릅니다. 레버 신호가 누락되거나 오래되면 해당 보호시간 동안 램프만으로 운전자 요청을 추정하지 않습니다.

<!-- CARROT:AUTO:BEGIN CanfdBlinkerKick -->
<!-- CARROT:AUTO:SOURCE facts="3b11785b01e97dd5f897045a2b2b362da980f72d91c171d1b1bc7ba1aac10def" semantic="c70ceaa518d79284ca71d10831390b0121cafb55162d59b5490e3b78a11a2ef5" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **종류:** 토글
- **기본값:** `0`
- **범위:** `0` ~ `1`
- **메뉴:** 차량·하드웨어 \> CANFD·HDA
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END CanfdBlinkerKick -->

<!-- CARROT:MANUAL:BEGIN CanfdBlinkerKick -->
<!-- CARROT:REVIEW reviewed-for="c70ceaa518d79284ca71d10831390b0121cafb55162d59b5490e3b78a11a2ef5" reviewed-at="2026-11-16T08:40:00+09:00" -->
<!-- CARROT:SECTION:BEGIN BEHAVIOR -->
### 동작

아이오닉5 PE·아이오닉9·그랜저 GN7의 카메라 SCC CAN-FD 구성에서 수동 차선 넘기와 선택한 모델 차로변경에 깜박이를 켭니다. 켜면 모든 차종에서 USB2CAN·BT2CAN 출력이 중단되고, Kick은 외부 명령 만료와 독점 소유권을 확인한 뒤 송신합니다.
<!-- CARROT:SECTION:END BEHAVIOR -->

<!-- CARROT:SECTION:BEGIN USAGE -->
### 사용

갱신된 Panda 펌웨어와 다음 OnRoad 시작이 필요합니다. 끄기는 즉시 적용됩니다. 자동 점등 피드백은 마지막 기록 후 최소 12초가 지나고 양쪽 램프가 1초간 꺼질 때까지 격리합니다. 외부 장치의 출력이 끝나고 Kick이 독점 소유권을 확보한 상태에서 유효한 새 물리 레버 조작을 확인하면, 이 시간 안에도 정상 차로변경 판단에 즉시 전달하고 Kick 출력을 중단합니다. 차로·사각지대·속도·조향 확인 조건은 적용됩니다. 레버 데이터가 없거나 오래되면 이 시간 동안 램프 상태만으로는 운전자 요청을 인정하지 않습니다.
<!-- CARROT:SECTION:END USAGE -->
<!-- CARROT:MANUAL:END CanfdBlinkerKick -->

<!-- CARROT:SETTING:END CanfdBlinkerKick -->

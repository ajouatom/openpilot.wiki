<!-- CARROT:GENERATED schema="1" locale="ko" group="INDICATOR_OUTPUT" param="CanfdBlinkerKick" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# Panda/SPAS 깜박이 출력

**메뉴:** 차량·하드웨어 \> 깜박이 제어 \> 출력 장치

---

<!-- CARROT:SETTING:BEGIN CanfdBlinkerKick -->
<a id="CanfdBlinkerKick"></a>

## Panda/SPAS 깜박이 출력

`CanfdBlinkerKick`

Panda를 통해 차량 SPAS 메시지로 공통 깜박이 요청을 송신합니다. 기본 꺼짐. 아이오닉5 PE·아이오닉9·그랜저 GN7의 카메라 SCC CAN-FD 구성에서 지원합니다. 자동 점등은 「깜박이 자동제어」와 「수동 차선변경 깜박이」·「수동 회전 깜박이」·모델 관찰 설정을 따릅니다. 점등 시작·유지·종료는 USB2CAN·BT2CAN과 같은 공통 판단을 사용합니다. 자동 깜박이 0에서는 자동 요청이 꺼지며 D단에서 명시적인 블루투스 깜박이 버튼은 단발 요청으로 처리합니다. 켜기는 다음 OnRoad 시작부터, 끄기는 즉시 적용됩니다. 갱신된 Panda 펌웨어가 필요합니다. 켜면 USB2CAN·BT2CAN 출력이 중단되며 외부 명령 만료와 독점 소유권을 확인한 후 송신합니다. 다음 OnRoad 시작 때 기존 CanfdBlinkerControl을 끕니다. 실제 레버 조작은 자동 출력을 중단합니다. 자동 램프 피드백은 조향 요청과 격리하며 검증된 실제 레버 입력은 우선 처리합니다. 공통 요청 종료 시 SPAS 송신을 종료하고 ECU 기본 세션을 복구합니다. 실제 램프의 잔여 점멸 시간은 차량에 따라 달라집니다. 기존 저장값과 공통 자동 점등 설정은 그대로 사용합니다. 이전 모델 차로변경 전용 횟수 설정은 제거되었으며 점등 조건은 공통 설정에서 선택합니다.

<!-- CARROT:AUTO:BEGIN CanfdBlinkerKick -->
<!-- CARROT:AUTO:SOURCE facts="aeb8f847005708a6ab7984553b8cf8929241f2c033be5d90fc59b349853ab9e7" semantic="ed7e95feae665e409cfd5c7a3f0063916a94420be1b03125d4272613290ecf20" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **종류:** 토글
- **기본값:** `0`
- **범위:** `0` ~ `1`
- **메뉴:** 차량·하드웨어 \> 깜박이 제어 \> 출력 장치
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

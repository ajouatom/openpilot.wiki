<!-- CARROT:GENERATED schema="1" locale="ko" group="INDICATOR_AUTO" param="AutoBlinkerControl" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# 깜박이 자동제어

**메뉴:** 차량·하드웨어 \> 깜박이 제어 \> 자동 점등

---

<!-- CARROT:SETTING:BEGIN AutoBlinkerControl -->
<a id="AutoBlinkerControl"></a>

## 깜박이 자동제어

`AutoBlinkerControl`

0: 자동 제어 끔(BT 원터치 유지) 1: 저속 BT 입력·ATC 회전 시 회전 완료까지 점등 2: 1번 + ATC 차선변경 중 점등 지원 장치 필요. 순정 레버 우선. CANCEL로 자동 요청 중단.

<!-- CARROT:AUTO:BEGIN AutoBlinkerControl -->
<!-- CARROT:AUTO:SOURCE facts="ac3ac8a35aafe5f89fa41146bc5b3567ec7ecf2cc76c496526398add9468f265" semantic="fb5870fc72c510c38b1463d92dfd928fba6075a1d53de05fb4047f997df271dd" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **종류:** 구간 선택
- **기본값:** `0`
- **범위:** `0` ~ `2`
- **변경 단위:** `1`
- **메뉴:** 차량·하드웨어 \> 깜박이 제어 \> 자동 점등
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END AutoBlinkerControl -->

<!-- CARROT:MANUAL:BEGIN AutoBlinkerControl -->
<!-- CARROT:REVIEW reviewed-for="e0ecb85fea532699add33a42e471543aa382c66610e9e449e5e3a74c0de08b3e" reviewed-at="2026-11-29T08:09:01.591568+00:00" -->
<!-- CARROT:SECTION:BEGIN BEHAVIOR -->
### 동작

지원 차량에서 BT·ATC의 실제 깜박이 요청과 유지 상태를 관리합니다.

TBT 턴은 실제 회전 진입을 확인한 뒤 이동 중 핸들이 ±20도 이내로 돌아오면 정상 종료합니다. 턴 지점 이후 이동 거리도 종료 판단에 사용합니다. 해당 방향으로 30도 이상 조향한 뒤 운전자가 반대 토크로 0도를 넘어 반대 방향으로 꺾으면 취소합니다.

USB2CAN·BT2CAN에서 전송 승인과 점등을 확인한 TBT 신호는 수신부 driver_override 상태에서도 턴 종료까지 유지합니다. 최초 전송 승인이 없는 경우에는 유지 출력을 시작할 수 없습니다. 새 다음 턴 안내는 현재 턴 완료 후 이어받습니다.

크루즈 CANCEL을 누르면 자동 깜빡이 요청과 유지가 중단됩니다. 주차 중 핸들을 돌려도 새로 켜지지 않으며, SET/RES 또는 +/−로 기존 크루즈 취소 상태를 해제하면 새 동작부터 재개합니다. 직접 쓰는 레버와 블루투스 깜빡이 버튼은 계속 사용할 수 있습니다.

CanfdBlinkerKick이 켜져 있으면 USB2CAN·BT2CAN 깜박이 출력은 중단됩니다. 저장된 자동제어 설정값은 유지되며 Kick을 끈 뒤 정상 연결·소유권 조건을 충족하면 외부 출력이 다시 가능합니다.
지원되는 Panda/SPAS 출력도 이 공통 설정으로 점등 시작·유지·종료를 판단합니다. 차량·하드웨어 > 깜박이 제어에서 출력 장치를 선택하며, Panda/SPAS에서 확인한 실제 레버 조작은 자동 유지 요청을 종료합니다.

차종 이름으로 제한하지 않으며, 규격과 최신 수신이 확인된 USB·BLE·Panda/SPAS 출력에서 공통 판단을 사용합니다. 주소 숫자만 같아서는 충분하지 않으며 CANCEL과 기존 속도·차선·운전자 우선 조건은 유지합니다.
<!-- CARROT:SECTION:END BEHAVIOR -->
<!-- CARROT:MANUAL:END AutoBlinkerControl -->

<!-- CARROT:SETTING:END AutoBlinkerControl -->

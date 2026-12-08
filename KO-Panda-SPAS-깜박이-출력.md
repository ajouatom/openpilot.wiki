<!-- CARROT:GENERATED schema="1" locale="ko" group="INDICATOR_OUTPUT" param="CanfdBlinkerKick" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# Panda/SPAS 깜박이 출력

**메뉴:** 차량·하드웨어 \> 깜박이 제어 \> 출력 장치

---

<!-- CARROT:SETTING:BEGIN CanfdBlinkerKick -->
<a id="CanfdBlinkerKick"></a>

## Panda/SPAS 깜박이 출력

`CanfdBlinkerKick`

Panda를 통해 차량 SPAS 메시지로 공통 깜박이 요청을 송신합니다. 기본 꺼짐. 차종명 제한 없이 ECAN의 SPAS 0x165(24바이트)·0x16A(32바이트)와 레버 0x3C1(8바이트)가 확인된 카메라 SCC CAN-FD 구성에서 지원합니다. 자동 점등은 「깜박이 자동제어」와 「수동 차선변경 깜박이」·「수동 회전 깜박이」·모델 관찰 설정을 따릅니다. 점등 시작·유지·종료는 USB2CAN·BT2CAN과 같은 공통 판단을 사용합니다. 자동 깜박이 0에서는 자동 요청이 꺼지며 D단에서 명시적인 블루투스 깜박이 버튼은 단발 요청으로 처리합니다. 켜기는 다음 OnRoad 시작부터, 끄기는 즉시 적용됩니다. 갱신된 Panda 펌웨어가 필요합니다. 켜면 USB2CAN·BT2CAN 출력이 중단되며 외부 명령 만료와 독점 소유권을 확인한 후 송신합니다. 이전 SPAS 출력과 정차 시험은 삭제되었습니다. 이전 출력만 켜져 있던 경우 새 출력이나 USB2CAN·BT2CAN으로 자동 전환하지 않습니다. 지원 차량에서 이 출력을 직접 켜고 재시작하면 이전 선택을 정리합니다. 실제 레버 조작은 자동 출력을 중단합니다. 자동 램프 피드백은 조향 요청과 격리하며 검증된 실제 레버 입력은 우선 처리합니다. 공통 요청 종료 시 SPAS 송신을 종료하고 ECU 기본 세션을 복구합니다. 실제 램프의 잔여 점멸 시간은 차량에 따라 달라집니다. 기존 저장값과 공통 자동 점등 설정은 그대로 사용합니다. 이전 모델 차로변경 전용 횟수 설정은 제거되었으며 점등 조건은 공통 설정에서 선택합니다. 수동 차로변경·회전의 정상 완료가 빨라도 Panda/SPAS 출력은 첫 송신 요청부터 최소 2초 유지합니다. 실제 레버 조작, 취소, 입력·차선 오류에는 즉시 종료합니다. 실제 점멸 횟수는 차량에 따라 달라집니다. 새 요청 전 CRC와 연속 카운터가 유효한 순정 SPAS 프레임 10개 및 최신 중립 레버를 확인합니다. ECU 통신을 일시 중단한 동안에도 레버 수신은 계속 필요합니다. 같은 CAN 주소만으로 호환성을 보장하지 않습니다. 블루투스 깜박이 버튼의 유효한 단발 요청은 실제 같은 방향 램프가 켜지면 기존 차선변경 판단으로 전달합니다. 시속 30km 이상에서 조향 보조와 기존 차선·사각지대·조향 확인 조건을 만족해야 시작하며, 모델 관찰·수동 회전 자동 점등은 차선변경 요청으로 바꾸지 않습니다. 요청 종료나 리모컨 연결 끊김 뒤의 잔여 점멸은 새 차선변경을 시작하지 않습니다.

<!-- CARROT:AUTO:BEGIN CanfdBlinkerKick -->
<!-- CARROT:AUTO:SOURCE facts="287b7317cf904cad7e6cdd3b366e33858000b5e25c47760068696f77684b1c12" semantic="696c930554339f1348d5a2aa9204be7206a71e1bd4a49afa00592d46a0745f2b" review="current" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **종류:** 토글
- **기본값:** `0`
- **범위:** `0` ~ `1`
- **메뉴:** 차량·하드웨어 \> 깜박이 제어 \> 출력 장치
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END CanfdBlinkerKick -->

<!-- CARROT:MANUAL:BEGIN CanfdBlinkerKick -->
<!-- CARROT:REVIEW reviewed-for="696c930554339f1348d5a2aa9204be7206a71e1bd4a49afa00592d46a0745f2b" reviewed-at="2026-12-08T11:16:28.930360+00:00" -->
<!-- CARROT:SECTION:BEGIN BEHAVIOR -->
### 동작

SPAS·레버 규격이 확인된 카메라 SCC CAN-FD 구성에서 공통 깜박이 요청을 Panda/SPAS로 송신합니다. 자동 점등 여부와 수동 차로변경·회전·모델 관찰은 기존 공통 설정을 따르며, 점등 유지와 종료도 같은 정책을 사용합니다.

Panda/SPAS 수동 차로변경·회전은 정상 완료가 빨라도 첫 송신 요청부터 최소 2초 유지합니다. 송신 준비 중에는 관찰 시작부터 최대 2초 동안 정상 완료를 늦춥니다. 레버 조작, 취소, 기능 끄기, 반대 방향 램프, 입력·차선 오류는 즉시 종료하며 실제 점멸 횟수는 차량에서 확인해야 합니다.

차종 이름으로 제한하지 않으며, 규격과 최신 수신이 확인된 USB·BLE·Panda/SPAS 출력에서 공통 판단을 사용합니다. 주소 숫자만 같아서는 충분하지 않으며 CANCEL과 기존 속도·차선·운전자 우선 조건은 유지합니다. ECAN의 0x165 24바이트·0x16A 32바이트·0x3C1 8바이트가 필요합니다. 새 요청 전에 순정 SPAS의 CRC·연속 카운터 10프레임과 최신 중립 레버를 확인하며, ECU를 잠시 중단해도 레버 수신은 계속 필요합니다.
블루투스 깜박이 버튼의 유효한 단발 요청은 실제 같은 방향 램프가 켜지면 기존 차선변경 판단으로 전달합니다. 시속 30km 이상에서 조향 보조와 기존 차선·사각지대·조향 확인 조건을 만족해야 시작하며, 모델 관찰·수동 회전 자동 점등은 차선변경 요청으로 바꾸지 않습니다. 요청 종료나 리모컨 연결 끊김 뒤의 잔여 점멸은 새 차선변경을 시작하지 않습니다.

<!-- CARROT:SECTION:END BEHAVIOR -->

<!-- CARROT:SECTION:BEGIN USAGE -->
### 사용

깜박이 자동제어와 필요한 관찰 기능을 선택하고 다음 OnRoad 시작부터 사용합니다. 기존 저장값을 사용하며 자동제어 0에서는 자동 점등이 꺼집니다. 독립적인 모델 점멸 횟수 설정은 제거했습니다.
이전 SPAS 출력과 정차 시험 메뉴는 삭제되었습니다. 이전 출력만 켜져 있었다면 새 출력이나 USB2CAN·BT2CAN으로 자동 전환하지 않습니다. 지원 차량에서 `Panda/SPAS 깜박이 출력`을 직접 켜고 재시작하면 이전 선택을 정리합니다. 현재 Panda/SPAS 출력 및 송신 방식의 저장값은 유지됩니다.
<!-- CARROT:SECTION:END USAGE -->

<!-- CARROT:SECTION:BEGIN REFERENCE -->
### 참고

갱신된 Panda 펌웨어가 필요합니다. 켜면 USB2CAN·BT2CAN 송신을 중지하고 외부 명령 만료와 독점 소유권을 확인합니다. 검증된 실제 레버 조작은 TBT 회전 유지도 종료합니다. 요청 종료 후 실제 램프의 잔여 점멸은 차량에 따라 달라집니다.
<!-- CARROT:SECTION:END REFERENCE -->

<!-- CARROT:MANUAL:END CanfdBlinkerKick -->

<!-- CARROT:SETTING:END CanfdBlinkerKick -->

<!-- CARROT:GENERATED schema="1" locale="ko" group="INDICATOR_OUTPUT" param="CanfdBlinkerKick" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# Panda/SPAS 깜박이 출력

**메뉴:** 차량·하드웨어 \> 깜박이 제어 \> 출력 장치

---

<!-- CARROT:SETTING:BEGIN CanfdBlinkerKick -->
<a id="CanfdBlinkerKick"></a>

## Panda/SPAS 깜박이 출력

`CanfdBlinkerKick`

지원 차량에서 USB2CAN·BT2CAN 대신 Panda/SPAS로 깜박이를 제어함. 켬: 다음 주행부터 적용 끔: 즉시 중단 Panda 펌웨어 업데이트·재시작 후 실제 점등 확인 필요.

<!-- CARROT:AUTO:BEGIN CanfdBlinkerKick -->
<!-- CARROT:AUTO:SOURCE facts="c2045682a826ace1ba460f4a5632c9722ffee771725db5e5b6c2610af2be5dfa" semantic="4ae8372a433645d896a3553d9da83cbec9e651e8cdac8e8ca3ca7216f05ded6a" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **종류:** 토글
- **기본값:** `0`
- **범위:** `0` ~ `1`
- **메뉴:** 차량·하드웨어 \> 깜박이 제어 \> 출력 장치
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END CanfdBlinkerKick -->

<!-- CARROT:MANUAL:BEGIN CanfdBlinkerKick -->
<!-- CARROT:REVIEW reviewed-for="6fbcc4c38b9d02fecb3b6e2c15ebb78283907e078f3e6950febbcd4d281baaa6" reviewed-at="2026-12-11T10:59:30.122918+00:00" -->
<!-- CARROT:SECTION:BEGIN BEHAVIOR -->
### 동작

SPAS·레버 규격이 확인된 카메라 SCC CAN-FD 구성에서 공통 깜박이 요청을 Panda/SPAS로 송신합니다. 자동 점등 여부와 수동 차로변경·회전·모델 관찰은 기존 공통 설정을 따르며, 점등 유지와 종료도 같은 정책을 사용합니다.

Panda/SPAS 수동 차로변경·회전은 정상 완료가 빨라도 첫 송신 요청부터 최소 2초 유지합니다. 송신 준비 중에는 관찰 시작부터 최대 2초 동안 정상 완료를 늦춥니다. 레버 조작, 취소, 기능 끄기, 반대 방향 램프, 입력·차선 오류는 즉시 종료하며 실제 점멸 횟수는 차량에서 확인해야 합니다.

차종 이름으로 제한하지 않으며, 규격과 최신 수신이 확인된 USB·BLE·Panda/SPAS 출력에서 공통 판단을 사용합니다. 주소 숫자만 같아서는 충분하지 않으며 CANCEL과 기존 속도·차선·운전자 우선 조건은 유지합니다. ECAN의 0x165 24바이트·0x16A 32바이트와 레버 0x3C1 또는 0x417(각 8바이트)이 필요합니다. 새 요청 전에 순정 SPAS의 CRC·연속 카운터 10프레임과 최신 중립 레버를 확인하며, ECU를 잠시 중단해도 레버 수신은 계속 필요합니다.
블루투스 깜박이 버튼의 유효한 단발 요청은 실제 같은 방향 램프가 켜지면 기존 차선변경 판단으로 전달합니다. 시속 30km 이상에서 조향 보조와 기존 차선·사각지대·조향 확인 조건을 만족해야 시작하며, 모델 관찰·수동 회전 자동 점등은 차선변경 요청으로 바꾸지 않습니다. 요청 종료나 리모컨 연결 끊김 뒤의 잔여 점멸은 새 차선변경을 시작하지 않습니다.

Panda/SPAS의 BT 단발 요청은 정상 입력에서 실제 램프의 켜짐·꺼짐 3회를 확인하고 종료합니다. 그 요청으로 시작한 같은 방향 차선변경은 시작부터 마무리까지 깜박이를 유지하며, 일찍 완료되어도 3회 점멸을 채웁니다. 레버 조작·입력 오류·연결 끊김이 우선하며, 진행 중 조향 보조 해제·취소·반대 조향에는 즉시 중단합니다. 램프 피드백이 없거나 고정되면 4초, 차선변경 상태가 끝나지 않으면 최대 15초로 제한합니다. 점등 연장이 새로운 차선변경 요청을 만들지는 않습니다.

Panda/SPAS는 카니발 로그에서 확인한 ECAN 0x417(8바이트) 레버 입력도 지원합니다. 시작할 때 확인된 레버 규격 하나를 선택하고, 0x3C1과 0x417이 모두 있으면 0x3C1을 우선합니다. 선택된 신호의 체크섬·최신 수신·중립 상태를 확인하며, 램프 상태인 0x413을 레버 입력으로 대신 쓰지 않습니다. 적용 후 재시작이 필요하며 실제 점등은 차량에서 확인해야 합니다.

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

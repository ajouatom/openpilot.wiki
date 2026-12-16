<!-- CARROT:GENERATED schema="1" locale="ko" group="INDICATOR_OUTPUT" param="CanfdBlinkerKickMode" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# Panda/SPAS 송신 방식

**메뉴:** 차량·하드웨어 \> 깜박이 제어 \> 출력 장치

---

<!-- CARROT:SETTING:BEGIN CanfdBlinkerKickMode -->
<a id="CanfdBlinkerKickMode"></a>

## Panda/SPAS 송신 방식

`CanfdBlinkerKickMode`

0: 주차 ECU 응답과 순정 송신 중단을 확인한 뒤 송신함. 1: 응답이 없으면 순정 신호 직후에 송신함(피기백).

<!-- CARROT:AUTO:BEGIN CanfdBlinkerKickMode -->
<!-- CARROT:AUTO:SOURCE facts="15688467f0c58ffa834e11207d53c85e80f726453f692d54bf6b9e158b6b18b0" semantic="798abbe1b484f988c5769ebcdb00329905172c9143af4db1ef7f8f2f74440f01" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **종류:** 선택
- **기본값:** 피기백 허용 (`1`)
- **범위:** ECU 응답 필수 (`0`) ~ 피기백 허용 (`1`)
- **변경 단위:** `1`
- **선택지:** `0` ECU 응답 필수, `1` 피기백 허용
- **메뉴:** 차량·하드웨어 \> 깜박이 제어 \> 출력 장치
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END CanfdBlinkerKickMode -->

<!-- CARROT:MANUAL:BEGIN CanfdBlinkerKickMode -->
<!-- CARROT:REVIEW reviewed-for="39b365938614d9898789f1946499b9ea5fc7dc95d148705e3075f0890fc617d6" reviewed-at="2026-12-05T02:00:46.772366+00:00" -->
<!-- CARROT:SECTION:BEGIN BEHAVIOR -->
### 동작

응답 대기 방식은 자동주차 ECU의 응답과 순정 송신 중단을 확인해야 출력합니다. 순정 프레임 후 송신 방식은 ECU가 응답하지 않으면 Panda가 새 순정 프레임을 받은 직후에 명령을 보냅니다.
1번에서 ECU 무응답을 확인한 뒤 순정 SPAS 수신과 출력 소유권이 계속 정상이라면, 확인 시점부터 60초 동안 다음 요청의 0.4초 응답 대기를 반복하지 않습니다. 수신 중단·새 ECU 응답·출력 소유권 상실·설정 변경·시간 만료 시 다시 확인합니다. 0번은 항상 ECU 응답이 필요하며 순정 프레임 동기화와 운전자 취소 조건은 유지합니다.
<!-- CARROT:SECTION:END BEHAVIOR -->

<!-- CARROT:SECTION:BEGIN USAGE -->
### 사용

Panda/SPAS 깜박이 출력을 켠 지원 차량에 적용됩니다. USB·BLE 출력과 공유하는 소유권 확인이 두 방식에 모두 적용됩니다.
ON/OFF가 아닌 송신 방식 선택입니다. ECU 응답 필수는 0, 피기백 허용은 1이며 기존 저장값을 유지합니다.
<!-- CARROT:SECTION:END USAGE -->
<!-- CARROT:MANUAL:END CanfdBlinkerKickMode -->

<!-- CARROT:SETTING:END CanfdBlinkerKickMode -->

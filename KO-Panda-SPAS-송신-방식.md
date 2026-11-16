<!-- CARROT:GENERATED schema="1" locale="ko" group="INDICATOR_OUTPUT" param="CanfdBlinkerKickMode" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# Panda/SPAS 송신 방식

**메뉴:** 차량·하드웨어 \> 깜박이 제어 \> 출력 장치

---

<!-- CARROT:SETTING:BEGIN CanfdBlinkerKickMode -->
<a id="CanfdBlinkerKickMode"></a>

## Panda/SPAS 송신 방식

`CanfdBlinkerKickMode`

「Panda/SPAS 깜박이 출력」이 깜빡이 명령을 보내는 방식입니다. 기본 1. 0: 자동주차 ECU가 멈춤 요청에 답하고 순정 SPAS 송신이 멈춘 뒤에만 보냅니다. 답이 없으면 켜지 않습니다(아이오닉5 PE는 답하지 않았습니다). 1: 피기백. ECU가 답하지 않으면 panda가 우리 SPAS 프레임을 순정 SPAS 프레임 바로 뒤에 붙여 보냅니다. 같은 ID가 동시에 송신을 시작하지 않아 충돌 오류를 막습니다. ECU가 답하면 0과 같습니다. - 대상 차량·배선은 「Panda/SPAS 깜박이 출력」과 같습니다.

<!-- CARROT:AUTO:BEGIN CanfdBlinkerKickMode -->
<!-- CARROT:AUTO:SOURCE facts="fbcec1e05361dcfd63ba9da9213c5c4b3e89ca7bd3a9d0f90206ca0a1025e3db" semantic="50e1f21152cd48de144012c02d1efe05b4cc7b29ef1a56a4eaec16e1fb980935" review="current" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **종류:** 토글
- **기본값:** `1`
- **범위:** `0` ~ `1`
- **메뉴:** 차량·하드웨어 \> 깜박이 제어 \> 출력 장치
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END CanfdBlinkerKickMode -->

<!-- CARROT:MANUAL:BEGIN CanfdBlinkerKickMode -->
<!-- CARROT:REVIEW reviewed-for="50e1f21152cd48de144012c02d1efe05b4cc7b29ef1a56a4eaec16e1fb980935" reviewed-at="2026-11-16T21:50:12+09:00" -->
<!-- CARROT:SECTION:BEGIN BEHAVIOR -->
### 동작

응답 대기 방식은 자동주차 ECU의 응답과 순정 송신 중단을 확인해야 출력합니다. 순정 프레임 후 송신 방식은 ECU가 응답하지 않으면 Panda가 새 순정 프레임을 받은 직후에 명령을 보냅니다.
<!-- CARROT:SECTION:END BEHAVIOR -->

<!-- CARROT:SECTION:BEGIN USAGE -->
### 사용

Panda/SPAS 깜박이 출력을 켠 지원 차량에 적용됩니다. USB·BLE 출력과 공유하는 소유권 확인이 두 방식에 모두 적용됩니다.
<!-- CARROT:SECTION:END USAGE -->
<!-- CARROT:MANUAL:END CanfdBlinkerKickMode -->

<!-- CARROT:SETTING:END CanfdBlinkerKickMode -->

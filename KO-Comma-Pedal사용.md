<!-- CARROT:GENERATED schema="1" locale="ko" group="VEH_DEVICE" param="CommaPedalEnabled" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# Comma Pedal사용

**메뉴:** 차량·하드웨어 \> 기기 하드웨어

---

<!-- CARROT:SETTING:BEGIN CommaPedalEnabled -->
<a id="CommaPedalEnabled"></a>

## Comma Pedal사용

`CommaPedalEnabled`

ACC 미장착 차량(CC\_ONLY\_CAR)에서 Comma Pedal로 가감속을 제어함. Cruise ready가 켜지면 순정 크루즈 컨트롤이 우선함.

<!-- CARROT:AUTO:BEGIN CommaPedalEnabled -->
<!-- CARROT:AUTO:SOURCE facts="ff10f75dec8ce9cbf5fb3ac4d40e6c6250b3d7cc1d71725dc5b9f4869ae5bff0" semantic="0a4a9e75fb1b2130c42884ea3a5a734199baf7dc48d60c0ebda546ccb4991af1" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **종류:** 토글
- **기본값:** `0`
- **범위:** `0` ~ `1`
- **메뉴:** 차량·하드웨어 \> 기기 하드웨어
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END CommaPedalEnabled -->

<!-- CARROT:MANUAL:BEGIN CommaPedalEnabled -->
<!-- CARROT:REVIEW reviewed-for="5cbde9f56254e3cc6a7304e4b3cf2da6b07f9ec7b1a494bfc3889cd0e17da671" reviewed-at="2026-11-03T12:00:00+09:00" -->
<!-- CARROT:SECTION:BEGIN BEHAVIOR -->
### 동작

명시적인 페달 프로파일이 있는 CC_ONLY_CAR 차량에서 장치 CAN 수신과 안전 조건을 만족하면 페달 제어를 허용합니다. 현재 프로파일은 레이 EV용이며, 순정 Cruise ready·크루즈 활성·입력 오류·브레이크·운전자 가속 입력 시 페달 출력을 차단합니다.
<!-- CARROT:SECTION:END BEHAVIOR -->

<!-- CARROT:SECTION:BEGIN USAGE -->
### 사용

설정은 차량·하드웨어 → 기기 하드웨어에 있습니다. 차량과 페달 장치의 프로파일을 확인한 뒤 설정하고 재부팅하여 차량 파라미터와 Panda 펌웨어 적용을 완료하세요.
<!-- CARROT:SECTION:END USAGE -->

<!-- CARROT:SECTION:BEGIN REFERENCE -->
### 참고

CarrotPilot 실차 작동과 제동·정차 유지 성능은 별도 검증이 필요합니다. 제출자가 보고한 가속 제한 증상은 아직 해결되지 않았습니다.
<!-- CARROT:SECTION:END REFERENCE -->

<!-- CARROT:MANUAL:END CommaPedalEnabled -->

<!-- CARROT:SETTING:END CommaPedalEnabled -->

<!-- CARROT:GENERATED schema="1" locale="ko" group="STEER_LANECHANGE" param="ShareData" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# ONNX 차선·BSD 인식

**메뉴:** 주행 제어 \> 차량 조향 \> 차로 변경 (자동 턴)

---

<!-- CARROT:SETTING:BEGIN ShareData -->
<a id="ShareData"></a>

## ONNX 차선·BSD 인식

`ShareData`

켜면 comma 장치에서 실선·점선과 카메라 사각지대를 인식합니다. BSD는 30~120km/h, 차로 변경 방향 지정, 대상 차로 폭 3m 이상일 때 해당 방향만 검사합니다. 끄면 비전 서비스가 중지되며 차량 자체 BSD는 유지됩니다. mici에는 차선 종류·처리 시간과 BSD 상태가 표시됩니다.

<!-- CARROT:AUTO:BEGIN ShareData -->
<!-- CARROT:AUTO:SOURCE facts="03e5cf8872f6dcaad5d24384ac27b2233569c09f65fdc3afa6f0f26813ff1ba7" semantic="a67663a83cbf6b512d805363503b54993ba9ef957d82be9a436632fd3871df50" review="current" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **종류:** 토글
- **기본값:** `0`
- **범위:** `0` ~ `1`
- **메뉴:** 주행 제어 \> 차량 조향 \> 차로 변경 (자동 턴)
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END ShareData -->

<!-- CARROT:MANUAL:BEGIN ShareData -->
<!-- CARROT:REVIEW reviewed-for="a67663a83cbf6b512d805363503b54993ba9ef957d82be9a436632fd3871df50" reviewed-at="2026-09-06T10:17:21+00:00" -->
<!-- CARROT:SECTION:BEGIN BEHAVIOR -->
### 동작

켜면 comma 장치에서 카메라 영상을 받아 실선·점선과 사각지대를 계산합니다. 끄면 비전 서비스가 멈추며, 차량 자체 BSD는 유지됩니다.

- 차선 종류는 영상을 받는 동안 계속 계산합니다.
- 카메라 BSD는 30~120km/h에서 차로 변경 방향이 정해지고 대상 차로 폭이 3m 이상일 때 해당 방향만 검사합니다.
<!-- CARROT:SECTION:END BEHAVIOR -->

<!-- CARROT:SECTION:BEGIN USAGE -->
### 사용

Carrot Web의 이 스위치로 켜고 끕니다. 기존에 저장한 사용 상태는 유지되며 설정과 mici 표시에는 몇 초 뒤 반영됩니다.

mici의 VISION 카드에서 좌우 차선 종류, 최근 처리 시간, BSD 상태를 확인합니다. 카메라 화면을 숨겨도 카드와 BSD 경고는 표시됩니다.
<!-- CARROT:SECTION:END USAGE -->

<!-- CARROT:SECTION:BEGIN REFERENCE -->
### 참고

OpenCV는 업데이트에 포함되며 장치를 정상 시작할 때 로컬 경로에 자동 설치됩니다. 별도 pip 설치는 필요하지 않습니다.

BSD 대기는 아직 해당 방향을 검사하지 않는 상태입니다. 미감지는 전체 사각지대가 안전하다는 뜻이 아니며, 끈 직후의 마지막 결과는 유효 시간이 지나면 사라집니다.
<!-- CARROT:SECTION:END REFERENCE -->

<!-- CARROT:MANUAL:END ShareData -->

<!-- CARROT:SETTING:END ShareData -->

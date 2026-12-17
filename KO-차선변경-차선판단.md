<!-- CARROT:GENERATED schema="1" locale="ko" group="STEER_LANECHANGE" param="LaneLineCheck" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# 차선변경 차선판단

**메뉴:** 주행 제어 \> 차량 조향 \> 차로 변경

---

<!-- CARROT:SETTING:BEGIN LaneLineCheck -->
<a id="LaneLineCheck"></a>

## 차선변경 차선판단

`LaneLineCheck`

0: 색상·종류 확인(노란선 차단) 1: 실선·점선만 확인 2: 실선에서도 운전자 조향 토크로 차선변경 허용

<!-- CARROT:AUTO:BEGIN LaneLineCheck -->
<!-- CARROT:AUTO:SOURCE facts="ddd4ff82f107aa611ee63a4326894169b4cc3ef042f2703cdbfe7948d0386f3e" semantic="c969fb5e3b3dea8331deb5929d5333ed60be94fee2e28f77509e1a79f67921d2" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **종류:** 구간 선택
- **기본값:** `0`
- **범위:** `0` ~ `2`
- **변경 단위:** `1`
- **메뉴:** 주행 제어 \> 차량 조향 \> 차로 변경
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END LaneLineCheck -->

<!-- CARROT:MANUAL:BEGIN LaneLineCheck -->
<!-- CARROT:REVIEW reviewed-for="5977a88be710cace4de2e0c770c5dc27e274c2c55f3693f68730b76f98956e5e" reviewed-at="2026-12-17T10:00:31+09:00" -->
<!-- CARROT:SECTION:BEGIN BEHAVIOR -->
### 동작

선택값에 따라 다음과 같이 동작합니다.

- `0` — 색상+타입(노란선차단)
- `1` — 타입만(점선/실선)
- `2` — 타입만+실선토크override

ATC는 실선을 감지한 뒤 별도로 1초를 기다리지 않습니다. 오른쪽에 새 차로가 열릴 때 설정 `0`은 노란선을 차단하지만, 흰색 실선이거나 색상을 알 수 없어도 다른 조건을 충족하면 자동으로 차로 변경을 시작할 수 있습니다. `1`과 `2`는 실선에서 자동으로 시작하지 않습니다. 점선으로 바뀌면 기존대로 약 0.2초 동안 점선과 주변 차량 등 진입 조건을 확인합니다.

우측 ATC가 연속으로 차로를 변경할 때도 새로 열린 차로에 같은 설정을 적용합니다. 앞선 차선 경계 통과와 차로 변경 종료를 확인한 뒤, 다시 맨 오른쪽 차로에서 새 차로가 열리고 주변 차량과 사각지대 등 진입 조건을 충족해야 합니다. 앞선 변경 때 보였던 차로가 계속 보이는 것만으로는 새 차로로 판단하지 않습니다.
<!-- CARROT:SECTION:END BEHAVIOR -->

<!-- CARROT:SECTION:BEGIN USAGE -->
### 사용

차선이 명확하고 주변 차량이 없는 구간에서 방향지시등 작동 후 대기·차선 확인·완료 시점을 확인합니다.
<!-- CARROT:SECTION:END USAGE -->

<!-- CARROT:SECTION:BEGIN REFERENCE -->
### 참고

카메라나 차량이 차선을 잘못 분류할 수 있으며 실선 재정의는 통과를 안전하거나 합법적으로 만들지 않습니다. 자세한 내용은 [[차로 변경 이해하기|Guide-Lane-Change]]를 참고하세요.
<!-- CARROT:SECTION:END REFERENCE -->
<!-- CARROT:MANUAL:END LaneLineCheck -->

<!-- CARROT:SETTING:END LaneLineCheck -->

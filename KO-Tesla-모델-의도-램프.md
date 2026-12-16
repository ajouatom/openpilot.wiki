<!-- CARROT:GENERATED schema="1" locale="ko" group="TESLA_FEATURES" param="TeslaModelDesireSignals" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# Tesla 모델 의도 램프

**메뉴:** 주행 제어 \> Tesla 전용 \> Tesla 기능

---

<!-- CARROT:SETTING:BEGIN TeslaModelDesireSignals -->
<a id="TeslaModelDesireSignals"></a>

## Tesla 모델 의도 램프

`TeslaModelDesireSignals`

자동 조향 중 모델의 차선변경 예측에 따라 깜박이만 켬. 30km/h 이상. 오점등 가능. 재부팅 필요. 폐쇄 시험장 전용.

<!-- CARROT:AUTO:BEGIN TeslaModelDesireSignals -->
<!-- CARROT:AUTO:SOURCE facts="d7842db3c0cde83b744cf166e1868f3f5f0939b511927fc97ed0a5578f61b25c" semantic="50a6690c89a9f47ec95413c075bca2a714e1bc55f9bc71d5fa5b9afbfa568640" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **종류:** 토글
- **기본값:** `0`
- **범위:** `0` ~ `1`
- **메뉴:** 주행 제어 \> Tesla 전용 \> Tesla 기능
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END TeslaModelDesireSignals -->

<!-- CARROT:MANUAL:BEGIN TeslaModelDesireSignals -->
<!-- CARROT:REVIEW reviewed-for="bca04977c235f3a14fba9b7ea53e0b0d380d401a15291409e8f45d1bfb0bedc7" reviewed-at="2026-11-08T01:13:19.715936+00:00" -->
<!-- CARROT:SECTION:BEGIN BEHAVIOR -->
### 동작

켜면 우세한 차로변경 확률이 서로 다른 모델 프레임 최소 4개·0.2초 이상 이어질 때 램프를 요청하고 끄면 이 예측을 사용하지 않습니다. 횡제어 활성·30km/h·수동 램프와 같은 신선한 ONNX 점선/인접 차로 근거가 필요하며 조향 요청은 만들지 않습니다.
<!-- CARROT:SECTION:END BEHAVIOR -->

<!-- CARROT:SECTION:BEGIN USAGE -->
### 사용

Tesla 자동 방향지시등·데이터 공유·지원 차량 CAN/스토크/피드백이 필요하며 변경 후 재부팅합니다. 수동·경로 옵션과 독립적이고 기존 ATC/App 의도가 우선합니다. 근거 상실·완료·복귀·12초에 취소하며 연속 예측은 중립 예측과 소등 재확인 없이 소비한 관찰을 재실행하지 않습니다.
<!-- CARROT:SECTION:END USAGE -->

<!-- CARROT:SECTION:BEGIN REFERENCE -->
### 참고

미리 또는 잘못 점등할 수 있습니다. 서로 다른 점선 2회·0.2초와 완료 나이 0.8초 이내가 필요하며 촬영 나이 상한은 아닙니다. 기본 추론 400ms는 유지합니다. 색상·진행 방향·빈 공간 증거와 내비 회전 사전점등·회전 예측·유턴 구현은 없습니다. PC 검증은 실차 검증이 아닙니다.
<!-- CARROT:SECTION:END REFERENCE -->
<!-- CARROT:MANUAL:END TeslaModelDesireSignals -->

<!-- CARROT:SETTING:END TeslaModelDesireSignals -->

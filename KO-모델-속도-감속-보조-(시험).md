<!-- CARROT:GENERATED schema="1" locale="ko" group="SPEED_TRAFFIC" param="ModelVSignalDecel" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# 모델 속도 감속 보조 (시험)

**메뉴:** 주행 제어 \> 속도·감속 \> 신호감지

---

<!-- CARROT:SETTING:BEGIN ModelVSignalDecel -->
<a id="ModelVSignalDecel"></a>

## 모델 속도 감속 보조 (시험)

`ModelVSignalDecel`

커브에서 적색 신호와 모델 감속 예측이 겹치면 최대 3초 감속 보조. 폐쇄 코스 전용. openpilot 가감속 제어, 신호보조 2, 신호감지 켜기 필요. 직접 끌 때까지 다음 주행에도 유지. 공도 진입 전 끄기. 오감속 가능. 정지는 직접 제동 필요.

<!-- CARROT:AUTO:BEGIN ModelVSignalDecel -->
<!-- CARROT:AUTO:SOURCE facts="3592a3397d68d8b02776f33cdf2ef78f667f573b4634ba4f34f2335da4d08f48" semantic="519388e7216978d9002be93b7d283442f7d99c9fab0ff10c7c261e742c8cba9d" review="current" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **종류:** 토글
- **기본값:** `0`
- **범위:** `0` ~ `1`
- **메뉴:** 주행 제어 \> 속도·감속 \> 신호감지
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END ModelVSignalDecel -->

<!-- CARROT:MANUAL:BEGIN ModelVSignalDecel -->
<!-- CARROT:REVIEW reviewed-for="519388e7216978d9002be93b7d283442f7d99c9fab0ff10c7c261e742c8cba9d" reviewed-at="2026-12-18T04:25:24.697881+00:00" -->
<!-- CARROT:SECTION:BEGIN BEHAVIOR -->
### 동작

켜면 D단 일반 ACC 주행 중 25km/h 이상 82km/h 미만에서 전방 적색과 커브 징후, 모델의 감속 예측이 0.5초 이상 함께 이어질 때 감속을 돕습니다. 끄면 기존 신호보조만 설정대로 작동합니다.
<!-- CARROT:SECTION:END BEHAVIOR -->

<!-- CARROT:SECTION:BEGIN USAGE -->
### 사용

차종과 관계없이 openpilot이 가감속을 제어하는 경우에만 폐쇄 코스에서 시험하세요. 순정 크루즈만 쓰는 차량과 관찰 모드에서는 작동하지 않습니다. 신호보조 모드 2와 신호감지 기능 1 또는 2가 필요합니다.

직접 끌 때까지 주행 종료와 재부팅 후에도 설정이 유지됩니다. 시험 장소를 자동 인식하지 않으므로 공도 진입 전에 끄세요.
<!-- CARROT:SECTION:END USAGE -->

<!-- CARROT:SECTION:BEGIN REFERENCE -->
### 참고

다른 차로의 적색에도 감속할 수 있고, 최대 3초 뒤 보조가 끝나면 다시 가속할 수 있습니다. 정지가 필요하면 보조를 기다리지 말고 직접 제동하세요.
<!-- CARROT:SECTION:END REFERENCE -->
<!-- CARROT:MANUAL:END ModelVSignalDecel -->

<!-- CARROT:SETTING:END ModelVSignalDecel -->

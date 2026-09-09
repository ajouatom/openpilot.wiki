<!-- CARROT:GENERATED schema="1" locale="ko" group="CRUISE_DRIVE_MODE" param="MyDrivingMode" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# 드라이브모드:(3)

**메뉴:** 주행 제어 \> 크루즈·차간 \> 가속 성향 \> 드라이브 모드

---

<!-- CARROT:SETTING:BEGIN MyDrivingMode -->
<a id="MyDrivingMode"></a>

## 드라이브모드:(3)

`MyDrivingMode`

1: 에코 - 가속을 부드럽게 하고, 앞차와 조금 더 여유 있는 간격을 유지합니다. 2: 안전 - 기본 가속 상한을 줄이고 차간 여유 계수를 적용합니다. 3: 일반 - 일상 주행에 맞춘 균형 잡힌 반응입니다. 4: 고속 - 빠른 반응과 강한 가속을 우선합니다. 신호등 자동 정지는 사용하지 않습니다. Safe 모드의 4~5단계는 기존 출발 반응과 가속 강화 시작을 유지합니다. 자차가 앞차보다 강하게 가속하면서 목표 간격을 따라잡을 때만 미래의 양의 가속 상한을 점진적으로 낮춥니다. 앞차가 다시 가속하거나 간격이 충분히 벌어지면 추가 제한을 해제합니다. 새 차간 여유는 추가하지 않으며, 기존 Safe 가속 상한·TF 처리와 제동 제한은 유지합니다.

<!-- CARROT:AUTO:BEGIN MyDrivingMode -->
<!-- CARROT:AUTO:SOURCE facts="adfa6c583cf8a93f365ddc11a82c0582fcd1093b6ba619c83a1e48486557c9db" semantic="6b811987830600e4279bfe1de3fd4cf67a607b151aad6be7949238a6f30ffd78" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **종류:** 구간 선택
- **기본값:** `3`
- **범위:** `1` ~ `4`
- **변경 단위:** `1`
- **메뉴:** 주행 제어 \> 크루즈·차간 \> 가속 성향 \> 드라이브 모드
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END MyDrivingMode -->

<!-- CARROT:MANUAL:BEGIN MyDrivingMode -->
<!-- CARROT:REVIEW reviewed-for="6b811987830600e4279bfe1de3fd4cf67a607b151aad6be7949238a6f30ffd78" reviewed-at="2026-09-09T10:04:06.936660+00:00" -->
<!-- CARROT:SECTION:BEGIN BEHAVIOR -->
### 동작

선택값에 따라 다음과 같이 동작합니다.

- `1` — 연비(ComfortBrake, 가속도 10% 감소)
- `2` — 안전(ComfortBrake, 가속도 20% 감소)
- `3` — 일반
- `4` — 고속(신호무시, 가속도 20%상승)
Safe 모드의 4~5단계는 기존 출발 반응과 가속 강화 시작을 유지합니다. 자차가 앞차보다 강하게 가속하면서 목표 간격을 따라잡을 때만 미래의 양의 가속 상한을 점진적으로 낮춥니다. 앞차가 다시 가속하거나 간격이 충분히 벌어지면 추가 제한을 해제합니다. 새 차간 여유는 추가하지 않으며, 기존 Safe 가속 상한·TF 처리와 제동 제한은 유지합니다.
<!-- CARROT:SECTION:END BEHAVIOR -->

<!-- CARROT:SECTION:BEGIN USAGE -->
### 사용

같은 속도와 선행차 조건에서 모드별 가속·감속 반응을 비교합니다.
<!-- CARROT:SECTION:END USAGE -->

<!-- CARROT:SECTION:BEGIN REFERENCE -->
### 참고

[관련 사용자 가이드](https://github.com/ajouatom/openpilot/blob/carrot-wip/docs/user/ko/cruise-gap.md)
<!-- CARROT:SECTION:END REFERENCE -->
<!-- CARROT:MANUAL:END MyDrivingMode -->

<!-- CARROT:SETTING:END MyDrivingMode -->

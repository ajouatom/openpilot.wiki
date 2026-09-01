<!-- CARROT:GENERATED schema="1" locale="ko" group="CRUISE_DRIVE_MODE" param="MyDrivingMode" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# 드라이브모드:(3)

**메뉴:** 주행 제어 \> 크루즈·차간 \> 가속 성향 \> 드라이브 모드

---

<!-- CARROT:SETTING:BEGIN MyDrivingMode -->
<a id="MyDrivingMode"></a>

## 드라이브모드:(3)

`MyDrivingMode`

1: 에코 - 가속을 부드럽게 하고, 앞차와 조금 더 여유 있는 간격을 유지합니다. 2: 안전 - 가속을 가장 부드럽게 하고, 앞차와 넉넉한 간격을 유지하며 멀리서부터 천천히 감속합니다. 3: 일반 - 일상 주행에 맞춘 균형 잡힌 반응입니다. 4: 고속 - 빠른 반응과 강한 가속을 우선합니다. 신호등 자동 정지는 사용하지 않습니다.

<!-- CARROT:AUTO:BEGIN MyDrivingMode -->
<!-- CARROT:AUTO:SOURCE facts="f388adcb69460fa51b0bfd23f0e766697b8f2cc8b20e6f9d0848c41514788e26" semantic="9dd23b080bbc024a75c13f07ca180df02efbf9ffcf1f2e92c582822be32ee871" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **종류:** 구간 선택
- **기본값:** `3`
- **범위:** `1` ~ `4`
- **변경 단위:** `1`
- **메뉴:** 주행 제어 \> 크루즈·차간 \> 가속 성향 \> 드라이브 모드
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END MyDrivingMode -->

<!-- CARROT:MANUAL:BEGIN MyDrivingMode -->
<!-- CARROT:REVIEW reviewed-for="52022cc8bb552396cb1723740f050b9cf9350d614be77951e505f4617c4d7c28" reviewed-at="2026-07-24T16:44:29+09:00" -->
<!-- CARROT:SECTION:BEGIN BEHAVIOR -->
### 동작

선택값에 따라 다음과 같이 동작합니다.

- `1` — 연비(ComfortBrake, 가속도 10% 감소)
- `2` — 안전(ComfortBrake, 가속도 20% 감소)
- `3` — 일반
- `4` — 고속(신호무시, 가속도 20%상승)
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

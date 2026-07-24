<!-- CARROT:GENERATED schema="1" locale="ko" group="HUD_PERF" param="ClusterHudPriority" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# 외부 HUD 실시간 우선순위(10)

**메뉴:** 화면 표시 \> 외부 HUD \> 성능·디버그

---

<!-- CARROT:SETTING:BEGIN ClusterHudPriority -->
<a id="ClusterHudPriority"></a>

## 외부 HUD 실시간 우선순위(10)

`ClusterHudPriority`

1-99 기본 10 변경 시 클러스터 HUD를 재시작합니다.

<!-- CARROT:AUTO:BEGIN ClusterHudPriority -->
<!-- CARROT:AUTO:SOURCE facts="e95577a3a4bae234acb1ac5eb74445ad88c2fe25133b39333093e982860ea8c3" semantic="5653e5e824369595046d118d32e44de76278173be127dd5611336dadfd504075" review="current" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **종류:** 숫자
- **기본값:** `10`
- **범위:** `1` ~ `99`
- **변경 단위:** `1`
- **메뉴:** 화면 표시 \> 외부 HUD \> 성능·디버그
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END ClusterHudPriority -->

<!-- CARROT:MANUAL:BEGIN ClusterHudPriority -->
<!-- CARROT:REVIEW reviewed-for="5653e5e824369595046d118d32e44de76278173be127dd5611336dadfd504075" reviewed-at="2026-07-24T16:44:29+09:00" -->
<!-- CARROT:SECTION:BEGIN BEHAVIOR -->
### 동작

외부 HUD 프로세스의 실시간 스케줄링 우선순위입니다.

- **값을 높이면:** 외부 HUD가 CPU를 먼저 사용할 우선순위가 높아집니다.
- **값을 낮추면:** 다른 프로세스에 더 많은 실행 여유를 둡니다.
<!-- CARROT:SECTION:END BEHAVIOR -->

<!-- CARROT:SECTION:BEGIN USAGE -->
### 사용

문제 진단 목적에서만 한 항목씩 변경하고, 외부 HUD의 프레임 유지와 시스템 부하를 확인합니다.
<!-- CARROT:SECTION:END USAGE -->

<!-- CARROT:SECTION:BEGIN REFERENCE -->
### 참고

<!-- CARROT:NOTICE level="CAUTION" -->
> [!CAUTION]
> 변경하면 클러스터 HUD 프로세스가 다시 시작됩니다. 지나치게 높은 실시간 우선순위는 다른 주행 프로세스의 실행 여유를 줄일 수 있습니다.
<!-- CARROT:NOTICE:END -->
<!-- CARROT:SECTION:END REFERENCE -->
<!-- CARROT:MANUAL:END ClusterHudPriority -->

<!-- CARROT:SETTING:END ClusterHudPriority -->

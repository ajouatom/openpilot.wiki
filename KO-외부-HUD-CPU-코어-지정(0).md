<!-- CARROT:GENERATED schema="1" locale="ko" group="HUD_PERF" param="ClusterHudCoreMode" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# 외부 HUD CPU 코어 지정(0)

**메뉴:** 화면 표시 \> 외부 HUD \> 성능·디버그

---

<!-- CARROT:SETTING:BEGIN ClusterHudCoreMode -->
<a id="ClusterHudCoreMode"></a>

## 외부 HUD CPU 코어 지정(0)

`ClusterHudCoreMode`

0: 1,2,3,4 1: 모든 코어 변경 시 클러스터 HUD를 재시작합니다.

<!-- CARROT:AUTO:BEGIN ClusterHudCoreMode -->
<!-- CARROT:AUTO:SOURCE facts="3b7038061d698585b28f51e6935fd047de8ebe8481a53d58d98ea551c2a530eb" semantic="8484af2a71f2d292d50e1fea91dc166bc5b8df67910e79db6097cbc7069ae031" review="current" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **종류:** 토글
- **기본값:** `0`
- **범위:** `0` ~ `1`
- **메뉴:** 화면 표시 \> 외부 HUD \> 성능·디버그
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END ClusterHudCoreMode -->

<!-- CARROT:MANUAL:BEGIN ClusterHudCoreMode -->
<!-- CARROT:REVIEW reviewed-for="8484af2a71f2d292d50e1fea91dc166bc5b8df67910e79db6097cbc7069ae031" reviewed-at="2026-07-24T16:44:29+09:00" -->
<!-- CARROT:SECTION:BEGIN BEHAVIOR -->
### 동작

선택값에 따라 다음과 같이 동작합니다.

- `0` — 1,2,3,4
- `1` — 모든 코어 / 변경 시 클러스터 HUD를 재시작합니다
<!-- CARROT:SECTION:END BEHAVIOR -->

<!-- CARROT:SECTION:BEGIN USAGE -->
### 사용

문제 진단 목적에서만 한 항목씩 변경하고, 외부 HUD의 프레임 유지와 시스템 부하를 확인합니다.
<!-- CARROT:SECTION:END USAGE -->

<!-- CARROT:SECTION:BEGIN REFERENCE -->
### 참고

<!-- CARROT:NOTICE level="IMPORTANT" -->
> [!IMPORTANT]
> 변경하면 클러스터 HUD 프로세스가 자동으로 다시 시작됩니다.
<!-- CARROT:NOTICE:END -->
<!-- CARROT:SECTION:END REFERENCE -->
<!-- CARROT:MANUAL:END ClusterHudCoreMode -->

<!-- CARROT:SETTING:END ClusterHudCoreMode -->

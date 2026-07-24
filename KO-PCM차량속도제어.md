<!-- CARROT:GENERATED schema="1" locale="ko" group="VEH_AUX" param="SpeedFromPCM" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# PCM차량속도제어

**메뉴:** 차량·하드웨어 \> 차량 보조

---

<!-- CARROT:SETTING:BEGIN SpeedFromPCM -->
<a id="SpeedFromPCM"></a>

## PCM차량속도제어

`SpeedFromPCM`

PCM(비롱컨)속도제어방법 0:커브/카메라 감속+롱컨 1:버튼스패밍안함(순정SCC) 2:커브/카메라 감속 3: Honda/Toyota

<!-- CARROT:AUTO:BEGIN SpeedFromPCM -->
<!-- CARROT:AUTO:SOURCE facts="28e7886c963d90b2bf0b6ced4d16cff3c704d53c849346229afc6b9a17fafb8d" semantic="e2578c0bde9fbfe94fe505bf01079a3d079c7e03144d1ee843b59dac6e98ec4a" review="current" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **종류:** 구간 선택
- **기본값:** `0`
- **범위:** `0` ~ `3`
- **변경 단위:** `1`
- **메뉴:** 차량·하드웨어 \> 차량 보조
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END SpeedFromPCM -->

<!-- CARROT:MANUAL:BEGIN SpeedFromPCM -->
<!-- CARROT:REVIEW reviewed-for="e2578c0bde9fbfe94fe505bf01079a3d079c7e03144d1ee843b59dac6e98ec4a" reviewed-at="2026-07-24T16:44:29+09:00" -->
<!-- CARROT:SECTION:BEGIN BEHAVIOR -->
### 동작

선택값에 따라 다음과 같이 동작합니다.

- `0` — 커브/카메라 감속+롱컨
- `1` — 버튼스패밍안함(순정SCC)
- `2` — 커브/카메라 감속
- `3` — Honda/Toyota
<!-- CARROT:SECTION:END BEHAVIOR -->

<!-- CARROT:SECTION:BEGIN USAGE -->
### 사용

지원 차량에서만 한 항목씩 변경하고, 다음 주행에서 조향 또는 순정 SCC 동작을 확인합니다.
<!-- CARROT:SECTION:END USAGE -->

<!-- CARROT:SECTION:BEGIN REFERENCE -->
### 참고

<!-- CARROT:NOTICE level="CAUTION" -->
> [!CAUTION]
> 차량 제어 방식과 일치하지 않는 값은 조향 또는 순정 SCC 동작을 바꿀 수 있습니다.
<!-- CARROT:NOTICE:END -->
<!-- CARROT:SECTION:END REFERENCE -->
<!-- CARROT:MANUAL:END SpeedFromPCM -->

<!-- CARROT:SETTING:END SpeedFromPCM -->

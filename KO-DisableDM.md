<!-- CARROT:GENERATED schema="1" locale="ko" group="VEH_DM" param="DisableDM" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# DisableDM

**메뉴:** 차량·하드웨어 \> 운전자 모니터링

---

<!-- CARROT:SETTING:BEGIN DisableDM -->
<a id="DisableDM"></a>

## DisableDM

`DisableDM`

1.DisableDM, 2: +EnableWebRTC, reboot required

<!-- CARROT:AUTO:BEGIN DisableDM -->
<!-- CARROT:AUTO:SOURCE facts="ed7dfd3e4f5a1d8fe950028a6cda8f38bf91b5463ae339cc8df27b8c7797d48e" semantic="01be168759120494134c6fcbf47719de0a22867923aadc8ae784fddaaf5ef479" review="current" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **종류:** 구간 선택
- **기본값:** `0`
- **범위:** `0` ~ `2`
- **변경 단위:** `1`
- **메뉴:** 차량·하드웨어 \> 운전자 모니터링
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END DisableDM -->

<!-- CARROT:MANUAL:BEGIN DisableDM -->
<!-- CARROT:REVIEW reviewed-for="01be168759120494134c6fcbf47719de0a22867923aadc8ae784fddaaf5ef479" reviewed-at="2026-07-24T16:44:29+09:00" -->
<!-- CARROT:SECTION:BEGIN BEHAVIOR -->
### 동작

- `0` — 운전자 모니터링을 정상 실행합니다.
- `1` — 운전자 모니터링을 비활성화합니다.
- `2` — 운전자 모니터링을 비활성화하고 WebRTC 관련 구성을 활성화합니다.
<!-- CARROT:SECTION:END BEHAVIOR -->

<!-- CARROT:SECTION:BEGIN USAGE -->
### 사용

정차 상태에서 변경하고, 다음 주행에서 운전자 모니터링과 차량 경고 상태를 확인합니다.
<!-- CARROT:SECTION:END USAGE -->

<!-- CARROT:SECTION:BEGIN REFERENCE -->
### 참고

<!-- CARROT:NOTICE level="IMPORTANT" -->
> [!IMPORTANT]
> 운전자 모니터링 프로세스 구성에 영향을 주므로 기기를 재부팅한 뒤 적용됩니다.
<!-- CARROT:NOTICE:END -->
<!-- CARROT:SECTION:END REFERENCE -->
<!-- CARROT:MANUAL:END DisableDM -->

<!-- CARROT:SETTING:END DisableDM -->

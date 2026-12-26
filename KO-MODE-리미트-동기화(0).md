<!-- CARROT:GENERATED schema="1" locale="ko" group="BUTTON_MODE" param="ModeLimiterSync" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# MODE 리미트 동기화(0)

**메뉴:** 주행 제어 \> 버튼·프리셋 \> 버튼 모드

---

<!-- CARROT:SETTING:BEGIN ModeLimiterSync -->
<a id="ModeLimiterSync"></a>

## MODE 리미트 동기화(0)

`ModeLimiterSync`

일반 CAN 현대·기아 롱컨 차량에서 MODE로 순정 리미트를 선택하면 크루즈 메인도 해제. 조향 보조도 해제될 수 있음. 변경 후 재시작 필요

<!-- CARROT:AUTO:BEGIN ModeLimiterSync -->
<!-- CARROT:AUTO:SOURCE facts="37c3370813a1b902be4f23bb6657fbbf718726053a78d6db24a0670308ab9f3a" semantic="e7c4830e65bb44f3544bc164e1d78f68b7e4250ad7399067404d7f7c981fa305" review="current" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **종류:** 토글
- **기본값:** `0`
- **범위:** `0` ~ `1`
- **메뉴:** 주행 제어 \> 버튼·프리셋 \> 버튼 모드
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END ModeLimiterSync -->

<!-- CARROT:MANUAL:BEGIN ModeLimiterSync -->
<!-- CARROT:REVIEW reviewed-for="e7c4830e65bb44f3544bc164e1d78f68b7e4250ad7399067404d7f7c981fa305" reviewed-at="2026-12-26T05:26:19Z" -->
<!-- CARROT:SECTION:BEGIN BEHAVIOR -->
### 동작

일반 CAN 현대·기아 차량에서 오픈파일럿이 가감속을 제어할 때 적용됩니다. 켜면 순정 리미트 버튼을 누를 때 크루즈 메인이 꺼집니다. 끄면 기존 크루즈 메인 버튼만 사용합니다.

<!-- CARROT:NOTICE level="CAUTION" -->
> [!CAUTION]
> 리미트로 전환하면 활성 크루즈가 해제됩니다. 상시 조향이 꺼져 있으면 조향 보조도 해제됩니다.
<!-- CARROT:NOTICE:END -->
<!-- CARROT:SECTION:END BEHAVIOR -->

<!-- CARROT:SECTION:BEGIN USAGE -->
### 사용

코나 일렉트릭 1세대처럼 MODE로 크루즈와 리미트를 번갈아 선택하는 차량에서 리미트가 풀리지 않을 때 사용합니다. 변경 후 다시 시작하고, 정차 상태에서 크루즈 → 리미트 → 일반 → 크루즈 순서를 확인하세요.
<!-- CARROT:SECTION:END USAGE -->

<!-- CARROT:SECTION:BEGIN REFERENCE -->
### 참고

CAN-FD와 별도 CRUISE_BUTTON_ALT 신호를 쓰는 차량에는 적용되지 않습니다. 두 버튼이 동시에 눌리면 크루즈 메인 버튼을 우선합니다.
<!-- CARROT:SECTION:END REFERENCE -->
<!-- CARROT:MANUAL:END ModeLimiterSync -->

<!-- CARROT:SETTING:END ModeLimiterSync -->

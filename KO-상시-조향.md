<!-- CARROT:GENERATED schema="1" locale="ko" group="BASIC_START" param="AlwaysLateral" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# 상시 조향

**메뉴:** 주행 제어 \> 시작·오토 \> 시작 동작

---

<!-- CARROT:SETTING:BEGIN AlwaysLateral -->
<a id="AlwaysLateral"></a>

## 상시 조향

`AlwaysLateral`

크루즈가 켜져있지 않아도 조향제어를 허용합니다. 조향에 필요한 입력이 준비되기 전이나 유효하지 않을 때는 조향하지 않습니다. Tesla는 실제 정차 시에도 조향할 수 있으며, 저속 이동 중 조향 제한은 유지됩니다. 0: 끄기, 1: 켜기

<!-- CARROT:AUTO:BEGIN AlwaysLateral -->
<!-- CARROT:AUTO:SOURCE facts="65aa2c6841f6bfb0e69baade7691f7cc22d92ab585425c9fb728260d8e823eea" semantic="287f6ba6c463428d86809cf6a4ce7b6cbe1574b97e85f27e091cc4a373607d03" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **종류:** 토글
- **기본값:** `0`
- **범위:** `0` ~ `1`
- **메뉴:** 주행 제어 \> 시작·오토 \> 시작 동작
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END AlwaysLateral -->

<!-- CARROT:MANUAL:BEGIN AlwaysLateral -->
<!-- CARROT:REVIEW reviewed-for="68fe0beae26d6e54e36e481b2840529e7677c10d4c3c5c957284c8b2d2e9e31e" reviewed-at="2026-10-10T02:38:12+00:00" -->
<!-- CARROT:SECTION:BEGIN BEHAVIOR -->
### 동작

- **켜짐:** 전진 가능한 기어에서 조향 상태가 켜져 있으면, 크루즈가 꺼져 있거나 주행 중 브레이크로 크루즈가 해제되어도 조향을 계속할 수 있습니다.
- **꺼짐:** 주행 제어가 활성 상태일 때만 조향할 수 있습니다.

이 설정은 조향과 크루즈의 활성 상태를 분리할 뿐이며 가속과 제동에는 영향을 주지 않습니다.
지원되는 Tesla 차량은 전진 가능한 기어에서 조향 상태가 이미 켜져 있으면 실제 정차 중에도 조향할 수 있습니다. 저속 이동 중 최소 조향 속도 제한은 유지되며, 조향 고장이나 조향 꺼짐 상태에서는 조향하지 않습니다.

조향에 필요한 모델·차량 파라미터·자세 정보가 유효하게 준비되기 전에는 조향하지 않습니다. 작동 중 필수 입력이 끊기거나 유효하지 않으면 조향을 중지하고, 입력이 정상으로 돌아오며 기존 조향 조건을 만족하면 다시 허용합니다. 초기 대기시간 만료만으로는 조향을 시작하지 않습니다.
<!-- CARROT:SECTION:END BEHAVIOR -->

<!-- CARROT:SECTION:BEGIN USAGE -->
### 사용

주행 시작부터 조향을 사용하되 크루즈는 수동으로만 켜려면 `AutoEngage=1`, `AlwaysLateral=1`, `AutoCruiseControl=0`을 사용합니다. 변경 후 다음 주행에서 크루즈가 꺼진 상태와 주행 중 브레이크를 밟은 상태의 조향 동작을 각각 확인합니다.
<!-- CARROT:SECTION:END USAGE -->

<!-- CARROT:SECTION:BEGIN REFERENCE -->
### 참고

<!-- CARROT:NOTICE level="IMPORTANT" -->
> [!IMPORTANT]
> 이 설정만으로 조향을 켜지는 않습니다. `AutoEngage` 또는 차량 버튼으로 조향 상태가 먼저 켜져 있어야 합니다.
<!-- CARROT:NOTICE:END -->

완전히 정차하지 않았더라도 차량별 최소 조향 속도 이하에서는 조향이 중지될 수 있습니다. 조향 고장, 전진할 수 없는 기어, 차량 버튼이나 취소 버튼 설정으로 조향 상태가 꺼진 경우에도 조향하지 않습니다.
<!-- CARROT:SECTION:END REFERENCE -->
<!-- CARROT:MANUAL:END AlwaysLateral -->

<!-- CARROT:SETTING:END AlwaysLateral -->

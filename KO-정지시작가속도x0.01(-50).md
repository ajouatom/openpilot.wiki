<!-- CARROT:GENERATED schema="1" locale="ko" group="CRUISE_STOPGO" param="StoppingAccel" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# 정지시작가속도x0.01(-50)

**메뉴:** 주행 제어 \> 크루즈·차간 \> 정차·재출발

---

<!-- CARROT:SETTING:BEGIN StoppingAccel -->
<a id="StoppingAccel"></a>

## 정지시작가속도x0.01(-50)

`StoppingAccel`

정지시작가속도 조정. 현대·기아·제네시스는 부팅 후 차량 제어 초기화 시 0을 -50으로 자동 변경합니다. 다른 차종의 0은 기존방식입니다.

<!-- CARROT:AUTO:BEGIN StoppingAccel -->
<!-- CARROT:AUTO:SOURCE facts="920b6d4565ba3bce0a382489be667a84d575d83b6a015676eb40c75fc918af98" semantic="cc8decc89cac890e01e467b790c42648ab424f6bf9f6bcb2037bdf3cb6eb835e" review="current" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **종류:** 숫자
- **기본값:** `-50`
- **범위:** `-100` ~ `0`
- **변경 단위:** `10`
- **메뉴:** 주행 제어 \> 크루즈·차간 \> 정차·재출발
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END StoppingAccel -->

<!-- CARROT:MANUAL:BEGIN StoppingAccel -->
<!-- CARROT:REVIEW reviewed-for="cc8decc89cac890e01e467b790c42648ab424f6bf9f6bcb2037bdf3cb6eb835e" reviewed-at="2026-09-06T04:36:53+00:00" -->
<!-- CARROT:SECTION:BEGIN BEHAVIOR -->
### 동작

현대·기아·제네시스는 부팅 후 차량 제어 초기화 시 저장값이 `0`이면 `-50`으로 보정하고, 기존 음수 값은 유지합니다. 다른 차종의 `0`은 차종별 기존 정지 제동 목표를 사용합니다.

- **음수 범위에서 `0`에 가깝게 하면:** 정지 상태의 제동 목표가 약해집니다.
- **더 음수로 하면:** 정지 상태에 더 일찍 들어갈 수 있고, 정지 제동 목표가 강해집니다.
<!-- CARROT:SECTION:END BEHAVIOR -->

<!-- CARROT:SECTION:BEGIN USAGE -->
### 사용

현대 계열에서 다시 `0`으로 저장해도 다음 차량 제어 초기화 시 보정됩니다. 조정할 때는 같은 선행차 정지·출발 조건에서 최종 정지 위치와 재출발 반응을 확인합니다.
<!-- CARROT:SECTION:END USAGE -->

<!-- CARROT:SECTION:BEGIN REFERENCE -->
### 참고

<!-- CARROT:NOTICE level="CAUTION" -->
> [!CAUTION]
> 잘못된 값은 조향 또는 가감속의 안정성과 승차감을 떨어뜨릴 수 있습니다. 한 항목씩 작은 단계로 조정하고 이상이 있으면 기본값으로 복구합니다.
<!-- CARROT:NOTICE:END -->

[관련 사용자 가이드](https://github.com/ajouatom/openpilot/blob/carrot-wip/docs/user/ko/cruise-gap.md)
<!-- CARROT:SECTION:END REFERENCE -->
<!-- CARROT:MANUAL:END StoppingAccel -->

<!-- CARROT:SETTING:END StoppingAccel -->

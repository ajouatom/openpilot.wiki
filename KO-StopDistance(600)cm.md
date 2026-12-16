<!-- CARROT:GENERATED schema="1" locale="ko" group="CRUISE_STOPGO" param="StopDistanceCarrot" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# StopDistance(600)cm

**메뉴:** 주행 제어 \> 크루즈·차간 \> 정차·재출발

---

<!-- CARROT:SETTING:BEGIN StopDistanceCarrot -->
<a id="StopDistanceCarrot"></a>

## StopDistance(600)cm

`StopDistanceCarrot`

앞차 뒤에 정차할 때의 기준 거리를 설정함.

<!-- CARROT:AUTO:BEGIN StopDistanceCarrot -->
<!-- CARROT:AUTO:SOURCE facts="f7a21567d56c112deb25423a8c23dbd0146a64781571cfcf783afef5959f7cf9" semantic="0e5e3a4940484e82fae18f31da95989649406e2cf58f077dc3df469cc70dbf99" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **종류:** 숫자
- **기본값:** `600cm`
- **범위:** `400cm` ~ `1000cm`
- **변경 단위:** `10`
- **표시 단위:** `cm`
- **메뉴:** 주행 제어 \> 크루즈·차간 \> 정차·재출발
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END StopDistanceCarrot -->

<!-- CARROT:MANUAL:BEGIN StopDistanceCarrot -->
<!-- CARROT:REVIEW reviewed-for="828f04295b09ba58b2345b32de89023747b2e835cd5f40e45378caea5d4fc7d8" reviewed-at="2026-07-24T16:44:29+09:00" -->
<!-- CARROT:SECTION:BEGIN BEHAVIOR -->
### 동작

종방향 MPC가 선행차와 정지 장애물에 사용하는 기본 정지 여유 거리입니다.

- **값을 높이면:** 목표 정지·추종 여유가 커집니다.
- **값을 낮추면:** 목표 여유가 줄어듭니다.
<!-- CARROT:SECTION:END BEHAVIOR -->

<!-- CARROT:SECTION:BEGIN USAGE -->
### 사용

같은 선행차 정지·출발 조건에서 한 항목씩 조정하고, 최종 정지 위치와 재출발 반응을 확인합니다.
<!-- CARROT:SECTION:END USAGE -->

<!-- CARROT:SECTION:BEGIN REFERENCE -->
### 참고

<!-- CARROT:NOTICE level="CAUTION" -->
> [!CAUTION]
> 잘못된 값은 조향 또는 가감속의 안정성과 승차감을 떨어뜨릴 수 있습니다. 한 항목씩 작은 단계로 조정하고 이상이 있으면 기본값으로 복구합니다.
<!-- CARROT:NOTICE:END -->

[관련 사용자 가이드](https://github.com/ajouatom/openpilot/blob/carrot-wip/docs/user/ko/cruise-gap.md)

미터법을 끄면 웹 표시·숫자 입력·+/− 조정에 ft를 사용합니다. 입력은 기존 저장 정밀도로 반올림하여 다시 표시하며, 설명의 명시된 단위 예시는 그대로 읽습니다. 기존 저장값과 프로필은 자동 변환하지 않습니다.
<!-- CARROT:SECTION:END REFERENCE -->
<!-- CARROT:MANUAL:END StopDistanceCarrot -->

<!-- CARROT:SETTING:END StopDistanceCarrot -->

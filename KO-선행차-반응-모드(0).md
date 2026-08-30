<!-- CARROT:GENERATED schema="1" locale="ko" group="CRUISE_LEAD" param="LeadResponseMode" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# 선행차 반응 모드(0)

**메뉴:** 주행 제어 \> 크루즈·차간 \> 선행차 반응

---

<!-- CARROT:SETTING:BEGIN LeadResponseMode -->
<a id="LeadResponseMode"></a>

## 선행차 반응 모드(0)

`LeadResponseMode`

0: 여유거리를 사용해 일찍 부드럽게 반응, 1: 승차감과 동기 추종의 균형, 2: 선행차 가감속을 적극적으로 동기 추종. 모든 모드는 위험 시 안전 반응으로 전환합니다.

<!-- CARROT:AUTO:BEGIN LeadResponseMode -->
<!-- CARROT:AUTO:SOURCE facts="fa16c5f622e98f94843b434462f787f0ef4fdc20e5ffa4e1e4c65ef1760de2ed" semantic="2431d5548070f4f4b76d0f06fecd4153db44c5999e21990fb6510aa0f5d532b0" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **종류:** 선택
- **기본값:** 부드럽게 (`0`)
- **범위:** 부드럽게 (`0`) ~ 동기 추종 (`2`)
- **변경 단위:** `1`
- **선택지:** `0` 부드럽게, `1` 균형, `2` 동기 추종
- **메뉴:** 주행 제어 \> 크루즈·차간 \> 선행차 반응
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END LeadResponseMode -->

<!-- CARROT:MANUAL:BEGIN LeadResponseMode -->
<!-- CARROT:REVIEW reviewed-for="" -->
<!-- CARROT:MANUAL:END LeadResponseMode -->

<!-- CARROT:SETTING:END LeadResponseMode -->

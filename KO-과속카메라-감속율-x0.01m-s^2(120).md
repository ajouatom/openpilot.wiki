<!-- CARROT:GENERATED schema="1" locale="ko" group="SPEED_CAMERA" param="AutoNaviSpeedDecelRate" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# 과속카메라 감속율 x0.01m/s^2(120)

**메뉴:** 주행 제어 \> 속도·감속 \> 과속카메라

---

<!-- CARROT:SETTING:BEGIN AutoNaviSpeedDecelRate -->
<a id="AutoNaviSpeedDecelRate"></a>

## 과속카메라 감속율 x0.01m/s^2(120)

`AutoNaviSpeedDecelRate`

카메라·방지턱 접근 시 낮을수록 멀리서, 높을수록 가까이서 감속을 시작함. 120: 1.2m/s²

<!-- CARROT:AUTO:BEGIN AutoNaviSpeedDecelRate -->
<!-- CARROT:AUTO:SOURCE facts="69642df338762b2dfafffd01bff1c784922a6d678735008386f27fc9a1e0b79f" semantic="47a51d8dd0c504c308b0ecbff09621e4edb6fa753c8462df8d8e7e0b95804514" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **종류:** 숫자
- **기본값:** `120`
- **범위:** `50` ~ `300`
- **변경 단위:** `10`
- **메뉴:** 주행 제어 \> 속도·감속 \> 과속카메라
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END AutoNaviSpeedDecelRate -->

<!-- CARROT:MANUAL:BEGIN AutoNaviSpeedDecelRate -->
<!-- CARROT:REVIEW reviewed-for="2b2d203787dd3f84992935752dd38b3855bff1ecef695d5c8f64392abaebae4a" reviewed-at="2026-12-11T13:51:40+09:00" -->
<!-- CARROT:SECTION:BEGIN BEHAVIOR -->
### 동작

낮으면 멀리서부터 감속함.

- **값을 높이면:** 더 짧은 거리에서 강하게 감속합니다.
- **값을 낮추면:** 더 먼 거리부터 완만하게 감속합니다.
순정·외부 내비의 카메라와 방지턱은 설정 감속률과 완료 거리로 계산합니다. 고정 2초 선행 거리나 감속률 80% 보정을 추가하지 않습니다.

<!-- CARROT:SECTION:END BEHAVIOR -->

<!-- CARROT:SECTION:BEGIN USAGE -->
### 사용

같은 제한속도와 같은 종류의 카메라 구간에서 한 항목씩 변경해 감속 시작·완료 지점과 통과 속도를 비교합니다.
<!-- CARROT:SECTION:END USAGE -->

<!-- CARROT:SECTION:BEGIN REFERENCE -->
### 참고

[관련 사용자 가이드](https://github.com/ajouatom/openpilot/blob/carrot-wip/docs/user/ko/speed-deceleration.md)
<!-- CARROT:SECTION:END REFERENCE -->
<!-- CARROT:MANUAL:END AutoNaviSpeedDecelRate -->

<!-- CARROT:SETTING:END AutoNaviSpeedDecelRate -->

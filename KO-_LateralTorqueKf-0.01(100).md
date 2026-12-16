<!-- CARROT:GENERATED schema="1" locale="ko" group="STEER_TORQUE_COEFF" param="LateralTorqueKf" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# \_LateralTorqueKf\*0.01(100)

**메뉴:** 주행 제어 \> 차량 조향 \> 고급 토크 \> 토크 계수

---

<!-- CARROT:SETTING:BEGIN LateralTorqueKf -->
<a id="LateralTorqueKf"></a>

## \_LateralTorqueKf\*0.01(100)

`LateralTorqueKf`

예측값으로 조향을 미리 보정함.

<!-- CARROT:AUTO:BEGIN LateralTorqueKf -->
<!-- CARROT:AUTO:SOURCE facts="bc38443ef13921a2ff490b53568ea543ad51ea1cb5902356e1b72278535c62f3" semantic="fe865620bb3e739e8b828236527c57ce37214511277e1a71379d85dc3a041d8e" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **종류:** 숫자
- **기본값:** `100`
- **범위:** `0` ~ `200`
- **변경 단위:** `1`
- **메뉴:** 주행 제어 \> 차량 조향 \> 고급 토크 \> 토크 계수
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END LateralTorqueKf -->

<!-- CARROT:MANUAL:BEGIN LateralTorqueKf -->
<!-- CARROT:REVIEW reviewed-for="ea6d27099c3e8610130f74384cd9fe8bee6c2a22a6291c942b50541fc25fcd81" reviewed-at="2026-07-24T16:44:29+09:00" -->
<!-- CARROT:SECTION:BEGIN BEHAVIOR -->
### 동작

예측 조향 토크에 적용하는 피드포워드 계수입니다.

- **값을 높이면:** 해당 토크 제어 항의 영향이 커집니다.
- **값을 낮추면:** 해당 항의 영향이 줄어듭니다.
<!-- CARROT:SECTION:END BEHAVIOR -->

<!-- CARROT:SECTION:BEGIN USAGE -->
### 사용

토크 제어 차량에서 한 계수씩 작은 단계로 변경하고, 직선 복귀·완만한 커브·운전자 개입 시 토크를 비교합니다.
<!-- CARROT:SECTION:END USAGE -->

<!-- CARROT:SECTION:BEGIN REFERENCE -->
### 참고

<!-- CARROT:NOTICE level="CAUTION" -->
> [!CAUTION]
> 잘못된 값은 조향 또는 가감속의 안정성과 승차감을 떨어뜨릴 수 있습니다. 한 항목씩 작은 단계로 조정하고 이상이 있으면 기본값으로 복구합니다.
<!-- CARROT:NOTICE:END -->
<!-- CARROT:SECTION:END REFERENCE -->
<!-- CARROT:MANUAL:END LateralTorqueKf -->

<!-- CARROT:SETTING:END LateralTorqueKf -->

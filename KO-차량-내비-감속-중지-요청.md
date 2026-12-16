<!-- CARROT:GENERATED schema="1" locale="ko" group="VNAVI_CAMERA" param="VehicleNaviDecelCancel" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# 차량 내비 감속 중지 요청

**메뉴:** 주행 제어 \> 순정 내비 (vNAVI) \> 카메라·구간·스쿨존

---

<!-- CARROT:SETTING:BEGIN VehicleNaviDecelCancel -->
<a id="VehicleNaviDecelCancel"></a>

## 차량 내비 감속 중지 요청

`VehicleNaviDecelCancel`

순정 내비 감속 중 + 버튼이나 액셀톡으로 현재 지점의 감속만 중지함. 외부 내비 미연결·약 18km/h 이상에서 작동함. 대상은 세부 설정에서 선택함. 신호·후면·구간단속은 제외함.

<!-- CARROT:AUTO:BEGIN VehicleNaviDecelCancel -->
<!-- CARROT:AUTO:SOURCE facts="c77aa9525dbb1697d0047cb18fcf1e1c78e405598c77027d6bcc670c03d5181d" semantic="ba510fdaa5c8cb8083045a8b57dd9d2e32a0f7e283988ebc4efd809e50b8cdbb" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **종류:** 토글
- **기본값:** `0`
- **범위:** `0` ~ `1`
- **메뉴:** 주행 제어 \> 순정 내비 (vNAVI) \> 카메라·구간·스쿨존
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END VehicleNaviDecelCancel -->

<!-- CARROT:MANUAL:BEGIN VehicleNaviDecelCancel -->
<!-- CARROT:REVIEW reviewed-for="b4932756ef27f4ad90176e3da43004bb00e3808dc92ffd2bff98e1c48d5fe10f" reviewed-at="2026-10-14T00:00:00+09:00" -->
<!-- CARROT:SECTION:BEGIN BEHAVIOR -->
### 동작

켜면 지원하는 순정 내비 감속 중 크루즈 + 또는 악셀톡으로 선택한 종류의 감속을 중지할 수 있습니다. 끄면 이 중지 입력을 사용하지 않습니다. 고정식·신호·후면 단속은 중지 대상에서 제외합니다.
<!-- CARROT:SECTION:END BEHAVIOR -->

<!-- CARROT:SECTION:BEGIN USAGE -->
### 사용

하위 항목에서 허용할 종류를 고릅니다. 입력을 감속 중지에 사용한 주기에는 설정속도를 함께 올리지 않습니다.
<!-- CARROT:SECTION:END USAGE -->
<!-- CARROT:MANUAL:END VehicleNaviDecelCancel -->

<!-- CARROT:SETTING:END VehicleNaviDecelCancel -->

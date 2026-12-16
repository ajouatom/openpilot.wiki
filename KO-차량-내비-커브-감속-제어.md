<!-- CARROT:GENERATED schema="1" locale="ko" group="VNAVI_CURVE" param="VehicleNaviCurveControl" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# 차량 내비 커브 감속 제어

**메뉴:** 주행 제어 \> 순정 내비 (vNAVI) \> 커브·램프·분기

---

<!-- CARROT:SETTING:BEGIN VehicleNaviCurveControl -->
<a id="VehicleNaviCurveControl"></a>

## 차량 내비 커브 감속 제어

`VehicleNaviCurveControl`

외부 내비 미연결 시 순정 내비 정보로 고속도로·램프 커브에서 미리 감속함. 현대·기아·제네시스 지원 차량 전용.

<!-- CARROT:AUTO:BEGIN VehicleNaviCurveControl -->
<!-- CARROT:AUTO:SOURCE facts="15d215cb1145a54857f705b1caebb77a0fa380313ca9bf0baa3d889aabebaa86" semantic="9e898a0cbd78284c9d1439772dc400614df2e2e6eee9c9525897d51a4a4e4bed" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **종류:** 토글
- **기본값:** `0`
- **범위:** `0` ~ `1`
- **메뉴:** 주행 제어 \> 순정 내비 (vNAVI) \> 커브·램프·분기
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END VehicleNaviCurveControl -->

<!-- CARROT:MANUAL:BEGIN VehicleNaviCurveControl -->
<!-- CARROT:REVIEW reviewed-for="c120f6ec7550e093165934396e842d1e260e220a7df544ae5de477660ed6c1cd" reviewed-at="2026-11-27T03:38:19Z" -->
<!-- CARROT:SECTION:BEGIN BEHAVIOR -->
### 동작

켜면 유효한 순정 내비 커브를 감속 후보로 사용합니다. 끄면 커브에 의한 감속은 해제되지만 참고 속도 표시는 남을 수 있습니다.
<!-- CARROT:SECTION:END BEHAVIOR -->

<!-- CARROT:SECTION:BEGIN USAGE -->
### 사용

지원되는 순정 내비 정보가 들어오는 차량에서 사용합니다. 외부 내비 연결, 경로 만료 또는 최신 도로 정보 유실 시에는 적용하지 않습니다.
<!-- CARROT:SECTION:END USAGE -->

<!-- CARROT:SECTION:BEGIN REFERENCE -->
### 참고

계산속도는 도로에서 보장되는 안전속도가 아닙니다. 다른 감속 후보가 더 낮으면 그 속도를 따릅니다.
<!-- CARROT:SECTION:END REFERENCE -->

<!-- CARROT:MANUAL:END VehicleNaviCurveControl -->

<!-- CARROT:SETTING:END VehicleNaviCurveControl -->

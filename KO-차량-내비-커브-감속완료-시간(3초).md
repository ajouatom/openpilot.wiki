<!-- CARROT:GENERATED schema="1" locale="ko" group="SPEED_CURVE" param="VehicleNaviCurveCtrlEnd" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# 차량 내비 커브 감속완료 시간(3초)

**메뉴:** 주행 제어 \> 속도·감속 \> 커브·턴

---

<!-- CARROT:SETTING:BEGIN VehicleNaviCurveCtrlEnd -->
<a id="VehicleNaviCurveCtrlEnd"></a>

## 차량 내비 커브 감속완료 시간(3초)

`VehicleNaviCurveCtrlEnd`

0x4BA 곡률 지점 몇 초 전까지 목표속도에 도달할지 설정합니다. 작을수록 커브에 더 가까이 가서 감속하며 주행 중 변경하면 약 1초 이내에 적용됩니다.

<!-- CARROT:AUTO:BEGIN VehicleNaviCurveCtrlEnd -->
<!-- CARROT:AUTO:SOURCE facts="ac6a200b8c8b64fa84f2841c8b12db43a5c217eb97b1df84e53ee54bbc796efb" semantic="4650a07ce3804bdf76b4ed69bafc351a812a9a1e2e1a64f1db4aa3b22e54b9db" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **종류:** 숫자
- **기본값:** `3s`
- **범위:** `0s` ~ `10s`
- **변경 단위:** `1`
- **표시 단위:** `s`
- **메뉴:** 주행 제어 \> 속도·감속 \> 커브·턴
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END VehicleNaviCurveCtrlEnd -->

<!-- CARROT:MANUAL:BEGIN VehicleNaviCurveCtrlEnd -->
<!-- CARROT:REVIEW reviewed-for="" -->
<!-- CARROT:MANUAL:END VehicleNaviCurveCtrlEnd -->

<!-- CARROT:SETTING:END VehicleNaviCurveCtrlEnd -->

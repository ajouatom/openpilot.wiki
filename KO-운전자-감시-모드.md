<!-- CARROT:GENERATED schema="1" locale="ko" group="VEH_DM" param="DriverMonitoringMode" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# 운전자 감시 모드

**메뉴:** 차량·하드웨어 \> 운전자 모니터링

---

<!-- CARROT:SETTING:BEGIN DriverMonitoringMode -->
<a id="DriverMonitoringMode"></a>

## 운전자 감시 모드

`DriverMonitoringMode`

0: 기본 감시, 1: 실험 모드. 실험 모드는 법규에 위배될 수 있으며 통제된 시험 환경의 실험 목적으로만 사용하세요. 공도 사용의 적법성이나 안전성을 보장하지 않습니다. 카메라 사용 시 고개 방향 허용 폭을 20% 늘리며 졸음·눈 감김·휴대전화 기준은 유지합니다. 카메라가 있어도 새 조작·BT 버튼으로 일반 주의분산 시간을 최대 2초 회복하고, 뚜렷한 전방주시가 2초간 이어지면 회복 속도가 1.5배가 됩니다. 강한 경고나 졸음 등에는 추가 회복을 적용하지 않습니다. 미장착·고장·데이터 끊김 시 자동으로 조작 기반 감시로 전환하며 대기시간은 2배, 조건부 최대 2.4배입니다. 새 이동 차량 감지 후 10초간 기본 기준을 적용합니다. 0도 모든 국가의 인증을 의미하지 않습니다. 변경 후 재부팅하세요.

<!-- CARROT:AUTO:BEGIN DriverMonitoringMode -->
<!-- CARROT:AUTO:SOURCE facts="ff2dbd4fbc600a805cbfb02037572e5987562460a16aac4a687e0b72604f13dd" semantic="dfcb5445fe3d3930a388df77024be45b50e453155576e072ecac6d2dd06b7039" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **종류:** 선택
- **기본값:** 기본 (`0`)
- **범위:** 기본 (`0`) ~ 실험 모드 (시험 전용) (`1`)
- **변경 단위:** `1`
- **선택지:** `0` 기본, `1` 실험 모드 (시험 전용)
- **메뉴:** 차량·하드웨어 \> 운전자 모니터링
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END DriverMonitoringMode -->

<!-- CARROT:MANUAL:BEGIN DriverMonitoringMode -->
<!-- CARROT:REVIEW reviewed-for="" -->
<!-- CARROT:MANUAL:END DriverMonitoringMode -->

<!-- CARROT:SETTING:END DriverMonitoringMode -->

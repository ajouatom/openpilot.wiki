<!-- CARROT:GENERATED schema="1" locale="ko" group="VEH_DM" param="DriverMonitoringMode" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# 운전자 감시 모드

**메뉴:** 차량·하드웨어 \> 운전자 모니터링

---

<!-- CARROT:SETTING:BEGIN DriverMonitoringMode -->
<a id="DriverMonitoringMode"></a>

## 운전자 감시 모드

`DriverMonitoringMode`

0: 기본, 1: 실험 모드. 실험 모드는 법규에 위배될 수 있으므로 통제된 시험 환경에서만 사용하세요. 카메라 없는 기본 감시는 15/30/45초이며, 실험 모드는 관측 가능한 빈 직선도로에서 30/60/90초로 늘립니다. 새 이동 차량이 확인되면 20초간 추가 배율을 해제합니다. 카메라 있는 0은 콤마 순정입니다. 카메라 있는 1은 10/16/26초, 빈 도로에서는 20/32/52초이며 고개 방향 허용 폭을 20% 늘립니다. 운전자·BT 조작은 감시시간을 초기화하고 카메라 경고를 45초 또는 90초 유예한 뒤 카메라 감시를 시작합니다. 유예는 졸음·눈 감김·휴대전화 경고도 지연합니다. 뚜렷한 전방주시가 2초 유지되면 카메라 감시시간을 초기화합니다. 최고 경고·재사용 제한은 조작으로 해제하지 않습니다. 카메라 고장은 자동으로 조작 감시로 전환합니다. 0도 법적 인증을 보장하지 않습니다. 변경 후 재부팅하세요.

<!-- CARROT:AUTO:BEGIN DriverMonitoringMode -->
<!-- CARROT:AUTO:SOURCE facts="d361bb7e51dea03531d2212de588dcfc87d6687d74c6c443a084f737a07c66e7" semantic="a9f54c80c1cb9bc04727cf9baf77493017991d73e48c7565060d5b525db579fe" review="needs_review" -->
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
<!-- CARROT:REVIEW reviewed-for="dfcb5445fe3d3930a388df77024be45b50e453155576e072ecac6d2dd06b7039" reviewed-at="2026-09-28T07:45:03.007385+00:00" -->
<!-- CARROT:SECTION:BEGIN BEHAVIOR -->
### 동작

기본 모드는 콤마 카메라 감시 기준을 유지하며, 카메라를 사용할 수 없으면 조작 기반 감시로 자동 전환합니다. 실험 모드는 고개 방향·조작·전방주시 근거에 따라 제한적으로 완화하며 새 이동 차량 감지 후 10초 동안 기본 기준을 적용합니다.
<!-- CARROT:SECTION:END BEHAVIOR -->

<!-- CARROT:SECTION:BEGIN USAGE -->
### 사용

실험 모드는 법규에 위배될 수 있으므로 통제된 시험 환경의 실험 목적으로만 사용하세요. 모드 변경 후 기기를 재부팅하세요.
<!-- CARROT:SECTION:END USAGE -->

<!-- CARROT:SECTION:BEGIN REFERENCE -->
### 참고

페달·핸들·차량 버튼·BT 버튼은 반응 근거이며 각성의 보증이 아닙니다. 기본 모드도 모든 국가의 인증을 의미하지 않으며 [감시 시간·회복 조건·제한](https://github.com/ajouatom/openpilot/blob/carrot-wip/docs/user/ko/driver-monitoring.md)을 확인하세요.
<!-- CARROT:SECTION:END REFERENCE -->

<!-- CARROT:MANUAL:END DriverMonitoringMode -->

<!-- CARROT:SETTING:END DriverMonitoringMode -->

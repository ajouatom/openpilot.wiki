<!-- CARROT:GENERATED schema="1" locale="ko" group="VNAVI_CAMERA" param="VehicleNaviSectionAvgControl" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# 차량 내비 구간단속 평균속도 제어

**메뉴:** 주행 제어 \> 순정 내비 (vNAVI) \> 카메라·구간·스쿨존

---

<!-- CARROT:SETTING:BEGIN VehicleNaviSectionAvgControl -->
<a id="VehicleNaviSectionAvgControl"></a>

## 차량 내비 구간단속 평균속도 제어

`VehicleNaviSectionAvgControl`

외부 내비가 연결되지 않았을 때만 적용합니다. 구간 제한속도에 안전계수를 곱한 값을 목표 평균속도로 사용합니다. 정체 등으로 목표보다 느리게 달려 여유 시간이 생기면 크루즈 설정 속도까지 자동으로 허용합니다. 여유 시간이 줄면 구간 상한으로 돌아가며, 구간 종료 시 계산을 초기화합니다. 크루즈 버튼과 가속페달은 기존대로 작동합니다. 시작·중간·종점 카메라 앞에서는 지점 감속도 적용합니다.

<!-- CARROT:AUTO:BEGIN VehicleNaviSectionAvgControl -->
<!-- CARROT:AUTO:SOURCE facts="9f789067e4ca497089a8ed50d8a1342c6f2a5716d2e0a1e0c5e986505846f1f9" semantic="f92e02f1453bb5f67d0ed5bd91b502a028d80f4bf726eb3f6b635e25b42a445e" review="current" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **종류:** 토글
- **기본값:** `0`
- **범위:** `0` ~ `1`
- **메뉴:** 주행 제어 \> 순정 내비 (vNAVI) \> 카메라·구간·스쿨존
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END VehicleNaviSectionAvgControl -->

<!-- CARROT:MANUAL:BEGIN VehicleNaviSectionAvgControl -->
<!-- CARROT:REVIEW reviewed-for="f92e02f1453bb5f67d0ed5bd91b502a028d80f4bf726eb3f6b635e25b42a445e" reviewed-at="2026-12-08T00:00:00+09:00" -->
<!-- CARROT:SECTION:BEGIN BEHAVIOR -->
### 동작

외부 내비가 연결되지 않았을 때만 적용합니다. 구간 제한속도에 안전계수를 곱한 값을 목표 평균속도로 사용합니다. 정체 등으로 목표보다 느리게 달려 여유 시간이 생기면 크루즈 설정 속도까지 자동으로 허용합니다. 여유 시간이 줄면 구간 상한으로 돌아가며, 구간 종료 시 계산을 초기화합니다. 크루즈 버튼과 가속페달은 기존대로 작동합니다. 시작·중간·종점 카메라 앞에서는 지점 감속도 적용합니다.
<!-- CARROT:SECTION:END BEHAVIOR -->
<!-- CARROT:SECTION:BEGIN USAGE -->
### 사용

관련 상위 설정과 안내 상태를 함께 확인하십시오. 기능을 켠 뒤 안내 방향·거리·목표속도를 먼저 확인하고, 예상과 다르면 끄십시오.
<!-- CARROT:SECTION:END USAGE -->
<!-- CARROT:SECTION:BEGIN REFERENCE -->
### 참고

실차 CAN 수신과 실제 주행 검증은 별도입니다. [참고](https://github.com/ajouatom/openpilot/blob/carrot-wip/docs/user/ko/speed-deceleration.md).
<!-- CARROT:SECTION:END REFERENCE -->
<!-- CARROT:MANUAL:END VehicleNaviSectionAvgControl -->

<!-- CARROT:SETTING:END VehicleNaviSectionAvgControl -->

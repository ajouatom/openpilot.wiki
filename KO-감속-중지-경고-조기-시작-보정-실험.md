<!-- CARROT:GENERATED schema="1" locale="ko" group="VNAVI_CAMERA" param="VehicleNaviDecelCancelEarlyWarning" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# 감속 중지: 경고 조기 시작 보정 \[실험\]

**메뉴:** 주행 제어 \> 순정 내비 (vNAVI) \> 카메라·구간·스쿨존

---

<!-- CARROT:SETTING:BEGIN VehicleNaviDecelCancelEarlyWarning -->
<a id="VehicleNaviDecelCancelEarlyWarning"></a>

## 감속 중지: 경고 조기 시작 보정 \[실험\]

`VehicleNaviDecelCancelEarlyWarning`

일찍 시작한 단속 경고의 검색 범위를 최대 1.35배로 넓힘. 다른 경고와 잘못 연결돼 실제 카메라에서 감속하지 않을 수 있음.

<!-- CARROT:AUTO:BEGIN VehicleNaviDecelCancelEarlyWarning -->
<!-- CARROT:AUTO:SOURCE facts="973ff541884dc837deb65cbe4b165c79514c06ef9799daa588c740175318e690" semantic="b1dcad32caa722f04e385150b52182a3b37c19a74fc2692f4aabf4fc59b8b128" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **종류:** 토글
- **기본값:** `0`
- **범위:** `0` ~ `1`
- **메뉴:** 주행 제어 \> 순정 내비 (vNAVI) \> 카메라·구간·스쿨존
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END VehicleNaviDecelCancelEarlyWarning -->

<!-- CARROT:MANUAL:BEGIN VehicleNaviDecelCancelEarlyWarning -->
<!-- CARROT:REVIEW reviewed-for="ca6595f1bd5ba33a43b5c946ad4d3a7cb99440c06da4c111043f7d1654d3b7c6" reviewed-at="2026-10-14T00:00:00+09:00" -->
<!-- CARROT:SECTION:BEGIN BEHAVIOR -->
### 동작

상위 감속 중지 요청과 함께 켜면 일찍 시작된 단속 경고의 종류를 찾는 범위를 넓힙니다. 끄면 기존 짝 찾기 범위를 사용합니다.
<!-- CARROT:SECTION:END BEHAVIOR -->

<!-- CARROT:SECTION:BEGIN USAGE -->
### 사용

실험 기능입니다. 인접한 이동식 예고를 잘못 연결하면 실제 단속 감속을 건너뛸 수 있으므로 종류 매칭이 잘못된 차량에서 켜짐·꺼짐 결과를 확인합니다.
<!-- CARROT:SECTION:END USAGE -->
<!-- CARROT:MANUAL:END VehicleNaviDecelCancelEarlyWarning -->

<!-- CARROT:SETTING:END VehicleNaviDecelCancelEarlyWarning -->

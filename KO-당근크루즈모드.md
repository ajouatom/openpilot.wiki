<!-- CARROT:GENERATED schema="1" locale="ko" group="CRUISE_CARROT" param="CarrotCruiseMode" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# 당근크루즈모드

**메뉴:** 주행 제어 \> 크루즈·차간 \> 당근 크루즈

---

<!-- CARROT:SETTING:BEGIN CarrotCruiseMode -->
<a id="CarrotCruiseMode"></a>

## 당근크루즈모드

`CarrotCruiseMode`

Parallax가 도와주는 범위 0: 기존 방식 1: 가감속만 2: 가감속과 조향 3: 조건부 자동 전환. 부팅 시 꺼짐 모드 3은 LFA버튼작동모드 2로 설정 후 LFA를 짧게 눌렀다 떼면 대기. 다시 누르면 해제. 일반 크루즈는 별도로 켜야 함. 콤마4의 Carrot 표시가 회색이면 대기, 녹색이면 작동 중. 당근파일럿이 가감속을 제어할 때 신호 정지·교차로 통과·회전 안내 등 조건에 따라 작동. 모드 1~3은 Jetson Springbock 또는 NOO v8 필요. 처음 설정하면 인터넷 연결 후 두 기기 모두 재부팅. 마이크 소리 특징을 USB로 전송하며 소리 없이도 작동. 실험용.

<!-- CARROT:AUTO:BEGIN CarrotCruiseMode -->
<!-- CARROT:AUTO:SOURCE facts="2578277669a00534c5daec46943ccd7319912f06f8fdebed1e69834bdf36447d" semantic="84302b7c30102e949940f1003fedd10c04a8d3861013ff3f1b3f8f943dd24e80" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **종류:** 구간 선택
- **기본값:** `0`
- **범위:** `0` ~ `3`
- **변경 단위:** `1`
- **메뉴:** 주행 제어 \> 크루즈·차간 \> 당근 크루즈
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END CarrotCruiseMode -->

<!-- CARROT:MANUAL:BEGIN CarrotCruiseMode -->
<!-- CARROT:REVIEW reviewed-for="" -->
<!-- CARROT:MANUAL:END CarrotCruiseMode -->

<!-- CARROT:SETTING:END CarrotCruiseMode -->

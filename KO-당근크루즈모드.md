<!-- CARROT:GENERATED schema="1" locale="ko" group="CRUISE_CARROT" param="CarrotCruiseMode" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# 당근크루즈모드

**메뉴:** 주행 제어 \> 크루즈·차간 \> 당근 크루즈

---

<!-- CARROT:SETTING:BEGIN CarrotCruiseMode -->
<a id="CarrotCruiseMode"></a>

## 당근크루즈모드

`CarrotCruiseMode`

Parallax가 도와주는 범위 0: 기존 방식 1: 가감속만 2: 가감속과 조향 3: 조건부 자동 전환. 부팅 시 꺼짐 차로 변경 진행 중이나 운전자 조향이 감지되면 기본 조향을 사용합니다. 모드 3은 LFA버튼작동모드 2로 설정 후 LFA를 짧게 눌렀다 떼면 대기. 다시 누르면 해제. 일반 크루즈는 별도로 켜야 함. 콤마4의 Carrot 표시가 회색이면 대기, 녹색이면 작동 중. 당근파일럿이 가감속을 제어할 때 신호 정지·교차로 통과·회전 안내 등 조건에 따라 작동. 모드 1~3은 Jetson Springbock 또는 NOO v8 필요. 처음 설정하면 인터넷 연결 후 두 기기 모두 재부팅. 마이크 소리 특징을 USB로 전송하며 소리 없이도 작동. 실험용.

<!-- CARROT:AUTO:BEGIN CarrotCruiseMode -->
<!-- CARROT:AUTO:SOURCE facts="9b56cd6bd209acade6171698053a4fdf3dc6b2c9cb96f6de24d784e5f83b2611" semantic="8846b8223ad8c3fc08625477d86e580ff1de7b13c89352b4ee5f624f0dbf2e00" review="current" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **종류:** 구간 선택
- **기본값:** `0`
- **범위:** `0` ~ `3`
- **변경 단위:** `1`
- **메뉴:** 주행 제어 \> 크루즈·차간 \> 당근 크루즈
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END CarrotCruiseMode -->

<!-- CARROT:MANUAL:BEGIN CarrotCruiseMode -->
<!-- CARROT:REVIEW reviewed-for="8846b8223ad8c3fc08625477d86e580ff1de7b13c89352b4ee5f624f0dbf2e00" reviewed-at="2026-12-21T15:30:46+09:00" -->
<!-- CARROT:SECTION:BEGIN BEHAVIOR -->
### 동작

0은 기존 방식, 1은 가감속 보조, 2는 가감속과 조향 보조입니다. 3은 일반 크루즈 주행 중 필요한 구간에서만 자동으로 보조합니다.

모드 2와 3에서 차로 변경이 시작되거나 운전자 조향이 감지되면 기본 조향으로 돌아갑니다. 마지막 감지 후에도 약 0.75초간 유지합니다. 회전 안내가 끝난 직후 기본 경로가 곧게 펴지거나 반대를 향하는데 Parallax가 다시 회전 쪽으로 강하게 조향하려는 경우에도 기본 조향을 사용합니다. 고속 직선에서는 작은 조향 변화를 부드럽게 처리합니다. 녹색 표시 중에도 가감속만 보조할 수 있습니다.
<!-- CARROT:SECTION:END BEHAVIOR -->
<!-- CARROT:SECTION:BEGIN USAGE -->
### 사용

모드 3에서는 LFA버튼작동모드를 2로 선택한 뒤 LFA를 짧게 눌렀다 떼세요. 콤마4 속도 위의 회색 **Carrot**은 대기, 녹색은 실제 보조 중입니다. 다시 짧게 누르면 표시가 사라집니다.
<!-- CARROT:SECTION:END USAGE -->
<!-- CARROT:SECTION:BEGIN REFERENCE -->
### 참고

버튼만으로 일반 크루즈가 켜지지 않습니다. 당근파일럿이 가감속을 제어하면서 신호 정지나 안내된 회전 등 조건이 맞아야 작동합니다. 브레이크 홀드와 소프트홀드가 표시될 때는 Carrot이 가려집니다.

[관련 사용자 가이드](https://github.com/ajouatom/openpilot/blob/carrot-wip/docs/user/ko/cruise-gap.md)
<!-- CARROT:SECTION:END REFERENCE -->
<!-- CARROT:MANUAL:END CarrotCruiseMode -->

<!-- CARROT:SETTING:END CarrotCruiseMode -->

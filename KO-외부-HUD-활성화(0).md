<!-- CARROT:GENERATED schema="1" locale="ko" group="HUD_BASIC" param="ClusterHud" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# 외부 HUD 활성화(0)

**메뉴:** 화면 표시 \> 외부 HUD \> 기본

---

<!-- CARROT:SETTING:BEGIN ClusterHud -->
<a id="ClusterHud"></a>

## 외부 HUD 활성화(0)

`ClusterHud`

0: 끄기 1: TURZX 9.2인치 본체에 USB로 연결한 HUD에만 적용됩니다. Jetson에 연결한 HUD는 이 설정과 무관하게 자동 실행됩니다. 시동 OFF 시 화면을 끄며, 항상 켜기는 HUD 디버그 설정을 따릅니다. 본체 출력은 10 FPS, eGPU 활성 시 5 FPS이며 Jetson 출력은 10 FPS입니다. CPU 배치와 우선순위는 자동 관리합니다.

<!-- CARROT:AUTO:BEGIN ClusterHud -->
<!-- CARROT:AUTO:SOURCE facts="749de5aa7749970decd24618950bba1b88ca605c122202b53d8cc79b83ff1fb9" semantic="81970d96f2b12ad26616ab2660a22c01a8a3907169656f1ddba0f72849732f59" review="current" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **종류:** 토글
- **기본값:** `0`
- **범위:** `0` ~ `1`
- **메뉴:** 화면 표시 \> 외부 HUD \> 기본
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END ClusterHud -->

<!-- CARROT:MANUAL:BEGIN ClusterHud -->
<!-- CARROT:REVIEW reviewed-for="81970d96f2b12ad26616ab2660a22c01a8a3907169656f1ddba0f72849732f59" reviewed-at="2026-10-06T07:36:55+09:00" -->
<!-- CARROT:SECTION:BEGIN BEHAVIOR -->
### 동작

본체 USB에 직접 연결한 HUD를 켜고 끕니다. Jetson에 연결한 HUD는 이 설정과 무관하게 자동 실행됩니다.
<!-- CARROT:SECTION:END BEHAVIOR -->

<!-- CARROT:SECTION:BEGIN USAGE -->
### 사용

기본적으로 시동 OFF 시 화면을 끕니다. 시동 OFF에도 표시하려면 HUD 디버그의 항상 켜기를 사용하며, 밝기와 화면 구성은 기존 HUD 설정에서 조정합니다.

Jetson HUD는 Jetson 온도를 표시하고 장치의 온도 한계에 가까워지면 경고합니다. 경고 시 팬과 통풍 상태를 확인하세요.
<!-- CARROT:SECTION:END USAGE -->
<!-- CARROT:MANUAL:END ClusterHud -->

<!-- CARROT:SETTING:END ClusterHud -->

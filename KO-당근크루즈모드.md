<!-- CARROT:GENERATED schema="1" locale="ko" group="CRUISE_CARROT" param="CarrotCruiseMode" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# 당근크루즈모드

**메뉴:** 주행 제어 \> 크루즈·차간 \> 당근 크루즈

---

<!-- CARROT:SETTING:BEGIN CarrotCruiseMode -->
<a id="CarrotCruiseMode"></a>

## 당근크루즈모드

`CarrotCruiseMode`

당근크루즈 활성 중 Parallax 적용 범위 0: 기존 방식 1: 가감속만 2: 가감속과 조향 3: 부팅 시 꺼짐. LFA버튼작동모드 2에서 짧게 눌러 당크 레디 켜기·끄기. 레디 상태로 크루즈 주행 중 신호 정지·회전·분기 안내 구간에서 가감속과 조향 보조 모드 1~3은 마이크 소리의 특징값을 USB로 Jetson에 전송. 소리 입력 없이도 작동함. Springbock 선택 후 콤마와 Jetson 모두 재부팅 필요. 첫 준비 시 인터넷 필요. 준비 전과 오류 시 기존 방식으로 작동함. 실험용.

<!-- CARROT:AUTO:BEGIN CarrotCruiseMode -->
<!-- CARROT:AUTO:SOURCE facts="3d55aed1161b821462fce5fecc72a42750487e2ae4ccefe8508947b98c032c4a" semantic="619543948ea39c8a1acbcc631e8edf5d0be18d413bc76e9bf5ecfeab27e1c156" review="needs_review" -->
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

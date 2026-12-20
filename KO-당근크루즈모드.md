<!-- CARROT:GENERATED schema="1" locale="ko" group="CRUISE_CARROT" param="CarrotCruiseMode" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# 당근크루즈모드

**메뉴:** 주행 제어 \> 크루즈·차간 \> 당근 크루즈

---

<!-- CARROT:SETTING:BEGIN CarrotCruiseMode -->
<a id="CarrotCruiseMode"></a>

## 당근크루즈모드

`CarrotCruiseMode`

당근크루즈 활성 중 Parallax 적용 범위 0: 기존 방식 1: 가감속만 2: 가감속과 조향 3: 부팅 시 꺼짐. LFA 버튼 모드 2에서 짧게 눌러 당크 레디 또는 해제. 크루즈 작동 중 신호 정지·출발 후 직진·회전·분기에서 가감속과 조향, 커브·정지차량 접근은 감속 보조만 모드 1~3은 마이크 소리의 특징값을 USB로 Jetson에 전송. 소리 입력 없이도 작동함. Springbock 선택 후 콤마와 Jetson 모두 재부팅 필요. 첫 준비 시 인터넷 필요. 준비 전과 오류 시 기존 방식으로 작동함. 실험용.

<!-- CARROT:AUTO:BEGIN CarrotCruiseMode -->
<!-- CARROT:AUTO:SOURCE facts="9fe361079946c68e77097a578931ed1461c8f4d934c639568fc9979cae65aa2e" semantic="cdeddbf414e4aebceab04c6327b9d1defe896bcf20e43f439a74e86c712e0ae4" review="needs_review" -->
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

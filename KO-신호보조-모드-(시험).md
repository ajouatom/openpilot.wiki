<!-- CARROT:GENERATED schema="1" locale="ko" group="SPEED_TRAFFIC" param="SignalAssistMode" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# 신호보조 모드 (시험)

**메뉴:** 주행 제어 \> 속도·감속 \> 신호감지

---

<!-- CARROT:SETTING:BEGIN SignalAssistMode -->
<a id="SignalAssistMode"></a>

## 신호보조 모드 (시험)

`SignalAssistMode`

0:신호보조 끔. 1:판정·표시·알림과 정차 중 적색 출발 제한. 2:1의 기능에 감속 준비 추가. 앞차 없이 유효한 적색을 확인하면 약 -0.5m/s²까지 점진적으로 감속을 요청합니다. 변경은 약 1초 내 반영되며 관측기 재시작은 더 걸릴 수 있습니다. 기본 모델의 신호감지와 별개입니다. 오감지·미감지가 가능한 시험 기능입니다.

<!-- CARROT:AUTO:BEGIN SignalAssistMode -->
<!-- CARROT:AUTO:SOURCE facts="6a9e2702a6b0267e26765ee6e0255370cdd758a130c9f78407362468563704cd" semantic="bbe18a6c19840473a81e3aee6137acfb15029f4377994903ddef0cb9f16071c0" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **종류:** 구간 선택
- **기본값:** `0`
- **범위:** `0` ~ `2`
- **변경 단위:** `1`
- **메뉴:** 주행 제어 \> 속도·감속 \> 신호감지
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END SignalAssistMode -->

<!-- CARROT:MANUAL:BEGIN SignalAssistMode -->
<!-- CARROT:REVIEW reviewed-for="" -->
<!-- CARROT:MANUAL:END SignalAssistMode -->

<!-- CARROT:SETTING:END SignalAssistMode -->

<!-- CARROT:GENERATED schema="1" locale="ko" group="SPEED_TRAFFIC" param="SignalAssistMode" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# 신호보조 모드 (시험)

**메뉴:** 주행 제어 \> 속도·감속 \> 신호감지

---

<!-- CARROT:SETTING:BEGIN SignalAssistMode -->
<a id="SignalAssistMode"></a>

## 신호보조 모드 (시험)

`SignalAssistMode`

0:신호보조 끔. 1:판정·표시·알림과 정차 중 적색 출발 제한. 2:1의 기능에 감속 준비 추가. 앞차 없이 유효한 적색을 확인하면 약 -0.5m/s²까지 점진적으로 감속을 요청합니다. 야간에는 같은 방향의 적색 램프 2개 이상과 도로 범위 지지를 확인하며 정지거리를 만들지는 않습니다. 적색 증거 소실·녹색 충돌 시 준비 감속을 해제합니다. 변경은 약 1초 내 반영되며 관측기 재시작은 더 걸릴 수 있습니다. 기본 모델의 신호감지와 별개이며 오감지·미감지가 가능한 시험 기능입니다.

<!-- CARROT:AUTO:BEGIN SignalAssistMode -->
<!-- CARROT:AUTO:SOURCE facts="64c9a81b64008549eb5b611109ee7d7b7008398593c03a251f0b9a6487b0c208" semantic="fbcb1c3cd7ab45645c0510d2c7f8b4a872d317dfdf2e1a347f5b64de5a9a3439" review="needs_review" -->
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

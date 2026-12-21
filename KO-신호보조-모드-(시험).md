<!-- CARROT:GENERATED schema="1" locale="ko" group="SPEED_TRAFFIC" param="SignalAssistMode" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# 신호보조 모드 (시험)

**메뉴:** 주행 제어 \> 속도·감속 \> 신호감지

---

<!-- CARROT:SETTING:BEGIN SignalAssistMode -->
<a id="SignalAssistMode"></a>

## 신호보조 모드 (시험)

`SignalAssistMode`

0: 사용 안 함 1: 신호 표시·알림 + 정차 중 적색 신호 출발 제한 2: 1번 + 주행 중 적색 신호 감속 준비 콤마3·3X(1928×1208)는 1·2 모두 신호색 표시만 지원 오인식·미감지 가능. 보조 감속만으로는 정지하지 않음.

<!-- CARROT:AUTO:BEGIN SignalAssistMode -->
<!-- CARROT:AUTO:SOURCE facts="357e2591b4c6092dd4a5149db5766b70fb38dca30bc866bf4c32427dacdd725c" semantic="6bb04759f9ab8af0036b1b38d9bcafc7f8e1886adf8fa7664707bfd6420e5985" review="needs_review" -->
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
<!-- CARROT:SECTION:BEGIN BEHAVIOR -->
### 동작

정차용 적색 출발 제한은 정차·저속 출발 중 유지하며, 5km/h를 넘으면 이전 정지 기억을 해제합니다. 출발 후 앞차 인식이 끊겨도 이 기억으로 다시 정지시키지 않으며, 기존 모델·앞차 제어와 운전자가 지정한 정지는 유지합니다.
<!-- CARROT:SECTION:END BEHAVIOR -->
<!-- CARROT:MANUAL:END SignalAssistMode -->

<!-- CARROT:SETTING:END SignalAssistMode -->

<!-- CARROT:GENERATED schema="1" locale="ko" group="VEH_CANFD" param="CanfdStopRetry" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# CANFD 정지 재시도 (시험)

**메뉴:** 차량·하드웨어 \> CANFD·HDA

---

<!-- CARROT:SETTING:BEGIN CanfdStopRetry -->
<a id="CanfdStopRetry"></a>

## CANFD 정지 재시도 (시험)

`CanfdStopRetry`

기본 OFF. 현대·기아 CANFD 오픈파일럿 종방향 제어용 시험 기능입니다. OFF는 기존 정지 동작, ON은 순정형 정지 요청 후 움직임이 지속되면 감속·재요청합니다. 차종별 완전 정지는 검증되지 않았습니다. 변경 후 기기를 재부팅하세요.

<!-- CARROT:AUTO:BEGIN CanfdStopRetry -->
<!-- CARROT:AUTO:SOURCE facts="30177857508c9508b962a872bb1d603886fce961baaf2c88351970b5815f0d05" semantic="5b3d1cb7eec758f522b3c9ed4233f18c8454d9a4ec6f626851268864b55874a9" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **종류:** 토글
- **기본값:** `0`
- **범위:** `0` ~ `1`
- **메뉴:** 차량·하드웨어 \> CANFD·HDA
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END CanfdStopRetry -->

<!-- CARROT:MANUAL:BEGIN CanfdStopRetry -->
<!-- CARROT:REVIEW reviewed-for="" -->
<!-- CARROT:MANUAL:END CanfdStopRetry -->

<!-- CARROT:SETTING:END CanfdStopRetry -->

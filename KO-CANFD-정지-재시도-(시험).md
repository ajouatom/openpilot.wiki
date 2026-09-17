<!-- CARROT:GENERATED schema="1" locale="ko" group="VEH_CANFD" param="CanfdStopRetry" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# CANFD 정지 재시도 (시험)

**메뉴:** 차량·하드웨어 \> CANFD·HDA

---

<!-- CARROT:SETTING:BEGIN CanfdStopRetry -->
<a id="CanfdStopRetry"></a>

## CANFD 정지 재시도 (시험)

`CanfdStopRetry`

기본 OFF. 현대·기아 CANFD 오픈파일럿 종방향 제어용 시험 기능입니다. OFF는 기존 정지 동작, ON은 순정형 정지 요청 후 움직임이 지속되면 감속·재요청합니다. 차종별 완전 정지는 검증되지 않았습니다. 변경은 주행 중에도 약 0.5초 이내 반영됩니다. 전환 시 정지 요청 방식이 바뀝니다.

<!-- CARROT:AUTO:BEGIN CanfdStopRetry -->
<!-- CARROT:AUTO:SOURCE facts="1d8c11a3c2a7288d5f84e20038d4e7125b84c4bf2a662d5f4cfea712b9cd9ac6" semantic="77cf8f06b67cf9a1eafcc5931a60f58b46aa99ea881e20636fc89e2f5a6623e4" review="current" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **종류:** 토글
- **기본값:** `0`
- **범위:** `0` ~ `1`
- **메뉴:** 차량·하드웨어 \> CANFD·HDA
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END CanfdStopRetry -->

<!-- CARROT:MANUAL:BEGIN CanfdStopRetry -->
<!-- CARROT:REVIEW reviewed-for="77cf8f06b67cf9a1eafcc5931a60f58b46aa99ea881e20636fc89e2f5a6623e4" reviewed-at="2026-09-17T10:04:52.108633+00:00" -->
<!-- CARROT:SECTION:BEGIN BEHAVIOR -->
### 동작

현대·기아 CANFD에서 오픈파일럿이 종방향을 제어할 때 적용합니다. 꺼짐은 기존 정지 동작을 유지하고, 켜짐은 저속 정지 요청 중 aReq를 0으로 보내며 움직임이 지속되면 StopReq 해제·감속 후 한 번 재요청합니다.

재시도 후에도 움직이면 반복 토글하지 않고 음수 감속 요청을 유지합니다. 켜짐에서는 InfoDisplay·byte7을 0으로 보내고, 정지 요청 중 Lower는 순정값을 복사하지 않고 고정 시험값을 사용합니다.
<!-- CARROT:SECTION:END BEHAVIOR -->

<!-- CARROT:SECTION:BEGIN USAGE -->
### 사용

재부팅 없이 주행 중에도 약 0.5초 이내 반영됩니다. ON/OFF 전환 때만 재시도 상태를 초기화하며, 같은 값을 유지하면 진행 중인 재시도는 보존합니다.

<!-- CARROT:NOTICE level="CAUTION" -->
> [!CAUTION]
> 차종별 완전 정지와 추돌 방지 효과가 입증된 기능은 아닙니다. 직접 제동할 수 있는 통제된 장소에서 확인하세요. 정지 중에도 설정 전환 즉시 요청 방식이 바뀝니다. 끄면 다음 설정 갱신 때 기존 방식으로 돌아갑니다.
<!-- CARROT:NOTICE:END -->
<!-- CARROT:SECTION:END USAGE -->

<!-- CARROT:SECTION:BEGIN REFERENCE -->
### 참고

고정 정지시작가속도는 유지되며, 이 설정은 CAN 송신 단계의 정지 요청 방식을 바꿉니다. [정지 제어 상세 설명](https://github.com/ajouatom/openpilot/blob/carrot-wip/docs/user/ko/cruise-gap.md)을 참고하세요.
<!-- CARROT:SECTION:END REFERENCE -->

<!-- CARROT:MANUAL:END CanfdStopRetry -->

<!-- CARROT:SETTING:END CanfdStopRetry -->

<!-- CARROT:GENERATED schema="1" locale="ko" group="VEH_CANFD" param="CanfdStopRetry" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# CANFD 정지 재시도 (시험)

**메뉴:** 차량·하드웨어 \> CANFD·HDA

---

<!-- CARROT:SETTING:BEGIN CanfdStopRetry -->
<a id="CanfdStopRetry"></a>

## CANFD 정지 재시도 (시험)

`CanfdStopRetry`

기본 OFF. 현대·기아 CANFD 오픈파일럿 종방향 제어용 시험 기능입니다. ON은 일반 ACC의 저속 정지 판단을 앞당기며, 정지 요청 시 직전 가속도 출력에서 -0.50m/s²로 서서히 수렴합니다. 소프트홀드는 음수 요청을 먼저 보내며, 움직임이 지속되면 감속 후 한 번 재요청합니다. 차종별 완전 정지는 검증되지 않았습니다. 주행 중 변경은 약 0.5초 이내 반영되며 OFF는 기존 방식입니다.

<!-- CARROT:AUTO:BEGIN CanfdStopRetry -->
<!-- CARROT:AUTO:SOURCE facts="5dc835a19e7bdfada252617bf8bc8f3787c98159c6ba3a0dafb3551cc56fcebd" semantic="b790d5ccd5699a7dd7e5ab8215a520e16c220d973589d37a8c5c898e462227d3" review="current" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **종류:** 토글
- **기본값:** `0`
- **범위:** `0` ~ `1`
- **메뉴:** 차량·하드웨어 \> CANFD·HDA
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END CanfdStopRetry -->

<!-- CARROT:MANUAL:BEGIN CanfdStopRetry -->
<!-- CARROT:REVIEW reviewed-for="b790d5ccd5699a7dd7e5ab8215a520e16c220d973589d37a8c5c898e462227d3" reviewed-at="2026-09-23T01:13:13Z" -->
<!-- CARROT:SECTION:BEGIN BEHAVIOR -->
### 동작

현대·기아 CANFD 오픈파일럿 종방향 제어에 적용하며, 꺼짐은 기존 방식을 유지합니다. 켜짐은 일반 ACC의 저속 정지 판단을 앞당기고 실제 가속도가 -0.50m/s² 이상일 때 정지 단계로 전환합니다.

정차 소프트홀드는 음수 aReq를 먼저 요청하고, 송신 aReqValue가 -0.50m/s² 이하인 프레임 두 회를 완료한 뒤 StopReq를 켭니다. 브레이크를 밟은 채 준비하는 예외는 소프트홀드가 준비되고 모든 속도 입력이 0.10m/s 이하일 때만 적용합니다.

StopReq가 켜지면 두 aReq는 직전 aReqValue 출력에서 -0.50m/s²로 서서히 수렴합니다. -0.30이면 더 음수로, -1.00이면 덜 음수로 바뀌며 양수로 진입하면 0에서 시작합니다.

InfoDisplay·byte7은 0, Lower는 고정 시험값 0.20을 사용합니다. 움직임이 지속되면 감속 후 한 번 재요청하고 직전 출력에서 다시 수렴합니다. 이후에도 움직이면 반복 토글 없이 음수 감속을 유지합니다.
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

일반 ACC의 계획상 정지 판단은 최대 1초 앞당기며, 가속도 계획과 혼합 모드 정지 판단은 바꾸지 않습니다. aReq 수렴 속도는 차종의 정지 감속 변화율과 jerk 제한을 따르며 목표를 넘지 않습니다. 소프트홀드 준비 시간도 jerk 제한에 따라 달라집니다. [정지 제어 상세 설명](https://github.com/ajouatom/openpilot/blob/carrot-wip/docs/user/ko/cruise-gap.md)을 참고하세요.
<!-- CARROT:SECTION:END REFERENCE -->

<!-- CARROT:MANUAL:END CanfdStopRetry -->

<!-- CARROT:SETTING:END CanfdStopRetry -->

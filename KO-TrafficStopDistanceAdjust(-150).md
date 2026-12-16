<!-- CARROT:GENERATED schema="1" locale="ko" group="SPEED_TRAFFIC" param="TrafficStopDistanceAdjust" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# TrafficStopDistanceAdjust(-150)

**메뉴:** 주행 제어 \> 속도·감속 \> 신호감지

---

<!-- CARROT:SETTING:BEGIN TrafficStopDistanceAdjust -->
<a id="TrafficStopDistanceAdjust"></a>

## TrafficStopDistanceAdjust(-150)

`TrafficStopDistanceAdjust`

신호 정지 위치를 앞뒤로 보정함. 정지점 바로 앞에 정차한 차량이 있으면 해당 차량을 기준으로 보정함.

<!-- CARROT:AUTO:BEGIN TrafficStopDistanceAdjust -->
<!-- CARROT:AUTO:SOURCE facts="9124d9df249ea910f4a1ee5d3075e9ec027e92e05e5d9b5af8617bd23e41ed16" semantic="df0da5054332eca0408b74696ffef613d9444a700a7c10674b5b5cdc0daaa6a3" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **종류:** 숫자
- **기본값:** `-150cm`
- **범위:** `-600cm` ~ `600cm`
- **변경 단위:** `100`
- **표시 단위:** `cm`
- **메뉴:** 주행 제어 \> 속도·감속 \> 신호감지
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END TrafficStopDistanceAdjust -->

<!-- CARROT:MANUAL:BEGIN TrafficStopDistanceAdjust -->
<!-- CARROT:REVIEW reviewed-for="97928b4e4d95a660327b16834bf290d7c92ac14c300939e11ba569c177f25244" reviewed-at="2026-07-24T16:44:29+09:00" -->
<!-- CARROT:SECTION:BEGIN BEHAVIOR -->
### 동작

차량이 움직이는 동안 신호 정지용 가상 장애물 위치에 더하는 거리 보정입니다.

- **양수:** 정지 목표를 도로 진행 방향으로 더 멀리 옮깁니다.
- **음수:** 정지 목표를 차량 쪽으로 당깁니다.

정지 상태에서는 코드가 별도의 `-2 m` 보정을 사용합니다.
<!-- CARROT:SECTION:END BEHAVIOR -->

<!-- CARROT:SECTION:BEGIN USAGE -->
### 사용

신호가 명확히 보이는 동일 교차로에서 감지·정지·출발 시점과 정지 위치를 확인합니다.
<!-- CARROT:SECTION:END USAGE -->

<!-- CARROT:SECTION:BEGIN REFERENCE -->
### 참고

[관련 사용자 가이드](https://github.com/ajouatom/openpilot/blob/carrot-wip/docs/user/ko/speed-deceleration.md)

미터법을 끄면 웹 표시·숫자 입력·+/− 조정에 ft를 사용합니다. 입력은 기존 저장 정밀도로 반올림하여 다시 표시하며, 설명의 명시된 단위 예시는 그대로 읽습니다. 기존 저장값과 프로필은 자동 변환하지 않습니다.
<!-- CARROT:SECTION:END REFERENCE -->
<!-- CARROT:MANUAL:END TrafficStopDistanceAdjust -->

<!-- CARROT:SETTING:END TrafficStopDistanceAdjust -->

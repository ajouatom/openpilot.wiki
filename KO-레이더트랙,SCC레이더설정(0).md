<!-- CARROT:GENERATED schema="1" locale="ko" group="VEH_RADAR" param="EnableRadarTracks" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# 레이더트랙,SCC레이더설정(0)

**메뉴:** 차량·하드웨어 \> 레이더

---

<!-- CARROT:SETTING:BEGIN EnableRadarTracks -->
<a id="EnableRadarTracks"></a>

## 레이더트랙,SCC레이더설정(0)

`EnableRadarTracks`

-2: VOACC 비전 only 시험 -1: SCC 항상 사용 0: SCC 레이더 사용 1: 레이더트랙 사용 2: 레이더트랙 + 저속 SCC 함께 사용 3: 레이더트랙 + SCC 항상 사용 + 끼어드는 차량 + 스텔스 차량

<!-- CARROT:AUTO:BEGIN EnableRadarTracks -->
<!-- CARROT:AUTO:SOURCE facts="bbd03395fc1755f9dfccac2dc90b89a041d709942c854de30d36f211e5a2e2c4" semantic="4cf6a58afa44dabeeb6f6bf38a2c578c4db534dc670f23f3465055b92c57649e" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **종류:** 선택
- **기본값:** `0`
- **범위:** `-2` ~ `3`
- **변경 단위:** `1`
- **메뉴:** 차량·하드웨어 \> 레이더
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END EnableRadarTracks -->

<!-- CARROT:MANUAL:BEGIN EnableRadarTracks -->
<!-- CARROT:REVIEW reviewed-for="3cf7c6bc1b0e46e53e8ec354e204b3ccc27240cc271b8b53c5acf6007208e881" reviewed-at="2026-07-24T16:44:29+09:00" -->
<!-- CARROT:SECTION:BEGIN BEHAVIOR -->
### 동작

선택값에 따라 다음과 같이 동작합니다.

- `-2` — VOACC 비전 only 시험
- `-1` — SCC 항상 사용
- `0` — SCC 레이더 사용
- `1` — 레이더트랙 사용
- `2` — 레이더트랙 + 저속 SCC 함께 사용
- `3` — 레이더트랙 + 저속 SCC + 끼어드는 차량 + 스텔스 차량
<!-- CARROT:SECTION:END BEHAVIOR -->

<!-- CARROT:SECTION:BEGIN USAGE -->
### 사용

지원되는 레이더 구성에서 한 항목씩 변경하고, 같은 선행차·끼어들기 조건에서 탐지와 추적을 확인합니다.
<!-- CARROT:SECTION:END USAGE -->

<!-- CARROT:SECTION:BEGIN REFERENCE -->
### 참고

<!-- CARROT:NOTICE level="WARNING" -->
> [!WARNING]
> 물리적 레이더 장착 여부만으로 지원을 판단할 수 없습니다. 동일 차량 구성에서 메시지 수신과 추적 결과를 확인해야 합니다.
<!-- CARROT:NOTICE:END -->

[관련 사용자 가이드](https://github.com/ajouatom/openpilot/blob/carrot-wip/docs/user/ko/radar.md)
<!-- CARROT:SECTION:END REFERENCE -->
<!-- CARROT:MANUAL:END EnableRadarTracks -->

<!-- CARROT:SETTING:END EnableRadarTracks -->

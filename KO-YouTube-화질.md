<!-- CARROT:GENERATED schema="1" locale="ko" group="SYS_YOUTUBE" param="CarrotYouTubeQuality" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# YouTube 화질

**메뉴:** 시스템 \> 녹화·전원 \> YouTube 라이브

---

<!-- CARROT:SETTING:BEGIN CarrotYouTubeQuality -->
<a id="CarrotYouTubeQuality"></a>

## YouTube 화질

`CarrotYouTubeQuality`

송출 영상 0: 저화질 (데이터 절약) 1: 중화질 (기본 전방) 2: 고화질 (선명한 전방) 3: 광각 (넓은 시야)

<!-- CARROT:AUTO:BEGIN CarrotYouTubeQuality -->
<!-- CARROT:AUTO:SOURCE facts="e1b9c916144e9b3b098ef9d26d6292c0f1f3dab86b94648ba73c3e8d9a2334db" semantic="ba24c368a5c45769ae2f0b002fb5812c443e966dda941c62b8121a1e703d4f89" review="current" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **종류:** 구간 선택
- **기본값:** `0`
- **범위:** `0` ~ `3`
- **변경 단위:** `1`
- **메뉴:** 시스템 \> 녹화·전원 \> YouTube 라이브
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END CarrotYouTubeQuality -->

<!-- CARROT:MANUAL:BEGIN CarrotYouTubeQuality -->
<!-- CARROT:REVIEW reviewed-for="ba24c368a5c45769ae2f0b002fb5812c443e966dda941c62b8121a1e703d4f89" reviewed-at="2026-07-24T16:44:29+09:00" -->
<!-- CARROT:SECTION:BEGIN BEHAVIOR -->
### 동작

선택값에 따라 다음과 같이 동작합니다.

- `0` — 저화질 (데이터 절약)
- `1` — 중화질 (기본 전방)
- `2` — 고화질 (선명한 전방)
- `3` — 광각 (넓은 시야)
<!-- CARROT:SECTION:END BEHAVIOR -->

<!-- CARROT:SECTION:BEGIN USAGE -->
### 사용

정차 상태에서 송출 설정을 마친 뒤 테스트 송출로 영상·음성·자막과 업로드 상태를 확인합니다.
<!-- CARROT:SECTION:END USAGE -->
<!-- CARROT:MANUAL:END CarrotYouTubeQuality -->

<!-- CARROT:SETTING:END CarrotYouTubeQuality -->

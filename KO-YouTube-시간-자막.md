<!-- CARROT:GENERATED schema="1" locale="ko" group="SYS_YOUTUBE" param="CarrotYouTubeTimestamp" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# YouTube 시간 자막

**메뉴:** 시스템 \> 녹화·전원 \> YouTube 라이브

---

<!-- CARROT:SETTING:BEGIN CarrotYouTubeTimestamp -->
<a id="CarrotYouTubeTimestamp"></a>

## YouTube 시간 자막

`CarrotYouTubeTimestamp`

영상 재인코딩 없이 현재 시간을 CEA-608/708 자막으로 송출합니다. 송출 시작 전에 Live Control Room의 스트림 설정 \> 자막에서 '내장 608/708'을 선택해야 합니다. 종료된 영상의 수정 화면에서는 설정할 수 없습니다. 0: 끄기, 1: 켜기

<!-- CARROT:AUTO:BEGIN CarrotYouTubeTimestamp -->
<!-- CARROT:AUTO:SOURCE facts="5ebdc9ee7cc2fc91c9c5e3b8a82acd5c7430a6179aac3a1b33a6553a34256b3b" semantic="122b5a9fd85ecfaaf4c18f822952cba3de3d6e5db93200a83c33fe791e371174" review="current" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **종류:** 토글
- **기본값:** `0`
- **범위:** `0` ~ `1`
- **메뉴:** 시스템 \> 녹화·전원 \> YouTube 라이브
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END CarrotYouTubeTimestamp -->

<!-- CARROT:MANUAL:BEGIN CarrotYouTubeTimestamp -->
<!-- CARROT:REVIEW reviewed-for="122b5a9fd85ecfaaf4c18f822952cba3de3d6e5db93200a83c33fe791e371174" reviewed-at="2026-07-24T16:44:29+09:00" -->
<!-- CARROT:SECTION:BEGIN BEHAVIOR -->
### 동작

선택값에 따라 다음과 같이 동작합니다.

- `0` — 끄기
- `1` — 켜기
<!-- CARROT:SECTION:END BEHAVIOR -->

<!-- CARROT:SECTION:BEGIN USAGE -->
### 사용

정차 상태에서 송출 설정을 마친 뒤 테스트 송출로 영상·음성·자막과 업로드 상태를 확인합니다.
<!-- CARROT:SECTION:END USAGE -->

<!-- CARROT:SECTION:BEGIN REFERENCE -->
### 참고

<!-- CARROT:NOTICE level="IMPORTANT" -->
> [!IMPORTANT]
> 송출을 시작하기 전에 YouTube Live Control Room에서 내장 608/708 자막을 선택해야 합니다.
<!-- CARROT:NOTICE:END -->
<!-- CARROT:SECTION:END REFERENCE -->
<!-- CARROT:MANUAL:END CarrotYouTubeTimestamp -->

<!-- CARROT:SETTING:END CarrotYouTubeTimestamp -->

<!-- CARROT:GENERATED schema="1" locale="ko" group="SYS_YOUTUBE" param="CarrotYouTubeLive" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# YouTube 송출

**메뉴:** 시스템 \> 녹화·전원 \> YouTube 라이브

---

<!-- CARROT:SETTING:BEGIN CarrotYouTubeLive -->
<a id="CarrotYouTubeLive"></a>

## YouTube 송출

`CarrotYouTubeLive`

주행 중 선택한 카메라 영상을 YouTube Live로 송출합니다. 0: 끄기, 1: 켜기

<!-- CARROT:AUTO:BEGIN CarrotYouTubeLive -->
<!-- CARROT:AUTO:SOURCE facts="7b30e60361aa79e7012a28ab6b3924e6368a9417acda92dbefd40d74cccd18f9" semantic="30151fca6f30cd7cd19855fdd07de5418e022feee56218c9f1d1dab36daedb91" review="current" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **종류:** 토글
- **기본값:** `0`
- **범위:** `0` ~ `1`
- **메뉴:** 시스템 \> 녹화·전원 \> YouTube 라이브
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END CarrotYouTubeLive -->

<!-- CARROT:MANUAL:BEGIN CarrotYouTubeLive -->
<!-- CARROT:REVIEW reviewed-for="30151fca6f30cd7cd19855fdd07de5418e022feee56218c9f1d1dab36daedb91" reviewed-at="2026-07-24T16:44:29+09:00" -->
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
> 송출 키와 네트워크가 준비되어야 하며, 송출 중에는 카메라 인코딩·메모리·업로드 대역폭을 사용합니다.
> https://discord.com/channels/1233051768569598022/1478198002702221333/1521797974114697298
<!-- CARROT:NOTICE:END -->
<!-- CARROT:SECTION:END REFERENCE -->
<!-- CARROT:MANUAL:END CarrotYouTubeLive -->

<!-- CARROT:SETTING:END CarrotYouTubeLive -->

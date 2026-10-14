<!-- CARROT:GENERATED schema="1" locale="ko" group="HUD_SCREEN" param="ClusterHudEncoder" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# 외부 HUD 인코더(0)

**메뉴:** 화면 표시 \> 외부 HUD \> 화면·카메라

---

<!-- CARROT:SETTING:BEGIN ClusterHudEncoder -->
<a id="ClusterHudEncoder"></a>

## 외부 HUD 인코더(0)

`ClusterHudEncoder`

0: 자동(하드웨어 H264 -\> 소프트웨어 H264 -\> JPEG) 1: JPEG 2: 하드웨어 H264 3: 소프트웨어 H264(ffmpeg/libx264) 등록된 S3 Wi-Fi 출력은 이 선택과 무관하게 JPEG를 사용합니다.

<!-- CARROT:AUTO:BEGIN ClusterHudEncoder -->
<!-- CARROT:AUTO:SOURCE facts="a8fe9db5dc14b9e1c62c3755bd1e1e29dbf2c644690ac5f587d9261f9bb25bc5" semantic="025ef865567c473bd84b58ab05212c6f3e7bbd3bcdc12788db3b9fe5533089b8" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **종류:** 구간 선택
- **기본값:** `0`
- **범위:** `0` ~ `3`
- **변경 단위:** `1`
- **메뉴:** 화면 표시 \> 외부 HUD \> 화면·카메라
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END ClusterHudEncoder -->

<!-- CARROT:MANUAL:BEGIN ClusterHudEncoder -->
<!-- CARROT:REVIEW reviewed-for="025ef865567c473bd84b58ab05212c6f3e7bbd3bcdc12788db3b9fe5533089b8" reviewed-at="2026-10-14T22:19:45+09:00" -->
<!-- CARROT:SECTION:BEGIN BEHAVIOR -->
### 동작

선택값에 따라 다음과 같이 동작합니다.

- `0` — 자동(하드웨어 H264 -> 소프트웨어 H264 -> JPEG)
- `1` — JPEG
- `2` — 하드웨어 H264
- `3` — 소프트웨어 H264(ffmpeg/libx264)
등록된 ESP32-S3 Wi-Fi 출력은 이 선택과 무관하게 JPEG를 사용합니다. 직접 USB 출력의 인코더 선택은 기존과 같습니다.
<!-- CARROT:SECTION:END BEHAVIOR -->

<!-- CARROT:SECTION:BEGIN USAGE -->
### 사용

외부 HUD에서 화면 지연·선명도·CPU 사용량을 함께 확인하며 모드를 선택합니다.
<!-- CARROT:SECTION:END USAGE -->
<!-- CARROT:MANUAL:END ClusterHudEncoder -->

<!-- CARROT:SETTING:END ClusterHudEncoder -->

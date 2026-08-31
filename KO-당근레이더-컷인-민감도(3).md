<!-- CARROT:GENERATED schema="1" locale="ko" group="VEH_RADAR" param="CarrotRadarCutInSensitivity" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# 당근레이더 컷인 민감도(3)

**메뉴:** 차량·하드웨어 \> 레이더

---

<!-- CARROT:SETTING:BEGIN CarrotRadarCutInSensitivity -->
<a id="CarrotRadarCutInSensitivity"></a>

## 당근레이더 컷인 민감도(3)

`CarrotRadarCutInSensitivity`

당근레이더의 끼어들기 감도입니다. 0: 끼어들기 사용 안 함, 1: 둔감, 2: 약간 둔감, 3: 보통(현재 기준), 4: 민감, 5: 아주 민감. 코너레이더활성화 설정에는 영향을 주지 않습니다. 변경 후 현재 주행을 끝내고 차량을 재시동하거나 기기를 재부팅해야 적용됩니다.

<!-- CARROT:AUTO:BEGIN CarrotRadarCutInSensitivity -->
<!-- CARROT:AUTO:SOURCE facts="aa8cdb9c528fffe7bb28ae2b96f616cca2c7d5a42299c665f7eba27120d8ff62" semantic="99d0faf15de6b15a98d03e49cf730bcd9aa4d622802201b342999e3bf0d98ea3" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **종류:** 선택
- **기본값:** 보통 (`3`)
- **범위:** 사용 안 함 (`0`) ~ 아주 민감 (`5`)
- **변경 단위:** `1`
- **선택지:** `0` 사용 안 함, `1` 둔감, `2` 약간 둔감, `3` 보통, `4` 민감, `5` 아주 민감
- **메뉴:** 차량·하드웨어 \> 레이더
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END CarrotRadarCutInSensitivity -->

<!-- CARROT:MANUAL:BEGIN CarrotRadarCutInSensitivity -->
<!-- CARROT:REVIEW reviewed-for="" -->
<!-- CARROT:MANUAL:END CarrotRadarCutInSensitivity -->

<!-- CARROT:SETTING:END CarrotRadarCutInSensitivity -->

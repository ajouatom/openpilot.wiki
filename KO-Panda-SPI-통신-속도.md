<!-- CARROT:GENERATED schema="1" locale="ko" group="SYS_DEVICE" param="PandaSpiSpeed" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# Panda SPI 통신 속도

**메뉴:** 시스템 \> 기기 통신

---

<!-- CARROT:SETTING:BEGIN PandaSpiSpeed -->
<a id="PandaSpiSpeed"></a>

## Panda SPI 통신 속도

`PandaSpiSpeed`

기본은 50MHz입니다. Panda SPI NACK, 체크섬 오류 또는 통신 끊김이 반복되는 일부 기기에서만 40→30→25MHz 순서로 낮춰 확인하세요. 변경 후 기기를 재부팅해야 적용됩니다.

<!-- CARROT:AUTO:BEGIN PandaSpiSpeed -->
<!-- CARROT:AUTO:SOURCE facts="183d8cb2076ff9470910c5813495652c8393834fb4ae9901d4ae46c0f15f2341" semantic="84f1f0770af41abc2e80509a154be32f81e4b75c8b205e7103e25506c382926e" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **종류:** 선택
- **기본값:** 50 MHz (기본) (`0`)
- **범위:** 50 MHz (기본) (`0`) ~ 25 MHz (안정성 우선) (`3`)
- **변경 단위:** `1`
- **선택지:** `0` 50 MHz (기본), `1` 40 MHz, `2` 30 MHz, `3` 25 MHz (안정성 우선)
- **메뉴:** 시스템 \> 기기 통신
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END PandaSpiSpeed -->

<!-- CARROT:MANUAL:BEGIN PandaSpiSpeed -->
<!-- CARROT:REVIEW reviewed-for="" -->
<!-- CARROT:MANUAL:END PandaSpiSpeed -->

<!-- CARROT:SETTING:END PandaSpiSpeed -->

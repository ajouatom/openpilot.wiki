<!-- CARROT:GENERATED schema="1" locale="zh" group="STEER_FEEL" param="SteerOverrideRecoverySec" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# Steer Override Recovery Time(0)

**菜单:** 驾驶控制 \> 转向 \> 转向手感

---

<!-- CARROT:SETTING:BEGIN SteerOverrideRecoverySec -->
<a id="SteerOverrideRecoverySec"></a>

## Steer Override Recovery Time(0)

`SteerOverrideRecoverySec`

Time for steering torque to recover fully after driver override. 0 uses automatic recovery based on road confidence; set 50 for a fixed 0.50-second recovery.

<!-- CARROT:AUTO:BEGIN SteerOverrideRecoverySec -->
<!-- CARROT:AUTO:SOURCE facts="b9f5369ed64b5b32e7c833dddff7bb4af4f52c7c07396053b358e53425b226fa" semantic="550b2348b3ad6b475bf8fe844de20cff1b5a3256aa43c6b830204e72dd743199" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **类型:** 数值
- **默认值:** `0`
- **范围:** `0` ~ `300`
- **步长:** `5`
- **菜单:** 驾驶控制 \> 转向 \> 转向手感
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END SteerOverrideRecoverySec -->

<!-- CARROT:MANUAL:BEGIN SteerOverrideRecoverySec -->
<!-- CARROT:REVIEW reviewed-for="" -->
<!-- CARROT:MANUAL:END SteerOverrideRecoverySec -->

<!-- CARROT:SETTING:END SteerOverrideRecoverySec -->

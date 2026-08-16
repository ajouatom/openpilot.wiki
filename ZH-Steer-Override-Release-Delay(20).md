<!-- CARROT:GENERATED schema="1" locale="zh" group="STEER_FEEL" param="SteerOverrideReleaseSec" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# Steer Override Release Delay(20)

**菜单:** 驾驶控制 \> 转向 \> 转向手感

---

<!-- CARROT:SETTING:BEGIN SteerOverrideReleaseSec -->
<a id="SteerOverrideReleaseSec"></a>

## Steer Override Release Delay(20)

`SteerOverrideReleaseSec`

Delay before starting steering torque recovery after releasing the wheel (unit: 0.01s, 20 = 0.20s). Lower values start recovery immediately.

<!-- CARROT:AUTO:BEGIN SteerOverrideReleaseSec -->
<!-- CARROT:AUTO:SOURCE facts="e02e7129b90232432cd53aa3faf1656e1ee5db5b79d7259c43efd92a5bc074dd" semantic="2b4d718c5872d628f9401dffd42df4909e99526426791fc16b4d3e4ebf438ab7" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **类型:** 数值
- **默认值:** `20`
- **范围:** `0` ~ `100`
- **步长:** `1`
- **菜单:** 驾驶控制 \> 转向 \> 转向手感
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END SteerOverrideReleaseSec -->

<!-- CARROT:MANUAL:BEGIN SteerOverrideReleaseSec -->
<!-- CARROT:REVIEW reviewed-for="" -->
<!-- CARROT:MANUAL:END SteerOverrideReleaseSec -->

<!-- CARROT:SETTING:END SteerOverrideReleaseSec -->

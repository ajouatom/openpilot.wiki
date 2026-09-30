<!-- CARROT:GENERATED schema="1" locale="zh" group="STEER_FEEL" param="SteerHandoverMode" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# 转向恢复模式（测试）

**菜单:** 驾驶控制 \> 转向 \> 转向手感

---

<!-- CARROT:SETTING:BEGIN SteerHandoverMode -->
<a id="SteerHandoverMode"></a>

## 转向恢复模式（测试）

`SteerHandoverMode`

选择驾驶员介入后的转向恢复方式。 0 · 原有方式（默认） 1 · 转角误差与驾驶员施力趋于收敛时有限恢复 2 · 施力骤降后，误差小时快速恢复，误差大时缓慢恢复 3 · 结合1和2 驾驶员再次明显施力时快速让出控制，目标转角保持不变。 仅适用于现代、起亚、捷尼赛思转角控制车辆，约0.5秒内应用更改。 实车转向感受尚未验证。请停车设置，并在受控环境中测试。

<!-- CARROT:AUTO:BEGIN SteerHandoverMode -->
<!-- CARROT:AUTO:SOURCE facts="1e1dc20b354e5bb2e0dc870dc9c3f430abbc606e6e242bb1fc86ed16ef3307a0" semantic="0d1c575b6bc61834a13dfde8989c6c13b44c21d04c794d23fb38cb5dce700f2c" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **类型:** 分段选择
- **默认值:** 0：原有方式 (`0`)
- **范围:** 0：原有方式 (`0`) ~ 3：组合1+2 (`3`)
- **步长:** `1`
- **选项:** `0` 0：原有方式, `1` 1：收敛恢复, `2` 2：骤降快速恢复, `3` 3：组合1+2
- **菜单:** 驾驶控制 \> 转向 \> 转向手感
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END SteerHandoverMode -->

<!-- CARROT:MANUAL:BEGIN SteerHandoverMode -->
<!-- CARROT:REVIEW reviewed-for="" -->
<!-- CARROT:MANUAL:END SteerHandoverMode -->

<!-- CARROT:SETTING:END SteerHandoverMode -->

<!-- CARROT:GENERATED schema="1" locale="zh" group="STEER_FEEL" param="SteerHandoverMode" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# 转向恢复模式（测试）

**菜单:** 驾驶控制 \> 转向 \> 转向手感

---

<!-- CARROT:SETTING:BEGIN SteerHandoverMode -->
<a id="SteerHandoverMode"></a>

## 转向恢复模式（测试）

`SteerHandoverMode`

仅适用于现代、起亚、捷尼赛思转角控制车辆。0：原有方式（默认）；1：根据转角误差及驾驶员施力的大小和收敛趋势有限恢复；2：检测施力快速下降后开始有限恢复，确认低施力后按转角误差恢复扭矩上限，误差越小恢复越快；3：结合1和2。1容许小幅误差波动，收敛不明确时暂停增加或缓慢降低。2不会仅因误差大而阻止恢复，也不改变目标转角。驾驶员再次明显施力时快速让出控制；3优先使用骤降恢复，不叠加增量。施力趋势不能确认手部接触解除或交接意图。约每0.5秒应用更改并清除实验历史。实车转向感受尚未验证；请停车设置，仅在受控测试环境比较。

<!-- CARROT:AUTO:BEGIN SteerHandoverMode -->
<!-- CARROT:AUTO:SOURCE facts="b35151caddc0e85e5e2b7d75ca09288a8e6732bca1b1a67cd7cca2cb5016887e" semantic="4ac7a32dc104bbeb915ecbb955f39b3fe889188852918bdb82a025bf53ea9cd9" review="needs_review" -->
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

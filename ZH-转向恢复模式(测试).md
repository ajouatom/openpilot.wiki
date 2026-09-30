<!-- CARROT:GENERATED schema="1" locale="zh" group="STEER_FEEL" param="SteerHandoverMode" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# 转向恢复模式（测试）

**菜单:** 驾驶控制 \> 转向 \> 转向手感

---

<!-- CARROT:SETTING:BEGIN SteerHandoverMode -->
<a id="SteerHandoverMode"></a>

## 转向恢复模式（测试）

`SteerHandoverMode`

仅适用于现代、起亚、捷尼赛思转角控制车辆。0：原有方式（默认）；1：根据转角误差及驾驶员施力趋势有限恢复；2：确认施力骤降后快速恢复；3：结合1和2。3在确认骤降后优先使用2，不叠加增量。1在施力增强时降低上限，遇反向或增强施力、误差扩大、无响应时撤回额外恢复。2要求低施力持续片刻且转角误差小，不会瞬间恢复最大控制。本功能不能检测手部接触解除或确认交接意图。约每0.5秒应用更改并清除实验历史。实车转向感受尚未验证；请停车设置，仅在受控测试环境比较。

<!-- CARROT:AUTO:BEGIN SteerHandoverMode -->
<!-- CARROT:AUTO:SOURCE facts="378802032e11be38193cf031ada1dc912a4c00dcf4b202ae5f250bba9128cd0e" semantic="e240177f3742048a45b0e9010cb5bdb3532a98bd022bbc06ebe629a724632b63" review="needs_review" -->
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

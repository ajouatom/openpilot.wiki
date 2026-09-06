<!-- CARROT:GENERATED schema="1" locale="zh" group="CRUISE_STOPGO" param="StoppingAccel" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# 停止起步加速度 x0.01(-50)

**菜单:** 驾驶控制 \> 巡航与车距 \> 停车与再起步

---

<!-- CARROT:SETTING:BEGIN StoppingAccel -->
<a id="StoppingAccel"></a>

## 停止起步加速度 x0.01(-50)

`StoppingAccel`

调整停止加速度。现代、起亚和捷尼赛思在启动后初始化车辆控制时自动将0改为-50。其他品牌设为0时使用传统方式。

<!-- CARROT:AUTO:BEGIN StoppingAccel -->
<!-- CARROT:AUTO:SOURCE facts="e5953cc5b9b6f0ad2954cf088070e31b5259fd09ff5ab50a6f093ffb51e07a3d" semantic="cc8decc89cac890e01e467b790c42648ab424f6bf9f6bcb2037bdf3cb6eb835e" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **类型:** 数值
- **默认值:** `-50`
- **范围:** `-100` ~ `0`
- **步长:** `10`
- **菜单:** 驾驶控制 \> 巡航与车距 \> 停车与再起步
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END StoppingAccel -->

<!-- CARROT:MANUAL:BEGIN StoppingAccel -->
<!-- CARROT:REVIEW reviewed-for="" -->
<!-- CARROT:MANUAL:END StoppingAccel -->

<!-- CARROT:SETTING:END StoppingAccel -->

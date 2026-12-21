<!-- CARROT:GENERATED schema="1" locale="zh" group="ATC_GENERAL" param="AutoTurnControl" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# ATC: 自动转向控制

**菜单:** ATC · 自动转向 \> 通用 ATC

---

<!-- CARROT:SETTING:BEGIN AutoTurnControl -->
<a id="AutoTurnControl"></a>

## ATC: 自动转向控制

`AutoTurnControl`

0: 关闭 1: 变道和转弯 2: 变道、转弯和控速 3: 仅控速

<!-- CARROT:AUTO:BEGIN AutoTurnControl -->
<!-- CARROT:AUTO:SOURCE facts="6137214655232451237206275c9c3311b8de1f6a6ee585f0dcb84df79c2e83d4" semantic="efa6027fb90bc05e57e67185ddf79ecacbeedbe08cc10a129176f3ed8e3f31b0" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **类型:** 分段选择
- **默认值:** `0`
- **范围:** `0` ~ `3`
- **步长:** `1`
- **菜单:** ATC · 自动转向 \> 通用 ATC
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END AutoTurnControl -->

<!-- CARROT:MANUAL:BEGIN AutoTurnControl -->
<!-- CARROT:REVIEW reviewed-for="efa6027fb90bc05e57e67185ddf79ecacbeedbe08cc10a129176f3ed8e3f31b0" reviewed-at="2026-12-21T15:30:47+09:00" -->
<!-- CARROT:SECTION:BEGIN BEHAVIOR -->
### 行为

0关闭ATC，1控制变道和转弯，2同时控制速度，3仅控制速度。右转距离附加功能在模式1或2下于设定距离内请求右转向灯。

ATC 可以同时使用 Mapbox 路线和转向指引，以及 Waze 限速和测速提醒。连接 Carrot 导航后，其速度和路线指引优先，即使路线为空也不会混用 Mapbox 路线。Mapbox 指引失效时会清除相应的 ATC 转向指引，同时保留 Waze 速度信息。

右侧 ATC 变道等待期间会持续重新检查白色或蓝色的普通虚线，以及变道一侧为虚线的复合标线、可用空间、周围车辆和 BSD。在车道类型、车辆、导航及雷达输入有效且条件保持约 0.2 秒时，`LaneChangeNeedTorque=0` 可无需驾驶员转向力矩开始变道。黄虚线变为白虚线或障碍消失后也会重新判断。连续变道必须先确认上一条车道边界已经通过且变道结束，然后重新检查条件；未确认越线时不自动继续变道。

变道语音在 ATC 实际开始变道时播放一次，而不是在导航准备阶段结束时播放；后续每次变道开始时也会提示。导航倒计时会等待这句话播放完一次，紧急警告等车辆提示仍可立即打断。 即使导航指引方向相同，驾驶员通过普通转向灯发起变道时也不会播放此语音。

ATC 自动变道时，如果检测到驾驶员反向转动方向盘，系统会同时取消变道和自动转向灯请求。车辆转向灯可能会短暂继续闪烁。

明确的左转或右转指引进入 40 米范围时，尚未开始的自动变道会等待转弯条件。已经开始的变道和驾驶员的拨杆请求仍按原有方式处理。分岔口指引不受影响。
<!-- CARROT:SECTION:END BEHAVIOR -->

<!-- CARROT:SECTION:BEGIN USAGE -->
### 使用

在ATC详细设置中选择右转前自动变道距离。增大距离会更早检查条件，减小距离则靠近转弯后检查。
<!-- CARROT:SECTION:END USAGE -->

<!-- CARROT:SECTION:BEGIN REFERENCE -->
### 参考

重启时旧模式4转换为模式1。没有单独距离设置时使用250米，已明确设置的值予以保留。
<!-- CARROT:SECTION:END REFERENCE -->

<!-- CARROT:MANUAL:END AutoTurnControl -->

<!-- CARROT:SETTING:END AutoTurnControl -->

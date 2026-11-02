<!-- CARROT:GENERATED schema="1" locale="zh" group="STEER_LANECHANGE" param="AutoBlinkerControl" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# 自动转向灯

**菜单:** 驾驶控制 \> 转向 \> 变道 (自动转向)

---

<!-- CARROT:SETTING:BEGIN AutoBlinkerControl -->
<a id="AutoBlinkerControl"></a>

## 自动转向灯

`AutoBlinkerControl`

0：关闭（保留蓝牙轻触）。1：低于5km/h蓝牙保持至转弯结束，从ATC audioTurn提示开始保持，路口停车时不熄灭，实际转弯后方向盘回正时解除。2：另含实际开始的ATC变道，等待时不亮。同方向取消保持，反方向切换。原车拨杆优先。需要支持的Jetson USB-CAN/B1车辆。 ATC在确认发送完成但未亮灯时最多重试一次。有效TBT坐标与车辆GPS确认直行通过后自动取消；位置不可靠时不使用该位置取消判断。 TBT按audioTurn距离及行驶距离跟踪至转弯点后30米。确认对应方向转角超过30度且车身方向变化至少20度后，车速至少1km/h时方向盘回到±30度以内立即结束保持。进入转弯前的信号灯停车仍保持。新的下一转弯提示在当前转弯结束后接续；驾驶员反向扭矩、转角及实际方向回转同时确认时取消。不能保证原车灯立即熄灭。

<!-- CARROT:AUTO:BEGIN AutoBlinkerControl -->
<!-- CARROT:AUTO:SOURCE facts="24bd3df422d9d7491549acebc32d694621c0a4e714b9c9b36cdf44886ecab753" semantic="480ec37316b79acfbb759d2acb82d210bdfb7793769b866f678790c39d9c2ddd" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **类型:** 分段选择
- **默认值:** `0`
- **范围:** `0` ~ `2`
- **步长:** `1`
- **菜单:** 驾驶控制 \> 转向 \> 变道 (自动转向)
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END AutoBlinkerControl -->

<!-- CARROT:MANUAL:BEGIN AutoBlinkerControl -->
<!-- CARROT:REVIEW reviewed-for="480ec37316b79acfbb759d2acb82d210bdfb7793769b866f678790c39d9c2ddd" reviewed-at="2026-11-02T13:17:25.957485+00:00" -->
<!-- CARROT:SECTION:BEGIN BEHAVIOR -->
### 行为

在支持的车辆上管理BT及ATC实际转向灯请求与保持。保留原有模式含义，模型显示通过独立选项选择。

TBT按audioTurn距离及行驶距离跟踪至转弯点后30米。确认对应方向转角超过30度且车身方向变化至少20度后，车速至少1km/h时方向盘回到±30度以内立即结束保持。进入转弯前的信号灯停车仍保持。新的下一转弯提示在当前转弯结束后接续；驾驶员反向扭矩、转角及实际方向回转同时确认时取消。不能保证原车灯立即熄灭。
<!-- CARROT:SECTION:END BEHAVIOR -->
<!-- CARROT:MANUAL:END AutoBlinkerControl -->

<!-- CARROT:SETTING:END AutoBlinkerControl -->

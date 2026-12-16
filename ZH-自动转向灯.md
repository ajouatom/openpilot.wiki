<!-- CARROT:GENERATED schema="1" locale="zh" group="INDICATOR_AUTO" param="AutoBlinkerControl" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# 自动转向灯

**菜单:** 车辆与硬件 \> 转向灯控制 \> 自动点亮

---

<!-- CARROT:SETTING:BEGIN AutoBlinkerControl -->
<a id="AutoBlinkerControl"></a>

## 自动转向灯

`AutoBlinkerControl`

0: 关闭（保留蓝牙一键操作） 1: 低速蓝牙或 ATC 转弯时保持亮灯至转弯结束 2: 模式 1 加 ATC 变道亮灯 需支持的设备。拨杆优先。CANCEL 中止自动请求。

<!-- CARROT:AUTO:BEGIN AutoBlinkerControl -->
<!-- CARROT:AUTO:SOURCE facts="81cd1df573c2a71e23165b8e660696e4ff2f315cbe9cfd7093124b13c8e8febc" semantic="fb5870fc72c510c38b1463d92dfd928fba6075a1d53de05fb4047f997df271dd" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **类型:** 分段选择
- **默认值:** `0`
- **范围:** `0` ~ `2`
- **步长:** `1`
- **菜单:** 车辆与硬件 \> 转向灯控制 \> 自动点亮
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END AutoBlinkerControl -->

<!-- CARROT:MANUAL:BEGIN AutoBlinkerControl -->
<!-- CARROT:REVIEW reviewed-for="e0ecb85fea532699add33a42e471543aa382c66610e9e449e5e3a74c0de08b3e" reviewed-at="2026-11-29T08:09:01.651333+00:00" -->
<!-- CARROT:SECTION:BEGIN BEHAVIOR -->
### 行为

在支持的车辆上管理BT和ATC实际转向灯请求及保持。

确认进入转弯后，行驶中方向盘回到±20度以内即正常结束，也使用转弯点后的行驶距离判断结束。对应方向转角达到30度后，驾驶员反向施力使转角越过零点进入反方向时取消。

已确认发送及亮灯的TBT保持可在接收端driver_override状态下继续至转弯结束。缺少首次发送确认时无法启用保持。新的下一转弯提示在当前转弯结束后接续。

按巡航 CANCEL 会停止自动转向灯请求并解除自动保持。泊车转动方向盘不会重新触发；用 SET/RES 或 +/− 解除巡航取消状态后，新动作才可触发。原车拨杆和蓝牙转向灯按钮仍可手动使用。

开启CanfdBlinkerKick后暂停USB2CAN和BT2CAN转向灯输出。自动控制设置保留, 关闭Kick并满足连接和输出权条件后可恢复外部输出。
支持的Panda/SPAS输出使用此共用设置判断点亮、保持和结束。在车辆与硬件 > 转向灯控制选择输出。Panda/SPAS确认真实拨杆操作后结束自动保持。

不按车型名称限制；USB、BLE及Panda/SPAS在确认协议及新鲜接收后使用共同判断。仅地址相同不足以兼容，保留CANCEL、速度、车道及驾驶员优先条件。
<!-- CARROT:SECTION:END BEHAVIOR -->
<!-- CARROT:MANUAL:END AutoBlinkerControl -->

<!-- CARROT:SETTING:END AutoBlinkerControl -->

<!-- CARROT:GENERATED schema="1" locale="zh" group="INDICATOR_OUTPUT" param="CanfdBlinkerKick" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# Panda/SPAS 转向灯输出

**菜单:** 车辆与硬件 \> 转向灯控制 \> 输出设备

---

<!-- CARROT:SETTING:BEGIN CanfdBlinkerKick -->
<a id="CanfdBlinkerKick"></a>

## Panda/SPAS 转向灯输出

`CanfdBlinkerKick`

通过Panda使用车辆SPAS报文发送共用转向灯请求。默认关闭。支持ECAN上确认SPAS 0x165（24字节）、0x16A（32字节）及拨杆0x3C1或0x417（均为8字节）的摄像头SCC CAN-FD配置，不按车型名称限制。 自动点亮使用自动转向灯、手动变道转向灯、手动转弯转向灯及模型观察设置，与USB2CAN和BT2CAN共用启动、保持和结束判断。自动转向灯0关闭自动请求，保留蓝牙按钮的单次请求。 开启在下次OnRoad启动生效，关闭立即生效，需要更新后的Panda固件。开启会停止USB2CAN和BT2CAN输出，等待旧请求到期及独占输出权，。旧SPAS输出及驻车试验已删除。仅选择旧输出时，不会自动切换至新输出或USB2CAN/BT2CAN。在支持的车辆上手动开启此输出并重启后清除旧选择。 真实拨杆优先并终止自动输出。自动灯光反馈与转向请求隔离。共用请求结束后停止SPAS输出并恢复ECU默认会话，剩余闪烁时间取决于车辆。 保留已有输出和共用设置值。旧模型变道闪烁次数设置已移除，请使用共用设置。 手动变道和转弯正常提前完成时，Panda/SPAS从首次发送请求起至少保持2秒。实际拨杆操作、取消、输入或车道错误会立即结束请求。实际闪烁次数取决于车辆。 每次新请求前需确认10帧CRC正确且计数器连续的原车SPAS报文及新鲜中立拨杆；ECU暂停通信时仍需持续接收拨杆。仅CAN地址相同不代表兼容。 有效的蓝牙转向灯按钮单次请求，在同方向实际灯光点亮后进入原有变道判断。需车速至少30km/h、横向控制激活，并满足原有车道、盲区及转向确认条件。模型观察或手动转弯自动点灯不会变成变道请求；请求结束或遥控器断开后的剩余闪烁不会触发新的变道。 Panda/SPAS的蓝牙单次请求在正常输入下确认实际灯光亮灭3次后结束。由该请求启动的同方向变道从开始到收尾持续点灯，提前完成仍补足3次闪烁。拨杆操作、输入错误及遥控器断开优先；变道中横向控制解除、取消或反向转向会立即停止。灯光反馈缺失或固定时限4秒，变道状态持续时最长15秒。延长点灯不会产生新的变道请求。 Panda/SPAS也支持在嘉华日志中确认的ECAN 0x417（8字节）拨杆输入。启动时选择一种已检测到的协议，两者同时存在时优先0x3C1。所选输入必须校验正确、接收及时且先确认中立状态，不把0x413灯光状态当作驾驶员输入。更新后需重启，实际点灯需在车辆上确认。

<!-- CARROT:AUTO:BEGIN CanfdBlinkerKick -->
<!-- CARROT:AUTO:SOURCE facts="3fd01fa2a78d73bad407917eb80c046745b094d59b963cfeefee70a658171e4a" semantic="6fbcc4c38b9d02fecb3b6e2c15ebb78283907e078f3e6950febbcd4d281baaa6" review="current" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **类型:** 开关
- **默认值:** `0`
- **范围:** `0` ~ `1`
- **菜单:** 车辆与硬件 \> 转向灯控制 \> 输出设备
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END CanfdBlinkerKick -->

<!-- CARROT:MANUAL:BEGIN CanfdBlinkerKick -->
<!-- CARROT:REVIEW reviewed-for="6fbcc4c38b9d02fecb3b6e2c15ebb78283907e078f3e6950febbcd4d281baaa6" reviewed-at="2026-12-11T10:59:30.144540+00:00" -->
<!-- CARROT:SECTION:BEGIN BEHAVIOR -->
### 行为

在已确认SPAS及拨杆协议的摄像头SCC CAN-FD配置上，通过Panda/SPAS发送共用转向灯请求。自动点亮、手动变道、手动转弯和模型观察使用已有共用设置，并共用保持及结束判断。

Panda/SPAS手动变道和转弯在正常提前完成时，从首次发送请求起至少保持2秒。发送准备期间，正常完成最多可从观察开始延迟2秒。拨杆操作、取消、关闭功能、对侧灯亮起以及输入或车道错误会立即结束请求。实际闪烁次数需要在车辆上确认。

不按车型名称限制；USB、BLE及Panda/SPAS在确认协议及新鲜接收后使用共同判断。仅地址相同不足以兼容，保留CANCEL、速度、车道及驾驶员优先条件。 需要ECAN 0x165（24字节）、0x16A（32字节）及拨杆0x3C1或0x417（均为8字节）。每次新请求前确认10帧CRC正确、计数连续的原车SPAS及新鲜中立拨杆；ECU暂停时仍需接收拨杆。
有效的蓝牙转向灯按钮单次请求，在同方向实际灯光点亮后进入原有变道判断。需车速至少30km/h、横向控制激活，并满足原有车道、盲区及转向确认条件。模型观察或手动转弯自动点灯不会变成变道请求；请求结束或遥控器断开后的剩余闪烁不会触发新的变道。

Panda/SPAS的蓝牙单次请求在正常输入下确认实际灯光亮灭3次后结束。由该请求启动的同方向变道从开始到收尾持续点灯，提前完成仍补足3次闪烁。拨杆操作、输入错误及遥控器断开优先；变道中横向控制解除、取消或反向转向会立即停止。灯光反馈缺失或固定时限4秒，变道状态持续时最长15秒。延长点灯不会产生新的变道请求。

Panda/SPAS也支持在嘉华日志中确认的ECAN 0x417（8字节）拨杆输入。启动时选择一种已检测到的协议，两者同时存在时优先0x3C1。所选输入必须校验正确、接收及时且先确认中立状态，不把0x413灯光状态当作驾驶员输入。更新后需重启，实际点灯需在车辆上确认。

<!-- CARROT:SECTION:END BEHAVIOR -->

<!-- CARROT:SECTION:BEGIN USAGE -->
### 使用

选择自动转向灯及所需观察功能，下次OnRoad启动后生效。保留已有设置，模式0关闭自动点亮。独立的模型闪烁次数设置已移除。
旧SPAS输出及驻车试验菜单已删除。仅启用旧输出时，不会自动开启Panda/SPAS或切换至USB2CAN/BT2CAN。在支持的车辆上手动开启Panda/SPAS输出并重启后清除旧选择。现有Panda/SPAS输出及发送方式的值保持不变。
<!-- CARROT:SECTION:END USAGE -->

<!-- CARROT:SECTION:BEGIN REFERENCE -->
### 参考

需要更新后的Panda固件。开启后停止USB2CAN/BT2CAN输出，等待旧命令到期及独占输出权。确认真实拨杆操作后也结束TBT保持。请求结束后的实际剩余闪烁时间取决于车辆。
<!-- CARROT:SECTION:END REFERENCE -->

<!-- CARROT:MANUAL:END CanfdBlinkerKick -->

<!-- CARROT:SETTING:END CanfdBlinkerKick -->

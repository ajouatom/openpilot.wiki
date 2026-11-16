<!-- CARROT:GENERATED schema="1" locale="zh" group="INDICATOR_OUTPUT" param="CanfdBlinkerKick" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# Panda/SPAS 转向灯输出

**菜单:** 车辆与硬件 \> 转向灯控制 \> 输出设备

---

<!-- CARROT:SETTING:BEGIN CanfdBlinkerKick -->
<a id="CanfdBlinkerKick"></a>

## Panda/SPAS 转向灯输出

`CanfdBlinkerKick`

通过Panda使用车辆SPAS报文发送共用转向灯请求。默认关闭。支持摄像头SCC CAN-FD配置的IONIQ 5 PE、IONIQ 9和Grandeur GN7。 自动点亮使用自动转向灯、手动变道转向灯、手动转弯转向灯及模型观察设置，与USB2CAN和BT2CAN共用启动、保持和结束判断。自动转向灯0关闭自动请求，保留蓝牙按钮的单次请求。 开启在下次OnRoad启动生效，关闭立即生效，需要更新后的Panda固件。开启会停止USB2CAN和BT2CAN输出，等待旧请求到期及独占输出权，并在下次OnRoad关闭CanfdBlinkerControl。 真实拨杆优先并终止自动输出。自动灯光反馈与转向请求隔离。共用请求结束后停止SPAS输出并恢复ECU默认会话，剩余闪烁时间取决于车辆。 保留已有输出和共用设置值。旧模型变道闪烁次数设置已移除，请使用共用设置。

<!-- CARROT:AUTO:BEGIN CanfdBlinkerKick -->
<!-- CARROT:AUTO:SOURCE facts="cdfc6d02b89c036883ea2d6d024cc77eecea5e095e4a96bab0988caec6bacf13" semantic="ed7e95feae665e409cfd5c7a3f0063916a94420be1b03125d4272613290ecf20" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **类型:** 开关
- **默认值:** `0`
- **范围:** `0` ~ `1`
- **菜单:** 车辆与硬件 \> 转向灯控制 \> 输出设备
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END CanfdBlinkerKick -->

<!-- CARROT:MANUAL:BEGIN CanfdBlinkerKick -->
<!-- CARROT:REVIEW reviewed-for="c70ceaa518d79284ca71d10831390b0121cafb55162d59b5490e3b78a11a2ef5" reviewed-at="2026-11-16T08:40:00+09:00" -->
<!-- CARROT:SECTION:BEGIN BEHAVIOR -->
### 行为

在支持的摄像头SCC CAN-FD IONIQ 5 PE、IONIQ 9和Grandeur GN7上, 为手动越线和选定的模型变道点亮转向灯。开启后所有车型的USB2CAN、BT2CAN输出暂停, Kick等待独占输出权及外部指令到期。
<!-- CARROT:SECTION:END BEHAVIOR -->

<!-- CARROT:SECTION:BEGIN USAGE -->
### 使用

需更新Panda固件并开始新的上路会话。关闭立即生效。自动亮灯反馈在最后一次记录后至少隔离12秒，并等待两侧灯熄灭1秒。外部设备输出结束且Kick获得独占控制权后，确认有效的新物理拨杆操作即可在此期间立即进入正常变道判断，并停止Kick输出。车道、盲区、速度和转向确认条件仍然适用。拨杆数据缺失或过期时，此期间仅有灯光状态不能确认驾驶员请求。
<!-- CARROT:SECTION:END USAGE -->
<!-- CARROT:MANUAL:END CanfdBlinkerKick -->

<!-- CARROT:SETTING:END CanfdBlinkerKick -->

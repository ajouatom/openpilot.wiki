<!-- CARROT:GENERATED schema="1" locale="zh" group="VEH_CANFD" param="CanfdBlinkerKick" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# 变道自动转向灯

**菜单:** 车辆与硬件 \> CANFD·HDA

---

<!-- CARROT:SETTING:BEGIN CanfdBlinkerKick -->
<a id="CanfdBlinkerKick"></a>

## 变道自动转向灯

`CanfdBlinkerKick`

0: 关闭(默认), 1: 开启。 驾驶员未打转向灯用方向盘开始越过车道线时, 向该方向打开转向灯约1秒(约闪2次)。 - 适用: 仅限以摄像头 SCC(HyundaiCameraSCC 1~3) CAN-FD 方式使用的 IONIQ 5 PE、IONIQ 9、Grandeur GN7。原生发送需要上述配置。 - 判断: 按模型车道线。最近3秒内两侧车道线可见、车辆向一侧车道线靠近、且1秒内驾驶员向该侧施加转向扭矩时才点亮。D挡下与车速和是否接管无关。 - 不点亮: 2秒内该侧看到黄线、车道线外侧是路边、模型变道进行中、转向灯已亮。 - 方式: 请求泊车ECU(0x7B1)暂停, 通过SPAS2(0x16A)发送转向灯指令后恢复ECU默认会话。发送方式按「变道自动转向灯发送方式」。 - 生效: 开启从下次上路启动生效, 关闭在行驶中也立即生效。需要允许这些报文的新版 panda 固件。 - 与「CAN-FD SPAS 转向灯」(CanfdBlinkerControl)使用同一报文。开启本设置时, 下次上路启动会关闭该设置。 - 遥控器、导航等模型变道也要点亮时, 请设置「模型变道转向灯」。 开启本设置后, 所有车型的USB2CAN和BT2CAN转向灯输出立即暂停。Kick等待独占输出权及外部剩余指令到期, 并在模型确认灯光反馈隔离后发送。手动越线同样隔离同侧拨杆识别至少12秒。

<!-- CARROT:AUTO:BEGIN CanfdBlinkerKick -->
<!-- CARROT:AUTO:SOURCE facts="5207c80f9775d53b51a3bdb9f8429ea740ba613ea462a010eb5b1001d403844d" semantic="307970df68930f5f2ba50c01f7ef2e39c48f2bc01b3105cd7a777585d8854671" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **类型:** 开关
- **默认值:** `0`
- **范围:** `0` ~ `1`
- **菜单:** 车辆与硬件 \> CANFD·HDA
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END CanfdBlinkerKick -->

<!-- CARROT:MANUAL:BEGIN CanfdBlinkerKick -->
<!-- CARROT:REVIEW reviewed-for="307970df68930f5f2ba50c01f7ef2e39c48f2bc01b3105cd7a777585d8854671" reviewed-at="2026-11-16T08:00:00+09:00" -->
<!-- CARROT:SECTION:BEGIN BEHAVIOR -->
### 行为

在支持的摄像头SCC CAN-FD IONIQ 5 PE、IONIQ 9和Grandeur GN7上, 为手动越线和选定的模型变道点亮转向灯。开启后所有车型的USB2CAN、BT2CAN输出暂停, Kick等待独占输出权及外部指令到期。
<!-- CARROT:SECTION:END BEHAVIOR -->

<!-- CARROT:SECTION:BEGIN USAGE -->
### 使用

需更新Panda固件并开始新的上路会话。关闭立即生效。发送前确认灯光反馈隔离, 同侧拨杆识别隔离至少12秒, 之后等待两侧灯熄灭1秒。
<!-- CARROT:SECTION:END USAGE -->
<!-- CARROT:MANUAL:END CanfdBlinkerKick -->

<!-- CARROT:SETTING:END CanfdBlinkerKick -->

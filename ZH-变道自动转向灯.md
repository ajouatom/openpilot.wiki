<!-- CARROT:GENERATED schema="1" locale="zh" group="VEH_CANFD" param="CanfdBlinkerKick" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# 变道自动转向灯

**菜单:** 车辆与硬件 \> CANFD·HDA

---

<!-- CARROT:SETTING:BEGIN CanfdBlinkerKick -->
<a id="CanfdBlinkerKick"></a>

## 变道自动转向灯

`CanfdBlinkerKick`

0: 关闭(默认), 1: 开启。 驾驶员未打转向灯用方向盘开始越过车道线时, 向该方向打开转向灯约1秒(约闪2次)。 - 适用: 仅限以摄像头 SCC(HyundaiCameraSCC 1~3) CAN-FD 方式使用的 IONIQ 5 PE、IONIQ 9、Grandeur GN7。原生发送需要上述配置。 - 判断: 按模型车道线。最近3秒内两侧车道线可见、车辆向一侧车道线靠近、且1秒内驾驶员向该侧施加转向扭矩时才点亮。D挡下与车速和是否接管无关。 - 不点亮: 2秒内该侧看到黄线、车道线外侧是路边、模型变道进行中、转向灯已亮。 - 方式: 请求泊车ECU(0x7B1)暂停, 通过SPAS2(0x16A)发送转向灯指令后恢复ECU默认会话。发送方式按「变道自动转向灯发送方式」。 - 生效: 开启从下次上路启动生效, 关闭在行驶中也立即生效。需要允许这些报文的新版 panda 固件。 - 与「CAN-FD SPAS 转向灯」(CanfdBlinkerControl)使用同一报文。开启本设置时, 下次上路启动会关闭该设置。 - 遥控器、导航等模型变道也要点亮时, 请设置「模型变道转向灯」。 开启本设置后, 所有车型的USB2CAN和BT2CAN转向灯输出立即暂停。Kick等待独占输出权及外部剩余指令到期, 自动灯光反馈在最后记录后至少隔离12秒, 并等待两侧灯连续熄灭1秒。Kick确认外部输出结束并独占输出权时, 经验证的新拨杆操作在此期间也立即进入正常变道判定。驾驶员操作会停止Kick输出, 并遵守车道、盲区、速度及转向确认条件。拨杆数据缺失或过期时, 在保护期间仅凭灯光不会推断驾驶员请求。

<!-- CARROT:AUTO:BEGIN CanfdBlinkerKick -->
<!-- CARROT:AUTO:SOURCE facts="3464445f57b9b402ab406cfd6fa294b944d3d18ba986de0d73c3610f9f760095" semantic="c70ceaa518d79284ca71d10831390b0121cafb55162d59b5490e3b78a11a2ef5" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **类型:** 开关
- **默认值:** `0`
- **范围:** `0` ~ `1`
- **菜单:** 车辆与硬件 \> CANFD·HDA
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

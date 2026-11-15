<!-- CARROT:GENERATED schema="1" locale="zh" group="VEH_CANFD" param="CanfdBlinkerKickModelMode" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# 模型变道转向灯

**菜单:** 车辆与硬件 \> CANFD·HDA

---

<!-- CARROT:SETTING:BEGIN CanfdBlinkerKickModelMode -->
<a id="CanfdBlinkerKickModelMode"></a>

## 模型变道转向灯

`CanfdBlinkerKickModelMode`

由遥控器、App、语音或导航发起的模型变道也打开该方向转向灯。需要开启「变道自动转向灯」(CanfdBlinkerKick), 使用相同的发送方式。适用车型与接线相同(IONIQ 5 PE、IONIQ 9、Grandeur GN7, 摄像头 SCC CAN-FD)。 0: 保持(默认)。变道期间保持, 车辆中心进入新车道达车道宽度60%时关闭(至少1秒, 最多10秒)。 1: 关闭。模型变道不点亮。 2/3/4: 3/5/7次。与原厂轻触设置相同, 即使变道先结束也会闪完。 - 驾驶员用方向盘越线时的闪烁与此设置无关, 保持1秒。 - 自动灯光反馈在最后记录后至少隔离12秒, 并等待两侧灯连续熄灭1秒。Kick确认外部输出结束并独占输出权时, 经验证的新拨杆操作在此期间也立即进入正常变道判定。驾驶员操作会停止Kick输出, 并遵守车道、盲区、速度及转向确认条件。拨杆数据缺失或过期时, 在保护期间仅凭灯光不会推断驾驶员请求。 - 驾驶员自己打灯发起的变道、巡航CANCEL期间、开始时转向灯已亮时不点亮。变道取消时立即停止。

<!-- CARROT:AUTO:BEGIN CanfdBlinkerKickModelMode -->
<!-- CARROT:AUTO:SOURCE facts="8d36bd1e1fac3fecb25a636500d620767ad4ab28ae5cee7272696d7eb5c1c39d" semantic="b02b0ff91272180088cdde30f5960dea6b61b5650f6266f80020dd1250448f3a" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **类型:** 选择
- **默认值:** 保持（默认） (`0`)
- **范围:** 保持（默认） (`0`) ~ 7次 (`4`)
- **步长:** `1`
- **选项:** `0` 保持（默认）, `1` 关闭, `2` 3次, `3` 5次, `4` 7次
- **菜单:** 车辆与硬件 \> CANFD·HDA
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END CanfdBlinkerKickModelMode -->

<!-- CARROT:MANUAL:BEGIN CanfdBlinkerKickModelMode -->
<!-- CARROT:REVIEW reviewed-for="b02b0ff91272180088cdde30f5960dea6b61b5650f6266f80020dd1250448f3a" reviewed-at="2026-11-16T08:40:00+09:00" -->
<!-- CARROT:SECTION:BEGIN BEHAVIOR -->
### 行为

保持模式在模型变道期间亮灯, 车辆中心进入新车道宽度的60%时结束。关闭模式禁用模型变道输出。3、5、7次按每次0.7秒计算输出时长。
<!-- CARROT:SECTION:END BEHAVIOR -->

<!-- CARROT:SECTION:BEGIN USAGE -->
### 使用

需要开启变道自动转向灯。变道取消时结束输出，手动越线输出约1秒。外部设备输出结束且Kick获得独占控制权后，确认有效的新物理拨杆操作即可在自动灯光反馈隔离期间进入正常变道判断，并停止Kick输出。拨杆数据缺失或过期时保持该隔离。
<!-- CARROT:SECTION:END USAGE -->
<!-- CARROT:MANUAL:END CanfdBlinkerKickModelMode -->

<!-- CARROT:SETTING:END CanfdBlinkerKickModelMode -->

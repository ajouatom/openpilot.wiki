<!-- CARROT:GENERATED schema="1" locale="zh" group="VEH_CANFD" param="CanfdBlinkerKickModelMode" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# 模型变道转向灯

**菜单:** 车辆与硬件 \> CANFD·HDA

---

<!-- CARROT:SETTING:BEGIN CanfdBlinkerKickModelMode -->
<a id="CanfdBlinkerKickModelMode"></a>

## 模型变道转向灯

`CanfdBlinkerKickModelMode`

由遥控器、App、语音或导航发起的模型变道也打开该方向转向灯。需要开启「变道自动转向灯」(CanfdBlinkerKick), 使用相同的发送方式。适用车型与接线相同(IONIQ 5 PE、IONIQ 9、Grandeur GN7, 摄像头 SCC CAN-FD)。 0: 保持(默认)。变道期间保持, 车辆中心进入新车道达车道宽度60%时关闭(至少1秒, 最多10秒)。 1: 关闭。模型变道不点亮。 2/3/4: 3/5/7次。与原厂轻触设置相同, 即使变道先结束也会闪完。 - 驾驶员用方向盘越线时的闪烁与此设置无关, 保持1秒。 - 为防止我们点亮的转向灯被误读为驾驶员转向灯, 此类变道开始后至少12秒(之后直到两侧转向灯熄灭1秒以上)忽略同侧拨杆: 期间同侧拨杆变道、双击或转弯转向灯可能无效。 - 驾驶员自己打灯发起的变道、巡航CANCEL期间、开始时转向灯已亮时不点亮。变道取消时立即停止。

<!-- CARROT:AUTO:BEGIN CanfdBlinkerKickModelMode -->
<!-- CARROT:AUTO:SOURCE facts="ebd2e626a34e2a359d75eba68f366dafe468cc106a18fd5d1f65784c29fe5260" semantic="9416678354c5db90eff517ad3aee9d977422528c363324cd631fe783805396c5" review="needs_review" -->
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
<!-- CARROT:REVIEW reviewed-for="9416678354c5db90eff517ad3aee9d977422528c363324cd631fe783805396c5" reviewed-at="2026-11-16T08:00:00+09:00" -->
<!-- CARROT:SECTION:BEGIN BEHAVIOR -->
### 行为

保持模式在模型变道期间亮灯, 车辆中心进入新车道宽度的60%时结束。关闭模式禁用模型变道输出。3、5、7次按每次0.7秒计算输出时长。
<!-- CARROT:SECTION:END BEHAVIOR -->

<!-- CARROT:SECTION:BEGIN USAGE -->
### 使用

需要开启变道自动转向灯。变道取消时结束输出, 手动越线输出约1秒。
<!-- CARROT:SECTION:END USAGE -->
<!-- CARROT:MANUAL:END CanfdBlinkerKickModelMode -->

<!-- CARROT:SETTING:END CanfdBlinkerKickModelMode -->

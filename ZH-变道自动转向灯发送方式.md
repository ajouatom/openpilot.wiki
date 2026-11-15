<!-- CARROT:GENERATED schema="1" locale="zh" group="VEH_CANFD" param="CanfdBlinkerKickMode" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# 变道自动转向灯发送方式

**菜单:** 车辆与硬件 \> CANFD·HDA

---

<!-- CARROT:SETTING:BEGIN CanfdBlinkerKickMode -->
<a id="CanfdBlinkerKickMode"></a>

## 变道自动转向灯发送方式

`CanfdBlinkerKickMode`

「变道自动转向灯」发送转向灯指令的方式。默认1。 0: 仅在泊车ECU应答暂停请求且原厂SPAS帧停止后发送; 无应答则不点亮(IONIQ 5 PE 未应答)。 1: 搭载。ECU无应答时, panda把我们的SPAS帧紧跟在原厂SPAS帧之后发送, 同一ID不会同时起始, 避免冲突。ECU应答时与0相同。 - 适用车型与接线与「变道自动转向灯」相同。

<!-- CARROT:AUTO:BEGIN CanfdBlinkerKickMode -->
<!-- CARROT:AUTO:SOURCE facts="a093a482e091fb462929184b11cb3c5cc460fca50cd1fde3067d130f28c4e83b" semantic="86c469aee1255e5a221903e97dd43c6c84c5598caef63322ccc212f17d37daee" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **类型:** 开关
- **默认值:** `1`
- **范围:** `0` ~ `1`
- **菜单:** 车辆与硬件 \> CANFD·HDA
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END CanfdBlinkerKickMode -->

<!-- CARROT:MANUAL:BEGIN CanfdBlinkerKickMode -->
<!-- CARROT:REVIEW reviewed-for="86c469aee1255e5a221903e97dd43c6c84c5598caef63322ccc212f17d37daee" reviewed-at="2026-11-16T08:00:00+09:00" -->
<!-- CARROT:SECTION:BEGIN BEHAVIOR -->
### 行为

等待应答模式需要泊车ECU应答并停止原厂发送。后随发送模式在ECU不应答时, 由Panda收到新的原厂报文后立即发送指令。
<!-- CARROT:SECTION:END BEHAVIOR -->

<!-- CARROT:SECTION:BEGIN USAGE -->
### 使用

适用于已开启自动转向灯的支持车型。两种方式都检查与USB和BLE共享的独占输出权。
<!-- CARROT:SECTION:END USAGE -->
<!-- CARROT:MANUAL:END CanfdBlinkerKickMode -->

<!-- CARROT:SETTING:END CanfdBlinkerKickMode -->

<!-- CARROT:GENERATED schema="1" locale="zh" group="INDICATOR_OUTPUT" param="CanfdBlinkerKickMode" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# Panda/SPAS 发送方式

**菜单:** 车辆与硬件 \> 转向灯控制 \> 输出设备

---

<!-- CARROT:SETTING:BEGIN CanfdBlinkerKickMode -->
<a id="CanfdBlinkerKickMode"></a>

## Panda/SPAS 发送方式

`CanfdBlinkerKickMode`

0: 泊车 ECU 响应且原车停止发送后才发送 1: 无响应时紧跟原车信号发送

<!-- CARROT:AUTO:BEGIN CanfdBlinkerKickMode -->
<!-- CARROT:AUTO:SOURCE facts="9b1cb53b2c92e491c1dac8a673a19ce959c4e6c625971c2010705f164477139a" semantic="798abbe1b484f988c5769ebcdb00329905172c9143af4db1ef7f8f2f74440f01" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **类型:** 选择
- **默认值:** 允许搭载发送 (`1`)
- **范围:** 必须有ECU应答 (`0`) ~ 允许搭载发送 (`1`)
- **步长:** `1`
- **选项:** `0` 必须有ECU应答, `1` 允许搭载发送
- **菜单:** 车辆与硬件 \> 转向灯控制 \> 输出设备
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END CanfdBlinkerKickMode -->

<!-- CARROT:MANUAL:BEGIN CanfdBlinkerKickMode -->
<!-- CARROT:REVIEW reviewed-for="39b365938614d9898789f1946499b9ea5fc7dc95d148705e3075f0890fc617d6" reviewed-at="2026-12-05T02:00:46.804480+00:00" -->
<!-- CARROT:SECTION:BEGIN BEHAVIOR -->
### 行为

等待应答模式需要泊车ECU应答并停止原厂发送。后随发送模式在ECU不应答时, 由Panda收到新的原厂报文后立即发送指令。
模式1确认ECU无应答后，只要原厂SPAS接收与输出所有权持续正常，可从确认时刻起60秒内复用该结果，避免下一请求再次等待0.4秒。接收中断、新ECU应答、所有权丢失、设置变化或到期后重新确认。模式0仍须ECU应答，原厂帧同步与驾驶员取消条件不变。
<!-- CARROT:SECTION:END BEHAVIOR -->

<!-- CARROT:SECTION:BEGIN USAGE -->
### 使用

适用于已开启自动转向灯的支持车型。两种方式都检查与USB和BLE共享的独占输出权。
这是发送方式选择，而不是开关：必须有ECU应答为0，允许搭载发送为1。保留已有设置值。
<!-- CARROT:SECTION:END USAGE -->
<!-- CARROT:MANUAL:END CanfdBlinkerKickMode -->

<!-- CARROT:SETTING:END CanfdBlinkerKickMode -->

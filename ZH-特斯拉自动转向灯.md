<!-- CARROT:GENERATED schema="1" locale="zh" group="BASIC_START" param="TeslaAutoTurnSignals" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# 特斯拉自动转向灯

**菜单:** 驾驶控制 \> 启动·自动 \> 起步动作

---

<!-- CARROT:SETTING:BEGIN TeslaAutoTurnSignals -->
<a id="TeslaAutoTurnSignals"></a>

## 特斯拉自动转向灯

`TeslaAutoTurnSignals`

仅适用于车辆 CAN 总线及真实拨杆输入有效的 Model 3/Y，按现有 ATC 转弯、变道请求控制转向灯。驾驶员优先，不增加转向或起步权限。默认关闭，修改后需重启。未经封闭场地实车验证，不应用于公共道路。

<!-- CARROT:AUTO:BEGIN TeslaAutoTurnSignals -->
<!-- CARROT:AUTO:SOURCE facts="ac7212668b8602bb5901fe736d841e057d60fa994b068517d847389dfe5ea0d4" semantic="0912f991df949c07965f756aeb9ad220d8f0c74259752c5a26e626eca1a077c8" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **类型:** 开关
- **默认值:** `0`
- **范围:** `0` ~ `1`
- **菜单:** 驾驶控制 \> 启动·自动 \> 起步动作
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END TeslaAutoTurnSignals -->

<!-- CARROT:MANUAL:BEGIN TeslaAutoTurnSignals -->
<!-- CARROT:REVIEW reviewed-for="" -->

<!-- CARROT:SECTION:BEGIN BEHAVIOR -->
沿用现有动作请求灯光；转弯另需实际开始和稳定回正证据，不跟随转向欲望提前结束。每次重复须有新 idle 模板和 TX 回报；模板或灯反馈丢失时结束自动会话。未知来源或自动灯不作为驾驶员确认。拨杆、双闪或意外对侧灯优先，立即停止自动输出；清理取消延后至新鲜拨杆中立且双侧稳定真关闭，未确认取消则本次运行不再自动输出。
<!-- CARROT:SECTION:END BEHAVIOR -->

<!-- CARROT:SECTION:BEGIN USAGE -->
默认关闭，修改后需重启。要求受支持的 Model 3/Y、与自动巡航滚轮共用的 CAN1 拓展线检测（`0x3DF`）、有效且新鲜的真实拨杆输入及匹配的 Panda 固件。收到 CAN1 拨杆后优先使用该来源；输入陈旧或冲突时禁止自动输出。仍需独立的灯控模板及 UI/物理灯反馈；App 请求保持至既有动作完成。`blocked:*`、`waiting:*` 用于记录具体阻断原因，不是新增屏幕告警。不增加转向或起步权限。公共道路使用前必须在目标车辆的封闭场地验证左右灯、故障和人工接管；CAN 断线或设备断电时无法保证物理熄灯。
<!-- CARROT:SECTION:END USAGE -->

<!-- CARROT:SECTION:BEGIN REFERENCE -->
执行：`openpilot/selfdrive/car/tesla_turn_signals.py`。意图：`openpilot/selfdrive/controls/lib/desire_helper.py`。安全层：`opendbc_repo/opendbc/safety/safety/safety_tesla_turn_signals.h`。诊断与限制见 Tesla 用户指南。
<!-- CARROT:SECTION:END REFERENCE -->
<!-- CARROT:MANUAL:END TeslaAutoTurnSignals -->

<!-- CARROT:SETTING:END TeslaAutoTurnSignals -->

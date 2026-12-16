<!-- CARROT:GENERATED schema="1" locale="zh" group="ATC_GENERAL" param="AutoTurnControlRightLaneChange" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# 右转前自动变道距离(米)

**菜单:** ATC · 自动转向 \> 通用 ATC

---

<!-- CARROT:SETTING:BEGIN AutoTurnControlRightLaneChange -->
<a id="AutoTurnControlRightLaneChange"></a>

## 右转前自动变道距离(米)

`AutoTurnControlRightLaneChange`

0 米: 关闭 ATC 模式 1、2 下，在右转或右侧分岔前生效。 高速及快速路: 设定距离 其他或未知道路: 最多 500 米 开始时车速须达到 30 km/h 并满足安全条件才可变道。 转向灯按其设置工作。

<!-- CARROT:AUTO:BEGIN AutoTurnControlRightLaneChange -->
<!-- CARROT:AUTO:SOURCE facts="8606c6dc5030cee4c98e41f1bbdd386105359a989d987f5d92590c4c5a4cbafd" semantic="3a3551b1dd35fcad6ebc49edb3446726db8eb12dd9172625658da4c778654e50" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **类型:** 数值
- **默认值:** `0m`
- **范围:** `0m` ~ `2000m`
- **步长:** `50`
- **显示单位:** `m`
- **菜单:** ATC · 自动转向 \> 通用 ATC
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END AutoTurnControlRightLaneChange -->

<!-- CARROT:MANUAL:BEGIN AutoTurnControlRightLaneChange -->
<!-- CARROT:REVIEW reviewed-for="c7837f43c48a0b5200b4346241f2335323cffcce3eff5cbf9e02db29380b7032" reviewed-at="2026-11-22T05:36:23.284079+00:00" -->
<!-- CARROT:SECTION:BEGIN BEHAVIOR -->
### 运行方式

0米关闭附加功能。提高数值可在右转或右侧分岔前更远处开始检查条件。最新导航明确确认为高速公路或汽车专用道路时使用设定距离；普通道路、道路类型未知或信息过期时使用设定值与500米中的较小值。

车速至少10km/h时，检查右侧车道及道路边缘、有效BSD与当前及3秒后预计前方间距。低于30km/h开始的信号始终仅作显示。至少30km/h启动且通过条件检查的ATC请求，在原生Kick中也将实际灯光反馈交给既有变道判断。仅显示的信号和取消后的剩余闪烁不会启动自动转向。
<!-- CARROT:SECTION:END BEHAVIOR -->

<!-- CARROT:SECTION:BEGIN USAGE -->
### 使用

希望普通道路500米、高速公路2000米时，选择2000米。保留原有设置，因此400米设置在两类道路上仍为400米。原开启值在重启时转换为250米。
<!-- CARROT:SECTION:END USAGE -->

<!-- CARROT:SECTION:BEGIN REFERENCE -->
### 参考

不会仅凭车道数量判断高速公路。保留既有4秒开始等待；驾驶员干预或前方间距、BSD等条件不满足时取消等待，因此不保证最少闪烁次数。需要AutoBlinkerControl=2、LaneChangeNeedTorque=0，以及协议和实时接收已确认的USB2CAN、BLE或Panda/SPAS配置。

关闭公制后，网页显示、数字输入和+/−使用mi。输入按原有存储精度取整后重新显示；说明中的示例仍按其明确标出的单位理解，不迁移现有保存值或配置文件。
<!-- CARROT:SECTION:END REFERENCE -->
<!-- CARROT:MANUAL:END AutoTurnControlRightLaneChange -->

<!-- CARROT:SETTING:END AutoTurnControlRightLaneChange -->

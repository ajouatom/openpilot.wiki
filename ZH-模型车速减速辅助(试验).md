<!-- CARROT:GENERATED schema="1" locale="zh" group="SPEED_TRAFFIC" param="ModelVSignalDecel" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# 模型车速减速辅助（试验）

**菜单:** 驾驶控制 \> 速度与减速 \> 信号灯

---

<!-- CARROT:SETTING:BEGIN ModelVSignalDecel -->
<a id="ModelVSignalDecel"></a>

## 模型车速减速辅助（试验）

`ModelVSignalDecel`

弯道上同时检测到红灯且模型预测减速时，辅助减速最多 3 秒。 仅限封闭场地试用。需由 openpilot 控制加减速，并开启信号辅助模式 2 和红绿灯检测。 下次行驶仍保持开启，直到手动关闭。驶入公共道路前请关闭。 可能误减速，停车需自行制动。

<!-- CARROT:AUTO:BEGIN ModelVSignalDecel -->
<!-- CARROT:AUTO:SOURCE facts="328e6c88080db4f16f7dcc9d7b7e29d8bf6ea6fc37de260b78bb8d599a3e0f3c" semantic="519388e7216978d9002be93b7d283442f7d99c9fab0ff10c7c261e742c8cba9d" review="current" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **类型:** 开关
- **默认值:** `0`
- **范围:** `0` ~ `1`
- **菜单:** 驾驶控制 \> 速度与减速 \> 信号灯
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END ModelVSignalDecel -->

<!-- CARROT:MANUAL:BEGIN ModelVSignalDecel -->
<!-- CARROT:REVIEW reviewed-for="519388e7216978d9002be93b7d283442f7d99c9fab0ff10c7c261e742c8cba9d" reviewed-at="2026-12-18T04:25:24.700881+00:00" -->
<!-- CARROT:SECTION:BEGIN BEHAVIOR -->
### 运行方式

开启后，D 挡普通 ACC 行驶时，车速达到 25 km/h 且低于 82 km/h，前方红灯、弯道迹象与模型减速预测同时持续至少 0.5 秒，才会辅助减速。关闭后，原有信号辅助仍按原设置运行。
<!-- CARROT:SECTION:END BEHAVIOR -->

<!-- CARROT:SECTION:BEGIN USAGE -->
### 使用

所有由 openpilot 控制加减速的车型均可在封闭场地试用。仅使用原厂巡航或处于被动模式时不会生效。请选择信号辅助模式 2，并将红绿灯检测设为 1 或 2。

设置在行程结束或设备重启后仍会保留。系统无法自动识别封闭场地，驶入公共道路前请手动关闭。
<!-- CARROT:SECTION:END USAGE -->

<!-- CARROT:SECTION:BEGIN REFERENCE -->
### 参考

其他车道的红灯也可能触发减速，最多 3 秒后辅助结束，车辆可能再次加速。需要停车时请及时自行制动，不要等待辅助介入。
<!-- CARROT:SECTION:END REFERENCE -->
<!-- CARROT:MANUAL:END ModelVSignalDecel -->

<!-- CARROT:SETTING:END ModelVSignalDecel -->

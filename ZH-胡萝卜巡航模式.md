<!-- CARROT:GENERATED schema="1" locale="zh" group="CRUISE_CARROT" param="CarrotCruiseMode" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# 胡萝卜巡航模式

**菜单:** 驾驶控制 \> 巡航与车距 \> Carrot巡航

---

<!-- CARROT:SETTING:BEGIN CarrotCruiseMode -->
<a id="CarrotCruiseMode"></a>

## 胡萝卜巡航模式

`CarrotCruiseMode`

Parallax 辅助范围 0: 原有方式 1: 仅加减速 2: 加减速和转向 3: 按条件自动切换，启动时关闭 模式 3 需将 LFA 按钮模式设为 2。短按并松开 LFA 进入待命，再按一次取消。普通巡航需单独开启。 comma four 上的 Carrot 灰色表示待命，绿色表示工作中。需由 CarrotPilot 控制车速，并满足信号灯停车、通过路口或导航转弯等条件。 模式 1–3 需使用 Jetson Springbock 或 NOO v8。首次设置后联网并重启两台设备。麦克风特征通过 USB 传输，无音频也可运行。实验功能。

<!-- CARROT:AUTO:BEGIN CarrotCruiseMode -->
<!-- CARROT:AUTO:SOURCE facts="e3fd16fd85579e7705d013cd426d1f1ec2957c753c61f38fa69dfb3ff6457989" semantic="84302b7c30102e949940f1003fedd10c04a8d3861013ff3f1b3f8f943dd24e80" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **类型:** 分段选择
- **默认值:** `0`
- **范围:** `0` ~ `3`
- **步长:** `1`
- **菜单:** 驾驶控制 \> 巡航与车距 \> Carrot巡航
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END CarrotCruiseMode -->

<!-- CARROT:MANUAL:BEGIN CarrotCruiseMode -->
<!-- CARROT:REVIEW reviewed-for="" -->
<!-- CARROT:MANUAL:END CarrotCruiseMode -->

<!-- CARROT:SETTING:END CarrotCruiseMode -->

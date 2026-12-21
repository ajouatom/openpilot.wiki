<!-- CARROT:GENERATED schema="1" locale="zh" group="CRUISE_CARROT" param="CarrotCruiseMode" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# 胡萝卜巡航模式

**菜单:** 驾驶控制 \> 巡航与车距 \> Carrot巡航

---

<!-- CARROT:SETTING:BEGIN CarrotCruiseMode -->
<a id="CarrotCruiseMode"></a>

## 胡萝卜巡航模式

`CarrotCruiseMode`

Parallax 辅助范围 0: 原有方式 1: 仅加减速 2: 加减速和转向 3: 按条件自动切换，启动时关闭 变道期间或检测到驾驶员转向时，使用原有转向控制。 模式 3 需将 LFA 按钮模式设为 2。短按并松开 LFA 进入待命，再按一次取消。普通巡航需单独开启。 comma four 上的 Carrot 灰色表示待命，绿色表示工作中。需由 CarrotPilot 控制车速，并满足信号灯停车、通过路口或导航转弯等条件。 模式 1–3 需使用 Jetson Springbock 或 NOO v8。首次设置后联网并重启两台设备。麦克风特征通过 USB 传输，无音频也可运行。实验功能。

<!-- CARROT:AUTO:BEGIN CarrotCruiseMode -->
<!-- CARROT:AUTO:SOURCE facts="8b5f27166196201298fa5a834768973f960a18c5e97650f7dd593c8f58aef25c" semantic="967d834c29b96569042ca04a1176d9359e45379b967597d64896c0bb55f63ca4" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **类型:** 分段选择
- **默认值:** `0`
- **范围:** `0` ~ `3`
- **步长:** `1`
- **菜单:** 驾驶控制 \> 巡航与车距 \> Carrot巡航
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END CarrotCruiseMode -->

<!-- CARROT:MANUAL:BEGIN CarrotCruiseMode -->
<!-- CARROT:REVIEW reviewed-for="8846b8223ad8c3fc08625477d86e580ff1de7b13c89352b4ee5f624f0dbf2e00" reviewed-at="2026-12-21T15:30:47+09:00" -->
<!-- CARROT:SECTION:BEGIN BEHAVIOR -->
### 行为

模式 0 保持原有控制，模式 1 辅助加减速，模式 2 增加转向辅助。模式 3 仅在普通巡航期间满足条件时提供辅助。

模式 2 和 3 在变道过程中或检测到驾驶员转向时恢复原有转向控制，并在结束后保持约 0.75 秒。刚转完弯时，如果原有路径已经回正或转向另一侧，而 Parallax 再次要求大幅向原方向转弯，也会使用原有转向控制。高速直行时会平滑细小的转向变化。绿色提示也可能表示仅辅助加减速。
<!-- CARROT:SECTION:END BEHAVIOR -->
<!-- CARROT:SECTION:BEGIN USAGE -->
### 使用

模式 3 下将 LFA 按钮模式设为 2，短按并松开 LFA。comma four 车速上方的灰色 **Carrot** 表示待命，绿色表示正在辅助。再次短按取消待命并隐藏标记。
<!-- CARROT:SECTION:END USAGE -->
<!-- CARROT:SECTION:BEGIN REFERENCE -->
### 参考

LFA 不会启动普通巡航。需由 CarrotPilot 控制车速，并满足信号灯停车、导航转弯等条件。制动保持和软保持优先显示。
<!-- CARROT:SECTION:END REFERENCE -->
<!-- CARROT:MANUAL:END CarrotCruiseMode -->

<!-- CARROT:SETTING:END CarrotCruiseMode -->

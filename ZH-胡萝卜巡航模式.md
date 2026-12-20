<!-- CARROT:GENERATED schema="1" locale="zh" group="CRUISE_CARROT" param="CarrotCruiseMode" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# 胡萝卜巡航模式

**菜单:** 驾驶控制 \> 巡航与车距 \> Carrot巡航

---

<!-- CARROT:SETTING:BEGIN CarrotCruiseMode -->
<a id="CarrotCruiseMode"></a>

## 胡萝卜巡航模式

`CarrotCruiseMode`

胡萝卜巡航启用时应用 Parallax 0: 原有方式 1: 仅加减速 2: 加减速和转向 3: 启动时关闭。短按 LFA（按键模式 2）切换 PX READY 待命状态。待命且巡航时，在信号灯停车、临近导航转弯或分岔时辅助加减速和转向。 模式 1–3 通过 USB 向 Jetson 发送麦克风声音特征。无声音输入也可运行。 选择 Springbock 后重启 comma 和 Jetson。首次准备需联网。预热或出错时使用原有方式。实验功能。

<!-- CARROT:AUTO:BEGIN CarrotCruiseMode -->
<!-- CARROT:AUTO:SOURCE facts="937d633d6cb37a71533e8828a67dbf8e036b1ac06c2b45160f25992fb19b3da0" semantic="619543948ea39c8a1acbcc631e8edf5d0be18d413bc76e9bf5ecfeab27e1c156" review="needs_review" -->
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

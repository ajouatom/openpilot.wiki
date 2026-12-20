<!-- CARROT:GENERATED schema="1" locale="zh" group="CRUISE_CARROT" param="CarrotCruiseMode" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# 胡萝卜巡航模式

**菜单:** 驾驶控制 \> 巡航与车距 \> Carrot巡航

---

<!-- CARROT:SETTING:BEGIN CarrotCruiseMode -->
<a id="CarrotCruiseMode"></a>

## 胡萝卜巡航模式

`CarrotCruiseMode`

胡萝卜巡航启用时应用 Parallax 0: 原有方式 1: 仅加减速 2: 加减速和转向 3: 巡航工作时，仅在信号灯停车、临近导航转弯或分岔时自动使用加减速和转向 选择 Springbock 后重启 comma 和 Jetson。首次准备需联网。预热或出错时使用原有方式。实验功能。

<!-- CARROT:AUTO:BEGIN CarrotCruiseMode -->
<!-- CARROT:AUTO:SOURCE facts="bffe7d342fc5289c8a22edd26a4dd2bdfc7103973e7baf5ffb87e58b5a15710c" semantic="f51e92e08aee708d0103665d0317c19b8fcbd7bd8cf1195c541d31e9571baf89" review="needs_review" -->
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

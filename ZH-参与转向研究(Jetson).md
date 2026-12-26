<!-- CARROT:GENERATED schema="1" locale="zh" group="CRUISE_CARROT" param="CarrotResearchMode" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# 参与转向研究（Jetson）

**菜单:** 驾驶控制 \> 巡航与车距 \> Carrot巡航

---

<!-- CARROT:SETTING:BEGIN CarrotResearchMode -->
<a id="CarrotResearchMode"></a>

## 参与转向研究（Jetson）

`CarrotResearchMode`

默认关闭。需 comma four、Jetson Springbock NOO v8、巡航模式 1–3 和允许日志记录。在同一网络的 Carrot Web 开启后重启两台设备。仅在手动转向 3.6–36 km/h 时通过视觉特征比较预测。不控制车辆，不自动上传。熄火后可在工具 → Settings 下载摘要。关闭后停止收集，保留最近最多八份摘要。

<!-- CARROT:AUTO:BEGIN CarrotResearchMode -->
<!-- CARROT:AUTO:SOURCE facts="3744604eaca69da54ba9ace49a95dbd7e70e440a9fafce4304cb589e48bc82ce" semantic="547cdb51232d3a3054e89a7bc0406da96f148f637afdf2a533054757e4374c7f" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **类型:** 开关
- **默认值:** `0`
- **范围:** `0` ~ `1`
- **菜单:** 驾驶控制 \> 巡航与车距 \> Carrot巡航
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END CarrotResearchMode -->

<!-- CARROT:MANUAL:BEGIN CarrotResearchMode -->
<!-- CARROT:REVIEW reviewed-for="" -->
<!-- CARROT:MANUAL:END CarrotResearchMode -->

<!-- CARROT:SETTING:END CarrotResearchMode -->

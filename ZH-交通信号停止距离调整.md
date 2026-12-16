<!-- CARROT:GENERATED schema="1" locale="zh" group="SPEED_TRAFFIC" param="TrafficStopDistanceAdjust" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# 交通信号停止距离调整

**菜单:** 驾驶控制 \> 速度与减速 \> 信号灯

---

<!-- CARROT:SETTING:BEGIN TrafficStopDistanceAdjust -->
<a id="TrafficStopDistanceAdjust"></a>

## 交通信号停止距离调整

`TrafficStopDistanceAdjust`

调整信号灯停车位置。停车点前有静止车辆时，按车距修正。

<!-- CARROT:AUTO:BEGIN TrafficStopDistanceAdjust -->
<!-- CARROT:AUTO:SOURCE facts="d5579a66ae12c5dc9d46608c7e8954553254f0464cb4d65980ff4ae63b51d5d4" semantic="df0da5054332eca0408b74696ffef613d9444a700a7c10674b5b5cdc0daaa6a3" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **类型:** 数值
- **默认值:** `-150cm`
- **范围:** `-600cm` ~ `600cm`
- **步长:** `100`
- **显示单位:** `cm`
- **菜单:** 驾驶控制 \> 速度与减速 \> 信号灯
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END TrafficStopDistanceAdjust -->

<!-- CARROT:MANUAL:BEGIN TrafficStopDistanceAdjust -->
<!-- CARROT:REVIEW reviewed-for="" -->

<!-- CARROT:SECTION:BEGIN REFERENCE -->
### 参考

关闭公制后，网页显示、数字输入和+/−使用ft。输入按原有存储精度取整后重新显示；说明中的示例仍按其明确标出的单位理解，不迁移现有保存值或配置文件。
<!-- CARROT:SECTION:END REFERENCE -->
<!-- CARROT:MANUAL:END TrafficStopDistanceAdjust -->

<!-- CARROT:SETTING:END TrafficStopDistanceAdjust -->

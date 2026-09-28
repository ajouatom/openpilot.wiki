<!-- CARROT:GENERATED schema="1" locale="zh" group="VEH_DM" param="DriverMonitoringMode" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# 驾驶员监控模式

**菜单:** 车辆与硬件 \> 驾驶员监控

---

<!-- CARROT:SETTING:BEGIN DriverMonitoringMode -->
<a id="DriverMonitoringMode"></a>

## 驾驶员监控模式

`DriverMonitoringMode`

0：标准；1：实验。实验模式可能违反法规，仅限受控测试环境中的实验用途，不保证公路使用的合法性或安全性。有摄像头时头部姿态容差增加20%，困倦、闭眼及手机检测标准不变。摄像头可用时，新的操作或蓝牙按键最多恢复2秒普通分心余量，持续2秒明确注视前方时恢复速度为1.5倍；强警告或困倦、闭眼、手机分心不额外恢复。摄像头缺失、故障或数据中断时自动采用操作监控，响应时间为2倍，满足条件时最高2.4倍。新移动目标出现后10秒恢复标准。标准模式不代表全球认证。更改后重启。

<!-- CARROT:AUTO:BEGIN DriverMonitoringMode -->
<!-- CARROT:AUTO:SOURCE facts="7e7b9548bfc72bac8ea5a79e3333d116e743b8e3db1593eef6eecb42c7103840" semantic="dfcb5445fe3d3930a388df77024be45b50e453155576e072ecac6d2dd06b7039" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **类型:** 选择
- **默认值:** 标准 (`0`)
- **范围:** 标准 (`0`) ~ 实验（仅供测试） (`1`)
- **步长:** `1`
- **选项:** `0` 标准, `1` 实验（仅供测试）
- **菜单:** 车辆与硬件 \> 驾驶员监控
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END DriverMonitoringMode -->

<!-- CARROT:MANUAL:BEGIN DriverMonitoringMode -->
<!-- CARROT:REVIEW reviewed-for="dfcb5445fe3d3930a388df77024be45b50e453155576e072ecac6d2dd06b7039" reviewed-at="2026-09-28T07:45:03.038295+00:00" -->
<!-- CARROT:SECTION:BEGIN BEHAVIOR -->
### 行为

标准模式保留 comma 摄像头监控标准，摄像头监控不可用时自动改为操作监控。实验模式根据头部姿态、操作与前方注意力证据有限放宽，新移动目标出现后十秒恢复标准。
<!-- CARROT:SECTION:END BEHAVIOR -->

<!-- CARROT:SECTION:BEGIN USAGE -->
### 使用

实验模式可能违反适用法规，仅限受控测试环境中的实验用途。更改模式后请重启设备。
<!-- CARROT:SECTION:END USAGE -->

<!-- CARROT:SECTION:BEGIN REFERENCE -->
### 参考

踏板、方向盘、车辆按键和蓝牙按键操作只能证明有响应，不能保证清醒。标准模式不代表全球认证；请阅读[时间、恢复条件与限制](https://github.com/ajouatom/openpilot/blob/carrot-wip/docs/user/en/driver-monitoring.md)。
<!-- CARROT:SECTION:END REFERENCE -->

<!-- CARROT:MANUAL:END DriverMonitoringMode -->

<!-- CARROT:SETTING:END DriverMonitoringMode -->

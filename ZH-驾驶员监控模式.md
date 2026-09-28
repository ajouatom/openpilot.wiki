<!-- CARROT:GENERATED schema="1" locale="zh" group="VEH_DM" param="DriverMonitoringMode" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# 驾驶员监控模式

**菜单:** 车辆与硬件 \> 驾驶员监控

---

<!-- CARROT:SETTING:BEGIN DriverMonitoringMode -->
<a id="DriverMonitoringMode"></a>

## 驾驶员监控模式

`DriverMonitoringMode`

0：标准；1：实验。实验模式可能违反法规，仅限受控测试。无摄像头时基础警告为15/30/45秒；实验模式在确认的空旷直道上为30/60/90秒。确认新的移动目标后20秒取消额外倍数。有摄像头的0模式保留comma行为；1模式为10/16/26秒，空旷道路为20/32/52秒，头部姿态容差增加20%。驾驶员或蓝牙按键操作重置计时，推迟摄像头警告45或90秒后开始摄像头监控；这也会延迟困倦、闭眼和手机警告。连续2秒明确注视前方可重置摄像头计时。操作不能解除最高警告或锁定。摄像头故障自动切换为操作监控。标准模式不保证合法认证。更改后重启。

<!-- CARROT:AUTO:BEGIN DriverMonitoringMode -->
<!-- CARROT:AUTO:SOURCE facts="5c666299365a10a37667cd5a2194608046185eefc5804b8a39b0a79a24e4ef15" semantic="a9f54c80c1cb9bc04727cf9baf77493017991d73e48c7565060d5b525db579fe" review="needs_review" -->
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

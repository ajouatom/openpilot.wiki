<!-- CARROT:GENERATED schema="1" locale="zh" group="VEH_CANFD" param="CanfdStopRetry" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# CANFD 停车重试（试验）

**菜单:** 车辆与硬件 \> CANFD·HDA

---

<!-- CARROT:SETTING:BEGIN CanfdStopRetry -->
<a id="CanfdStopRetry"></a>

## CANFD 停车重试（试验）

`CanfdStopRetry`

默认关闭。用于现代/起亚 CANFD 的 openpilot 纵向控制试验功能。开启后提前判断普通 ACC 的低速停车，软驻车先发送负加速度请求，再请求停车。若持续移动则减速并重试一次。尚未验证所有车型均能完全停车。行驶中更改约 0.5 秒内生效；关闭后恢复原有方式。

<!-- CARROT:AUTO:BEGIN CanfdStopRetry -->
<!-- CARROT:AUTO:SOURCE facts="f8d4e3c267bf75be759714d190be9fcea47aa03be7b0efc004641a0868c04b8b" semantic="5c094d90044998716d4e545358b1825420e38af2f9eee27e9701ad9d24d0d7eb" review="current" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **类型:** 开关
- **默认值:** `0`
- **范围:** `0` ~ `1`
- **菜单:** 车辆与硬件 \> CANFD·HDA
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END CanfdStopRetry -->

<!-- CARROT:MANUAL:BEGIN CanfdStopRetry -->
<!-- CARROT:REVIEW reviewed-for="5c094d90044998716d4e545358b1825420e38af2f9eee27e9701ad9d24d0d7eb" reviewed-at="2026-09-21T04:29:18.230250+00:00" -->
<!-- CARROT:SECTION:BEGIN BEHAVIOR -->
### 行为

适用于现代/起亚 CANFD 的 openpilot 纵向控制；关闭时保留原有方式。开启后提前判断普通 ACC 的低速停车，并在实际加速度达到 -0.50 m/s² 或以上时进入停车阶段。

静止软驻车先请求负 aReq，发送两帧 aReqValue 不高于 -0.50 m/s² 的报文后才开启 StopReq。踩住制动踏板时，仅在软驻车已准备好且所有速度输入均不超过 0.10 m/s 时允许准备。

StopReq 期间 aReq、InfoDisplay 和 byte7 为零，Lower 使用固定试验值。若持续移动则减速并重试一次；仍移动时保持负加速度请求，不反复切换。
<!-- CARROT:SECTION:END BEHAVIOR -->

<!-- CARROT:SECTION:BEGIN USAGE -->
### 使用

无需重启，行驶中更改也会在约 0.5 秒内生效。仅切换开关时重置重试状态；设置不变则保留正在进行的重试。

<!-- CARROT:NOTICE level="CAUTION" -->
> [!CAUTION]
> 尚未证实所有车型均能完全停车或防止碰撞。请仅在能够直接制动的受控场地验证。停车时切换也会改变请求方式；关闭后将在下一次设置刷新时恢复原有方式。
<!-- CARROT:NOTICE:END -->
<!-- CARROT:SECTION:END USAGE -->

<!-- CARROT:SECTION:BEGIN REFERENCE -->
### 参考

普通 ACC 最多提前一秒判断计划停车，不改变加速度规划或混合模式的停车判断。软驻车准备时间受 jerk 限制影响。参阅[停车控制指南](https://github.com/ajouatom/openpilot/blob/carrot-wip/docs/user/en/cruise-gap.md)。
<!-- CARROT:SECTION:END REFERENCE -->

<!-- CARROT:MANUAL:END CanfdStopRetry -->

<!-- CARROT:SETTING:END CanfdStopRetry -->

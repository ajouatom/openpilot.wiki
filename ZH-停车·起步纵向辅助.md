<!-- CARROT:GENERATED schema="1" locale="zh" group="CRUISE_STOPGO" param="StopGoLongAssist" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# 停车·起步纵向辅助

**菜单:** 驾驶控制 \> 巡航与车距 \> 停车与再起步

---

<!-- CARROT:SETTING:BEGIN StopGoLongAssist -->
<a id="StopGoLongAssist"></a>

## 停车·起步纵向辅助

`StopGoLongAssist`

0:关闭(原有行为), 1:减速+停车+溜车制动, 2:1+起步, 3:2+平顺停车 减速、停车、起步、平顺停车修正仅在 MPC acc 模式下工作(blended 不工作); 溜车制动和 CAN-FD 起步 jerk 与模式无关。 减速(1 及以上): 比目标车距更近、以超过0.3m/s接近前车且前车加速不超过0.3m/s²时, 车距最多增加0.3秒、保持距离权重最多提高到4倍以提前减速。45km/h以下全额, 到65km/h线性减弱, 以上不工作; 但雷达前车时距不足0.9秒且以超过1m/s接近时, 与车速无关全额生效。前车减速强于-0.5m/s²时也加快反应(同样45~65km/h减弱)。变道中不增加车距。 停车(1 及以上): 0.1~3m/s、已在减速且前车停止(低于0.3m/s)时, 至少按在停车距离处匀减速停下的力度制动(最大-1.5)。 溜车制动(1 及以上, 现代·起亚 CAN-FD 纵向控制): 停车后 SCC 从未确认保持(hold)而车辆移动时, 保持 StopReq 并以 -0.5 制动, 直到 SCC 确认保持。 起步(2 及以上): 停车后3秒内且低于3m/s, 稳定的雷达前车快超过0.3m/s、加速超过0.1m/s²且距离超过2.5m时, 即使比停车距离近也立即起步, 加速提高到至少1.2(不超过加速上限)。信号停车(e2eStop·e2eStopped)、红灯期间或 Carrot 目标速度为0时不执行。现代·起亚 CAN-FD 纵向控制在停车后3秒内、低于3m/s加速时, 把 jerk 上限提高到至少3.0。 平顺停车(3): 0.1~2m/s且前车停止时, 把减速上限从2m/s时的-1.5线性减小到0.5m/s时的-0.5。可能比停车距离停得更近, 但只减到仍能停在距前车2.5m处为止。 踩油门或刹车、软保持(soft hold)及变道期间, 停车·起步·平顺停车修正暂停。 起步加速和柔和停车仅在MPC受第一前车约束且没有第二前车时应用。强制减速时保持原制动, 起步加速遵守当前目标速度和加速度上限。

<!-- CARROT:AUTO:BEGIN StopGoLongAssist -->
<!-- CARROT:AUTO:SOURCE facts="3aa11b34965d86d299800e915833a83d29b6ddaea075f782f45efa0cc6336097" semantic="07bee9db42d08cbb5817328b37e382abb9aee557ad54ff51baf6522df4b94cc8" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **类型:** 分段选择
- **默认值:** `0`
- **范围:** `0` ~ `3`
- **步长:** `1`
- **菜单:** 驾驶控制 \> 巡航与车距 \> 停车与再起步
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END StopGoLongAssist -->

<!-- CARROT:MANUAL:BEGIN StopGoLongAssist -->
<!-- CARROT:REVIEW reviewed-for="07bee9db42d08cbb5817328b37e382abb9aee557ad54ff51baf6522df4b94cc8" reviewed-at="2026-11-16T08:00:00+09:00" -->
<!-- CARROT:SECTION:BEGIN BEHAVIOR -->
### 行为

第1级增加接近前车减速、低速停车修正和未确认保持后溜车制动。第2级增加起步加速和CAN-FD起步jerk修正。第3级缓和最终停车阶段的制动。
<!-- CARROT:SECTION:END BEHAVIOR -->

<!-- CARROT:SECTION:BEGIN USAGE -->
### 使用

起步加速和制动缓和要求MPC受第一前车约束且无第二前车。强制减速保持原制动, 起步遵守目标速度和加速度上限。踏板输入、软保持和变道期间暂停规划器停车起步修正。
<!-- CARROT:SECTION:END USAGE -->
<!-- CARROT:MANUAL:END StopGoLongAssist -->

<!-- CARROT:SETTING:END StopGoLongAssist -->

<!-- CARROT:GENERATED schema="1" locale="zh" group="STEER_LANECHANGE" param="ManualLaneChangeIndicator" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# 手动变道转向灯（试验）

**菜单:** 驾驶控制 \> 转向 \> 变道 (自动转向)

---

<!-- CARROT:SETTING:BEGIN ManualLaneChangeIndicator -->
<a id="ManualLaneChangeIndicator"></a>

## 手动变道转向灯（试验）

`ManualLaneChangeIndicator`

车速至少30km/h，确认同方向转向0.15秒后，松手或短暂反向施力但仍接近边界时最多保留意图1.5秒；停止接近超过0.3秒、回退超过0.15米或单次跟踪超过4秒则取消。左侧通过新鲜的原车白线分类排除中央线，黄色、未知或过期分类阻止触发。右侧仅要求当前及前方的目标车道线至道路边缘距离至少2.5米；不使用外侧车道线概率、相邻车道宽度或道路边缘标准差。宽路肩也可能满足距离条件。 独立于ATC及250米选项，不请求自动转向。默认关闭，仅支持Ioniq 5 PE、Jetson USB2CAN及自动转向灯模式1或2。再次请求须间隔3秒且连续熄灯1秒，自动转向反馈隔离至少12秒。不能保证真实车道或安全间距，修改后仍需实车验证。

<!-- CARROT:AUTO:BEGIN ManualLaneChangeIndicator -->
<!-- CARROT:AUTO:SOURCE facts="05fced40243aea0799cd96a1b6c6aeb9f95c494a667b076390f39660c84a5dbf" semantic="bb3f25d651a76c2b209a2a4982885284e464f0ec134def6f69c11a469a237227" review="current" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **类型:** 开关
- **默认值:** `0`
- **范围:** `0` ~ `1`
- **菜单:** 驾驶控制 \> 转向 \> 变道 (自动转向)
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END ManualLaneChangeIndicator -->

<!-- CARROT:MANUAL:BEGIN ManualLaneChangeIndicator -->
<!-- CARROT:REVIEW reviewed-for="bb3f25d651a76c2b209a2a4982885284e464f0ec134def6f69c11a469a237227" reviewed-at="2026-11-01T00:32:36.731782+00:00" -->
<!-- CARROT:SECTION:BEGIN BEHAVIOR -->
### 行为

确认同向转向后，持续接近边界时最多保留近期意图1.5秒。左侧通过新鲜的原车白线分类排除中央线，黄色、未知或过期分类阻止触发。右侧仅要求当前及前方的目标车道线至道路边缘距离至少2.5米；不使用外侧车道线概率、相邻车道宽度或道路边缘标准差。宽路肩也可能满足距离条件。独立于ATC和250米选项，不请求自动转向；关闭后停止新请求。
<!-- CARROT:SECTION:END BEHAVIOR -->

<!-- CARROT:SECTION:BEGIN USAGE -->
### 使用

驾驶员自行完成转向。此转向灯不会请求自动变道转向；同侧灯反馈和合成拨杆输入至少隔离 12 秒，并等待确认熄灭。
再次请求须距上次至少3秒，转向灯状态有效且连续熄灭1秒，并重新满足驾驶员转向及接近车道线条件。不会每3秒自动重复。快速请求相反方向时，仍保留原方向的自动转向反馈隔离保护。
<!-- CARROT:SECTION:END USAGE -->

<!-- CARROT:SECTION:BEGIN REFERENCE -->
### 参考

关闭后，已经请求的原车一次触发闪烁可能继续。实车灯光和真实变道识别尚未验证；本功能不判断后方交通或安全间距。

支持车辆开启此选项时，独立观察器每秒最多记录一次近期转向、车道边界接近、假设亮灯、回退与识别失败原因。观察器不请求亮灯或自动转向，原有灯光逻辑保持不变。0.9米半宽仅为验证假设，不代表实际轮胎接触或已确认的变道意图。
<!-- CARROT:SECTION:END REFERENCE -->

<!-- CARROT:MANUAL:END ManualLaneChangeIndicator -->

<!-- CARROT:SETTING:END ManualLaneChangeIndicator -->

<!-- CARROT:GENERATED schema="1" locale="zh" group="INDICATOR_AUTO" param="ManualLaneChangeIndicator" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# 手动变道转向灯（试验）

**菜单:** 车辆与硬件 \> 转向灯控制 \> 自动点亮

---

<!-- CARROT:SETTING:BEGIN ManualLaneChangeIndicator -->
<a id="ManualLaneChangeIndicator"></a>

## 手动变道转向灯（试验）

`ManualLaneChangeIndicator`

车速至少5km/h，确认同方向转向0.15秒后，松手或短暂反向施力但仍接近边界时最多保留意图1.5秒；停止接近超过0.3秒、回退超过0.15米且持续0.15秒或单次跟踪超过4秒则取消。左侧通过新鲜的原车白线分类排除中央线，黄色、未知或过期分类阻止触发。右侧仅要求当前及前方的目标车道线至道路边缘距离至少2.5米；不使用外侧车道线概率、相邻车道宽度或道路边缘标准差。宽路肩也可能满足距离条件。 独立于ATC及右转距离选项，不请求自动转向。默认关闭，仅支持协议匹配的USB2CAN、BLE或Panda/SPAS输出及自动转向灯模式1或2。再次请求须间隔3秒且连续熄灯1秒，自动转向反馈隔离至少12秒。不能保证真实车道或安全间距，修改后仍需实车验证。 开始接近时确认目标线置信度至少10%，连续接近最多跟踪4秒。请求后跟踪完成、返回或输入失效，最长12秒；不能保证原车轻触闪灯立即熄灭。 根据测得的车道边界接近速度预测0.3秒后的位置，提前请求转向灯。车体中心至边界的距离阈值从0.9米最多提前至1.2米，仍要求至少0.15米实际接近、驾驶员意图及两侧边界一致移动。 边界回退持续0.15秒才取消跟踪，回退期间暂停新请求。近期转向意图及两侧边界同向移动、车道宽度一致时，允许有限的位置变化并继续跟踪。 目标边界连续且近期有驾驶员转向意图时，对侧边界短暂跳变可等待最多0.15秒恢复有效观测。等待期间暂停新指示，恢复后仍须两侧边界移动一致。 支持的Panda/SPAS输出使用相同设置和判断，适用于ECAN上确认SPAS 0x165（24字节）、0x16A（32字节）及拨杆0x3C1（8字节）的摄像头SCC CAN-FD配置，不按车型名称限制。 手动变道和转弯正常提前完成时，Panda/SPAS从首次发送请求起至少保持2秒。实际拨杆操作、取消、输入或车道错误会立即结束请求。实际闪烁次数取决于车辆。 车道宽度暂时无效时暂停新的接近判断。已建立的接近过程可在最后一次有效观测后的0.15秒内恢复有效几何时继续。手动变道请求的车道判断由检测器完成，输出阶段检查请求时效、车辆状态和驾驶员取消。 点灯后的短暂边界波动仅在已有请求内确认。靠近边界时，双侧车道线重新分配可等待0.15秒。目标边界可信度低且后退，但另一侧边界与驾驶员转向仍支持接近时，最多等待3秒恢复稳定车道。反向转向及输入异常仍取消。

<!-- CARROT:AUTO:BEGIN ManualLaneChangeIndicator -->
<!-- CARROT:AUTO:SOURCE facts="e85f1c4a4cde47a6216ea1a60a367bcd42da8b34ead439746b8d7f6e9b838006" semantic="87663f0fd71b7763b1afef4ae1a265398514452020efb838aefdf0659a109fea" review="current" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **类型:** 开关
- **默认值:** `0`
- **范围:** `0` ~ `1`
- **菜单:** 车辆与硬件 \> 转向灯控制 \> 自动点亮
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END ManualLaneChangeIndicator -->

<!-- CARROT:MANUAL:BEGIN ManualLaneChangeIndicator -->
<!-- CARROT:REVIEW reviewed-for="b054132b7f6fb71e55d9758b1d6cdc54cb75fac679420524d7691e6c8c56817a" reviewed-at="2026-11-19T22:26:28.975586+00:00" -->
<!-- CARROT:SECTION:BEGIN BEHAVIOR -->
### 行为

启用时根据驾驶员转向和边界接近请求转向灯。关闭仅停用此手动变道检测，手动转弯和ATC仍由各自设置控制。

手动变道转向灯不再以左侧线色或中央线分类、右侧道路边缘间距限制点灯。仍要求车速至少5km/h、驾驶员意图、实际边界接近、有效车道宽度、连续性和近期目标线可信度，不请求自动转向。两秒内结束的接近请求后，独立确认的同向手动转弯可发出新请求；新的反向边界接近在双灯连续熄灭一秒后可重新确认。拨杆、反向灯、无效输入和取消仍优先，保留转向反馈隔离。接近中央线或驶向路外也可能点灯。
<!-- CARROT:SECTION:END BEHAVIOR -->
<!-- CARROT:MANUAL:END ManualLaneChangeIndicator -->

<!-- CARROT:SETTING:END ManualLaneChangeIndicator -->

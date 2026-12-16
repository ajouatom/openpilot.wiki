<!-- CARROT:GENERATED schema="1" locale="zh" group="INDICATOR_AUTO" param="ModelPathIndicator" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# 模型路径转向灯（试验）

**菜单:** 车辆与硬件 \> 转向灯控制 \> 自动点亮

---

<!-- CARROT:SETTING:BEGIN ModelPathIndicator -->
<a id="ModelPathIndicator"></a>

## 模型路径转向灯（试验）

`ModelPathIndicator`

车速达到 30 km/h，预测路径沿转向方向越线时仅亮灯。 可能误亮。

<!-- CARROT:AUTO:BEGIN ModelPathIndicator -->
<!-- CARROT:AUTO:SOURCE facts="419e76853854411a9a9f9461ded2aa081b5fd4d76b1d59450b4c8823ea262116" semantic="e7f3fe2bfd1e84872a0bb7ae8a09b4b88331bdff7043333a11396bafea9f5192" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **类型:** 开关
- **默认值:** `0`
- **范围:** `0` ~ `1`
- **菜单:** 车辆与硬件 \> 转向灯控制 \> 自动点亮
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END ModelPathIndicator -->

<!-- CARROT:MANUAL:BEGIN ModelPathIndicator -->
<!-- CARROT:REVIEW reviewed-for="105411b81dff89e278f6afa169b10277120a014e25f7acdff01a72283332cd68" reviewed-at="2026-11-17T22:19:50.776065+00:00" -->
<!-- CARROT:SECTION:BEGIN BEHAVIOR -->
### 行为

在相同前方位置比较模型路径与弯曲边界，检测持续越线。要求目标线置信度至少10%、连续几何、重复观测，以及相对道路曲率一致的控制方向。

仅重新识别车道线不会产生新请求，生成的信号不会请求转向。宽路肩及路口仍存在边界估计局限。
手动及模型显示仅在请求时间、方向和拨杆计数一致时有限识别自身轻触反馈。反向输入、拨杆锁定或接收端检测到驾驶员介入时取消。先于发送完成应答的点灯反馈会短暂记忆，但保持仍须匹配应答；短暂发送期间同方向人工操作无法仅凭这些信息完全区分。
支持的Panda/SPAS输出使用此共用设置判断点亮、保持和结束。在车辆与硬件 > 转向灯控制选择输出。Panda/SPAS确认真实拨杆操作后结束自动保持。

不按车型名称限制；USB、BLE及Panda/SPAS在确认协议及新鲜接收后使用共同判断。仅地址相同不足以兼容，保留CANCEL、速度、车道及驾驶员优先条件。
<!-- CARROT:SECTION:END BEHAVIOR -->
<!-- CARROT:MANUAL:END ModelPathIndicator -->

<!-- CARROT:SETTING:END ModelPathIndicator -->

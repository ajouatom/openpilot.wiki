<!-- CARROT:GENERATED schema="1" locale="zh" group="SPEED_CAMERA" param="VehicleNaviCanControl" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# 车辆导航 CAN 摄像头和减速带控制

**菜单:** 驾驶控制 \> 速度与减速 \> 测速摄像头

---

<!-- CARROT:SETTING:BEGIN VehicleNaviCanControl -->
<a id="VehicleNaviCanControl"></a>

## 车辆导航 CAN 摄像头和减速带控制

`VehicleNaviCanControl`

使用原车导航 CAN 的摄像头和减速带实际距离进行减速。PV5 在区间测速提示后保持限速，在导航测速状态结束、驶离或信号丢失时解除。不计算平均速度或剩余距离；重启、信号丢失或重新启用设置后需要新的区间提示。此为实验功能，请仅在已验证车辆上使用。

<!-- CARROT:AUTO:BEGIN VehicleNaviCanControl -->
<!-- CARROT:AUTO:SOURCE facts="c751580679359c4f7850d6099f11aa42f7c2c6293bf5eaaef9eda8424f4d26ac" semantic="db6c3238d27ed493c4b75c79fbe96076d641e8844cdfa5fee55d4c327996b244" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **类型:** 开关
- **默认值:** `0`
- **范围:** `0` ~ `1`
- **菜单:** 驾驶控制 \> 速度与减速 \> 测速摄像头
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END VehicleNaviCanControl -->

<!-- CARROT:MANUAL:BEGIN VehicleNaviCanControl -->
<!-- CARROT:REVIEW reviewed-for="" -->
<!-- CARROT:MANUAL:END VehicleNaviCanControl -->

<!-- CARROT:SETTING:END VehicleNaviCanControl -->

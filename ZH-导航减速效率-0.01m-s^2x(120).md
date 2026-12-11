<!-- CARROT:GENERATED schema="1" locale="zh" group="SPEED_CAMERA" param="AutoNaviSpeedDecelRate" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# 导航减速效率 0.01m/s^2x(120)

**菜单:** 驾驶控制 \> 速度与减速 \> 测速摄像头

---

<!-- CARROT:SETTING:BEGIN AutoNaviSpeedDecelRate -->
<a id="AutoNaviSpeedDecelRate"></a>

## 导航减速效率 0.01m/s^2x(120)

`AutoNaviSpeedDecelRate`

直接用于计算接近摄像头和减速带时的减速曲线。原车及外部导航均不额外增加固定两秒提前量，也不将此值缩减为80%。存储值乘以 0.01 m/s²，120 表示 1.2 m/s²。数值越低，开始减速的距离越远；数值越高，开始减速的距离越近。软件更新不会更改已保存的设置。

<!-- CARROT:AUTO:BEGIN AutoNaviSpeedDecelRate -->
<!-- CARROT:AUTO:SOURCE facts="aff8ba2081e79cb8498cb2e3708f47d9b9e4a8896b841f3330346ffbbb786ca5" semantic="2b2d203787dd3f84992935752dd38b3855bff1ecef695d5c8f64392abaebae4a" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **类型:** 数值
- **默认值:** `120`
- **范围:** `50` ~ `300`
- **步长:** `10`
- **菜单:** 驾驶控制 \> 速度与减速 \> 测速摄像头
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END AutoNaviSpeedDecelRate -->

<!-- CARROT:MANUAL:BEGIN AutoNaviSpeedDecelRate -->
<!-- CARROT:REVIEW reviewed-for="2b2d203787dd3f84992935752dd38b3855bff1ecef695d5c8f64392abaebae4a" reviewed-at="2026-12-11T13:51:40+09:00" -->
<!-- CARROT:SECTION:BEGIN BEHAVIOR -->
### 行为

数值降低时更早减速，数值提高时更接近目标点才减速。原车及外部导航均使用设定减速度与完成距离直接计算，不额外增加固定两秒提前量，也不将减速度缩减为80%。
<!-- CARROT:SECTION:END BEHAVIOR -->
<!-- CARROT:MANUAL:END AutoNaviSpeedDecelRate -->

<!-- CARROT:SETTING:END AutoNaviSpeedDecelRate -->

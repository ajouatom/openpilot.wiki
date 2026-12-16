<!-- CARROT:GENERATED schema="1" locale="zh" group="SPEED_CAMERA" param="AutoNaviSpeedDecelRate" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# 导航减速效率 0.01m/s^2x(120)

**菜单:** 驾驶控制 \> 速度与减速 \> 测速摄像头

---

<!-- CARROT:SETTING:BEGIN AutoNaviSpeedDecelRate -->
<a id="AutoNaviSpeedDecelRate"></a>

## 导航减速效率 0.01m/s^2x(120)

`AutoNaviSpeedDecelRate`

靠近摄像头或减速带时，值越小减速越早，值越大减速越晚。 120: 1.2 m/s²

<!-- CARROT:AUTO:BEGIN AutoNaviSpeedDecelRate -->
<!-- CARROT:AUTO:SOURCE facts="d90df4bea2b3f897a7884533e55a0b274c2d49fedf8126733aaa554e4392a254" semantic="47a51d8dd0c504c308b0ecbff09621e4edb6fa753c8462df8d8e7e0b95804514" review="needs_review" -->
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

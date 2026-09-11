<!-- CARROT:GENERATED schema="1" locale="zh" group="CRUISE_GAP" param="LeadAccelResponse" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# 前车加速响应 (0)

**菜单:** 驾驶控制 \> 巡航与车距 \> 车距

---

<!-- CARROT:SETTING:BEGIN LeadAccelResponse -->
<a id="LeadAccelResponse"></a>

## 前车加速响应 (0)

`LeadAccelResponse`

调整前车起步或加速时的跟随响应。级别越低，缩短车距越缓慢；级别越高，跟随越迅速。0关闭加速响应增强，5是响应最积极的试验级别。

<!-- CARROT:AUTO:BEGIN LeadAccelResponse -->
<!-- CARROT:AUTO:SOURCE facts="011a8dab055dd5df599e5ea794ee315f16a45e8dc00dc771968cbbb71418772c" semantic="ae7638a59cdf67eee0265c07ae987a6ec24dae95e958244c65af99eaf913b79c" review="current" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **类型:** 选择
- **默认值:** 0 从容跟随 (`0`)
- **范围:** 0 从容跟随 (`0`) ~ 5 最大跟随（测试） (`5`)
- **步长:** `1`
- **选项:** `0` 0 从容跟随, `1` 1 最柔和, `2` 2 平缓跟随, `3` 3 均衡跟随, `4` 4 快速跟随, `5` 5 最大跟随（测试）
- **菜单:** 驾驶控制 \> 巡航与车距 \> 车距
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END LeadAccelResponse -->

<!-- CARROT:MANUAL:BEGIN LeadAccelResponse -->
<!-- CARROT:REVIEW reviewed-for="ae7638a59cdf67eee0265c07ae987a6ec24dae95e958244c65af99eaf913b79c" reviewed-at="2026-09-11T23:22:11.831129+00:00" -->
<!-- CARROT:SECTION:BEGIN BEHAVIOR -->
### 行为

较低级别缓慢回收车距余量，较高级别更积极地响应前车加速。0级不增强加速，余量回收最慢；5级保持最大跟随，不增加附加TF。

0–4级在新识别雷达前车时接收基础目标之外余量的一半，前车拉开距离期间保持或补充余量。相对速度稳定后，两级滤波逐渐回收余量，保持、补充和回收之间的实际TF变化率连续衔接。

MPC使用相同的接收和回收规则预测未来余量。新前车余量的应用曲线在开始和结束时也平滑衔接。

起步后前车加速度短暂下降，只要车距继续增大仍可接受余量。前车静止时保持附加TF，低速时缓慢回收。

1–4级逐渐增强加速。4–5级在前车加速且间距增大时优先采用所选车距，并保留安全模式原有的正加速度限制。

减速预览独立于响应级别运行。控制启用期间，相对加速度减小、前车在雷达与视觉之间切换或消失时，剩余补偿会逐步解除。驾驶员踩下加速或制动踏板，或纵向控制退出时，补偿立即清零。
<!-- CARROT:SECTION:END BEHAVIOR -->
<!-- CARROT:SECTION:BEGIN USAGE -->
### 使用

保持驾驶模式和基础车距不变，每次比较一个级别。同时观察起步延迟、接近时的减速和同速后的车距回收。
<!-- CARROT:SECTION:END USAGE -->
<!-- CARROT:SECTION:BEGIN REFERENCE -->
### 参考

附加TF仅调整MPC的舒适距离偏好，替代原有接近余量，并保留实际前车位置、制动约束和加速限制。
<!-- CARROT:SECTION:END REFERENCE -->
<!-- CARROT:MANUAL:END LeadAccelResponse -->

<!-- CARROT:SETTING:END LeadAccelResponse -->

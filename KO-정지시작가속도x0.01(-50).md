<!-- CARROT:GENERATED schema="1" locale="ko" group="CRUISE_STOPGO" param="StoppingAccel" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# 정지시작가속도x0.01(-50)

**메뉴:** 주행 제어 \> 크루즈·차간 \> 정차·재출발

---

<!-- CARROT:SETTING:BEGIN StoppingAccel -->
<a id="StoppingAccel"></a>

## 정지시작가속도x0.01(-50)

`StoppingAccel`

정지 제어 진입 가속도와 정지 감속 목표를 조정합니다. -100~-50만 설정할 수 있으며 -50은 -0.50m/s²입니다. 더 음수일수록 감속 목표가 강해집니다. 이미 더 강한 감속은 유지하며, 소프트홀드는 차종별 정지 유지 가속도를 사용합니다. 변경은 주행 중에도 약 1초 안에 반영됩니다.

<!-- CARROT:AUTO:BEGIN StoppingAccel -->
<!-- CARROT:AUTO:SOURCE facts="f363e69a4037a794b0541f3940d59096b8423f603e6a1f06e6f6a8ecc89b1530" semantic="8cf920bceda9af4842b28a0d610b27791e27425bd798ac75bc1decc6eb97aa48" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **종류:** 숫자
- **기본값:** `-50`
- **범위:** `-100` ~ `-50`
- **변경 단위:** `10`
- **메뉴:** 주행 제어 \> 크루즈·차간 \> 정차·재출발
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END StoppingAccel -->

<!-- CARROT:MANUAL:BEGIN StoppingAccel -->
<!-- CARROT:REVIEW reviewed-for="" -->
<!-- CARROT:MANUAL:END StoppingAccel -->

<!-- CARROT:SETTING:END StoppingAccel -->

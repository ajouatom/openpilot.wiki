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
<!-- CARROT:AUTO:SOURCE facts="f363e69a4037a794b0541f3940d59096b8423f603e6a1f06e6f6a8ecc89b1530" semantic="8cf920bceda9af4842b28a0d610b27791e27425bd798ac75bc1decc6eb97aa48" review="current" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **종류:** 숫자
- **기본값:** `-50`
- **범위:** `-100` ~ `-50`
- **변경 단위:** `10`
- **메뉴:** 주행 제어 \> 크루즈·차간 \> 정차·재출발
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END StoppingAccel -->

<!-- CARROT:MANUAL:BEGIN StoppingAccel -->
<!-- CARROT:REVIEW reviewed-for="8cf920bceda9af4842b28a0d610b27791e27425bd798ac75bc1decc6eb97aa48" reviewed-at="2026-09-24T23:56:47+00:00" -->
<!-- CARROT:SECTION:BEGIN BEHAVIOR -->
### 동작

**높이면(덜 음수):** 감속 목표가 약해지고 일반적인 가속도 기준의 정지 진입이 늦어집니다.

**낮추면(더 음수):** 감속 목표가 강해지고 정지 진입이 빨라지며 정지 충격이 커질 수 있습니다. 이미 더 강한 감속 요청은 유지하고, 소프트홀드는 차종별 정지 유지 가속도를 사용합니다.
<!-- CARROT:SECTION:END BEHAVIOR -->

<!-- CARROT:SECTION:BEGIN USAGE -->
### 사용

변경은 주행 중에도 약 1초 안에 반영됩니다. 진행 중인 정지에서 목표를 약하게 바꿔도 이미 더 강해진 출력은 즉시 줄이지 않습니다.
<!-- CARROT:SECTION:END USAGE -->

<!-- CARROT:SECTION:BEGIN REFERENCE -->
### 참고

저장값에 0.01을 곱한 m/s²를 사용합니다. 제어에서도 설정 범위를 제한합니다. 순정 ACC 종방향 제어에는 직접 적용되지 않으며, CANFD 정지 재시도는 별도 설정 없이 유지됩니다. 저속 감속 중에는 거리·시간만으로 토글하지 않으며, 실제 속도 재상승 또는 감속 소실이 지속되는지 확인합니다. [정차·재출발 가이드](https://github.com/ajouatom/openpilot/blob/carrot-wip/docs/user/ko/cruise-gap.md#stop-resume)를 참고하세요.
<!-- CARROT:SECTION:END REFERENCE -->
<!-- CARROT:MANUAL:END StoppingAccel -->

<!-- CARROT:SETTING:END StoppingAccel -->

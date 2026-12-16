<!-- CARROT:GENERATED schema="1" locale="ko" group="CRUISE_STOPGO" param="StoppingAccel" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# 정지시작가속도x0.01(-50)

**메뉴:** 주행 제어 \> 크루즈·차간 \> 정차·재출발

---

<!-- CARROT:SETTING:BEGIN StoppingAccel -->
<a id="StoppingAccel"></a>

## 정지시작가속도x0.01(-50)

`StoppingAccel`

정지 진입 시 감속 강도를 조절함. -50은 -0.50m/s²에 해당함. -100에 가까울수록 강하게 감속함.

<!-- CARROT:AUTO:BEGIN StoppingAccel -->
<!-- CARROT:AUTO:SOURCE facts="14f3774f3243c53d8d567bac6212638d36598739f51f11efeb21e10c0fd23ded" semantic="d4114abf7f1596a74c3bc3332a6cb5893c1798dc528cea705ee80094d08c0378" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **종류:** 숫자
- **기본값:** `-50`
- **범위:** `-100` ~ `-50`
- **변경 단위:** `10`
- **메뉴:** 주행 제어 \> 크루즈·차간 \> 정차·재출발
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END StoppingAccel -->

<!-- CARROT:MANUAL:BEGIN StoppingAccel -->
<!-- CARROT:REVIEW reviewed-for="804fd76b953b107e414ad27b3ef47d2d75140f0fd06273972f700c8ec2f23490" reviewed-at="2026-10-10T09:34:34+00:00" -->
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

저장값에 0.01을 곱한 m/s²를 사용합니다. 제어에서도 설정 범위를 제한합니다. 순정 ACC 종방향 제어에는 직접 적용되지 않으며, 현대·기아 CANFD에서는 StopReq 첫 프레임부터 두 aReq를 0으로 보내고 자동 재시도는 하지 않습니다. 이 설정은 정지 진입 판단에 계속 사용하지만 StopReq 유지 중 최종 송신 가속도는 바꾸지 않습니다. 소프트홀드에도 이 예외를 적용합니다. [정차·재출발 가이드](https://github.com/ajouatom/openpilot/blob/carrot-wip/docs/user/ko/cruise-gap.md#stop-resume)를 참고하세요.
<!-- CARROT:SECTION:END REFERENCE -->
<!-- CARROT:MANUAL:END StoppingAccel -->

<!-- CARROT:SETTING:END StoppingAccel -->

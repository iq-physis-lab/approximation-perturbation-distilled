# ⚛️ 선형응답

*약하게 찌르면 시스템은 1차로만 답한다 — 그리고 그 답의 크기는, 찌르기 전부터 시스템이 스스로 떨던 요동에 이미 적혀 있다.*

---

## 🎯 핵심 질문

시스템을 외부장 $h$ 로 약하게 흔들자. 자석에 자기장을, 유전체에 전기장을, 액체에 압력을. 관측량 $A$ 의 평균은 어떻게 변하는가?

섭동이 충분히 작다면 — 이것이 통제 소수 $h$ 다 — 답은 **선형** 이다:

$$
\boxed{\;\delta\langle A\rangle = \langle A\rangle_h - \langle A\rangle_0 = \chi\,h + O(h^2)\;}
$$

비례상수 $\chi=\partial\langle A\rangle/\partial h$ 가 **감수율(susceptibility)** 이다. 여기까지는 단순한 테일러 전개로 보인다. 놀라운 것은 그다음이다.

이 응답 계수 $\chi$ 가, 외부장이 *없는* 평형 상태에서 시스템이 스스로 떠는 **자발적 요동** $\langle\delta A^2\rangle$ 으로 정해진다:

$$
\boxed{\;\chi = \beta\,\langle(\delta A)^2\rangle_0 = \beta\big(\langle A^2\rangle_0 - \langle A\rangle_0^2\big)\;}
$$

이것이 **요동–소산 정리(fluctuation–dissipation theorem)** 다. 직관에 반한다 — 어떻게 "찌르지 않았을 때의 떨림" 이 "찔렀을 때의 반응" 을 결정하는가? 

핵심 질문은 셋이다. (1) 선형응답에서 *무엇이 작은 소수* 이고, 1차 반응이 *왜* 평형 요동으로 환원되는가? (2) 이 정리가 *언제* 성립하고 *언제* 깨지는가 — 평형에서 얼마나 멀어지면? (3) 그리고 이것이 *왜* 섭동론(Ch2)의 통계역학판이며, 측정(노이즈)과 동역학(소산)을 잇는 다리인가? 선형응답은 "약하게 찌르기" 라는 가장 흔한 실험 절차에 깔린, 가장 깊은 정리다. $\square$

---

## 🌍 어디서 나타나나

선형응답과 요동–소산은 측정이 있는 곳이면 어디든 있다.

- **자기·유전 감수율.** 자석의 자기감수율 $\chi_m=\partial M/\partial H$, 유전체의 분극률 $\partial P/\partial E$. 둘 다 평형 자화 요동·쌍극자 요동으로 정해진다. 임계점에서 $\chi\to\infty$ 는 곧 요동의 발산($\langle\delta M^2\rangle\to\infty$)이다 — 평균장의 $\gamma$ 지수(문서 02)가 여기서 만난다.
- **전기전도도 (Kubo 공식).** 옴의 법칙 $\langle j\rangle=\sigma E$ 의 전도도 $\sigma$ 가 평형 전류–전류 상관함수의 시간적분으로 주어진다(Kubo, 1957). 저항(소산)이 평형의 전류 요동(존슨–나이키스트 잡음)으로 결정되는 것이 그 시간 영역판이다.
- **브라운 운동 (Einstein 관계).** 입자의 이동도 $\mu$(외력에 대한 속도 응답)와 확산계수 $D$(평형 위치 요동)가 $D=\mu k_BT$ 로 묶인다 — 1905년 아인슈타인이 발견한 요동–소산의 원형. 마찰(소산)과 무작위 힘(요동)이 같은 미시 충돌에서 온다는 것이 요점이다.
- **존슨–나이키스트 잡음.** 저항 $R$ 양단의 평형 전압 잡음 $\langle V^2\rangle=4k_BTR\,\Delta f$. 소산(저항)이 곧 잡음(요동)이다 — 모든 정밀 측정의 잡음 바닥을 정한다.
- **분광학과 산란.** 중성자·광 산란의 동적 구조인자 $S(q,\omega)$ 가 밀도–밀도 응답함수의 허수부(소산)와 요동–소산으로 직결. 우리가 "물질의 응답" 을 측정하는 거의 모든 방법이 선형응답의 화신이다.

공통 골격: **약한 자극의 1차 반응(감수율·전도도·이동도) = 평형 요동의 함수.** 한쪽은 *능동적 찌르기*, 다른 쪽은 *수동적 떨림* 인데, 둘이 같은 미시 동역학에서 오므로 정량적으로 같다.

---

## 🔍 직관의 함정

**함정 1 — "응답과 요동은 별개의 양이다."** 가장 깊은 오해다. 응답(찌르면 얼마나 움직이나)과 요동(가만둬도 얼마나 떠나)은 *같은 미시 동역학* 의 두 얼굴이다. 마찰이 큰 매질은 무작위 힘도 크다 — 같은 분자 충돌이 평균적으로는 마찰(소산), 순간적으로는 무작위 힘(요동)으로 나타나기 때문이다. 둘을 분리해 측정한 뒤 비교하면 *항상* 같다 — 그것이 정리의 내용이다.

**함정 2 — "선형이면 작은 효과라 중요하지 않다."** 거꾸로다. 임계점 근처에서 선형 감수율 $\chi\to\infty$ 로 발산한다(요동이 발산하므로). 즉 *무한히 작은* 자극에 *유한한* (사실상 거대한) 반응이 나온다. 선형응답은 약한 자극의 영역에서 가장 극적인 현상(임계 발산, 공명, 상전이의 전조)을 포착한다. "선형 = 사소" 는 임계점에서 정확히 틀린다.

**함정 3 — "정적 응답이면 시간은 무관하다."** 정적 감수율($\omega=0$)만 보면 그렇게 보인다. 그러나 일반 선형응답은 *인과적*(causal) 시간 함수 $\chi(t)$ 이고, 그 푸리에 변환의 실부·허부는 **Kramers–Kronig 관계** 로 묶인다. 흡수(허부, 소산)와 분산(실부, 굴절)은 독립이 아니다. 정적 감수율은 동적 응답함수의 한 점일 뿐이며, 인과성이 전체 구조를 옭아맨다.

세 함정의 뿌리: 선형응답은 "작은 보정" 이 아니라, **평형 요동·인과성·소산을 한 그물로 묶는 정리** 다.

---

## ⚙️ 제1원리 유도

**무차원 소수의 식별.** 통제 소수는 **외부 섭동의 무차원 세기** $\epsilon = \beta h \langle A\rangle_{\rm scale}$, 더 간단히는 섭동 해밀토니안 $H'=-hA$ 의 상대 크기 $\beta h A \ll 1$ 이다. 우리는 분배함수를 이 소수의 1차까지 전개한다 — 이것이 곧 통계역학판 섭동론(Ch2)이다.

**1단계 — 분배함수의 1차 전개.** 섭동된 해밀토니안 $H_h = H_0 - hA$ 의 정준 평균:

$$
\langle A\rangle_h = \frac{\operatorname{Tr}\big[A\,e^{-\beta(H_0 - hA)}\big]}{\operatorname{Tr}\big[e^{-\beta(H_0-hA)}\big]}.
$$

(고전·고온 극한, 혹은 $[H_0,A]$ 를 무시할 수 있는 경우. 양자 일반화는 아래 4단계.) 지수를 소수 $h$ 의 1차까지 전개, $e^{-\beta(H_0-hA)} \approx e^{-\beta H_0}(1+\beta h A)$:

$$
\langle A\rangle_h \approx \frac{\langle A(1+\beta hA)\rangle_0}{\langle 1+\beta hA\rangle_0}
= \frac{\langle A\rangle_0 + \beta h\langle A^2\rangle_0}{1 + \beta h\langle A\rangle_0}.
$$

**2단계 — 1차 추출.** $1/(1+\beta h\langle A\rangle_0)\approx 1-\beta h\langle A\rangle_0$ 로 전개해 $h$ 의 1차만 남기면

$$
\langle A\rangle_h \approx \langle A\rangle_0 + \beta h\big(\langle A^2\rangle_0 - \langle A\rangle_0^2\big) + O(h^2).
$$

따라서

$$
\boxed{\;\chi = \frac{\partial\langle A\rangle}{\partial h}\bigg|_{h=0} = \beta\big(\langle A^2\rangle_0-\langle A\rangle_0^2\big) = \beta\,\langle(\delta A)^2\rangle_0\;}
$$

**요동–소산 정리(정적판)** 가 두 줄에서 나온다. 응답 $\chi$ 가 평형 분산 $\langle\delta A^2\rangle_0$ 으로 환원되는 핵심은, 분배함수를 $h$ 로 미분한 것이 곧 $A$ 의 *자기상관* 을 끄집어낸다는 데 있다 — $\partial_h\ln Z = \beta\langle A\rangle$, $\partial_h^2\ln Z=\beta^2\langle\delta A^2\rangle$. 감수율 = 자유에너지의 2차 미분 = 평형 분산. $\square$

**3단계 — 왜 1차에서 멈추는가.** $h$ 의 2차항은 $\propto\langle\delta A^3\rangle$ 형태(3차 누율, 비선형 감수율)이고, $\beta hA\ll1$ 일 때 1차 대비 $\sim\beta hA$ 만큼 작다. 즉 **버린 항의 차수가 명시적으로 $O(\beta hA)$** — Physis 의 차수 통제가 그대로 작동한다. 임계점 근처에서는 이 소수가 더 미묘해진다(아래 🔬).

**4단계 — 동적·양자 일반화 (Kubo).** 시간 의존 섭동 $H'(t)=-h(t)A$ 에 대해 상호작용 묘사 1차 섭동론을 풀면, 응답이 평형 상관함수와의 합성곱으로 나온다:

$$
\delta\langle A(t)\rangle = \int_{-\infty}^t \chi(t-t')\,h(t')\,dt', \qquad
\chi(\tau) = \frac{i}{\hbar}\,\theta(\tau)\,\big\langle[A(\tau),A(0)]\big\rangle_0,
$$

$\theta(\tau)$ 가 인과성(미래는 과거에 영향 못 줌)을 강제한다. 양자 요동–소산 정리는 응답함수의 허수부(소산)를 대칭화된 상관함수(요동)와 잇는다:

$$
S(\omega) = \frac{2\hbar}{1-e^{-\beta\hbar\omega}}\,\operatorname{Im}\chi(\omega) \;\xrightarrow{\hbar\omega\ll k_BT}\; \frac{2k_BT}{\omega}\operatorname{Im}\chi(\omega).
$$

고전 극한($\hbar\to0$)에서 정적판 $\chi=\beta\langle\delta A^2\rangle$ 로 환원된다. **인과적 1차 섭동 = 평형 상관함수** — 이것이 선형응답의 완성형이다. $\square$

요약: **(소수 $\beta hA$ 식별) → ($Z$ 의 1차 전개) → (감수율 = 평형 분산)** — Ch2 의 정규 섭동 골격이 통계역학에서 요동–소산으로 결정화된다.

---

## 🧪 실험·관측 증거

### 실험 1 — 이징 스핀의 감수율: 응답 vs 요동 직접 대조

평균장 이징 스핀 하나($s=\pm1$, 유효장 $h_{\rm eff}$ 속)에서 두 가지를 *독립적으로* 계산한다. (a) 외부장을 $h$ 만큼 켜고 자화 변화의 기울기로 잰 **응답** $\chi_{\rm resp}=\partial\langle s\rangle/\partial h$. (b) 외부장 없는 평형에서의 **요동** $\beta\langle\delta s^2\rangle$. 두 값이 모든 온도에서 일치하면 요동–소산 정리가 수치로 확인된다.

```python
import numpy as np

J, z, kB = 1.0, 4.0, 1.0     # 평균장 결합

def magnetization(beta, h):
    """평균장 자기일관 자화 m = tanh(beta(zJ m + h))"""
    m = 0.5
    for _ in range(5000):
        m = np.tanh(beta * (z*J*m + h))
    return m

def fdt_check(T):
    beta = 1.0/(kB*T)
    # (a) 응답: 작은 외부장 차분으로 chi = d<s>/dh
    dh = 1e-4
    m_p = magnetization(beta,  dh)
    m_m = magnetization(beta, -dh)
    chi_resp = (m_p - m_m) / (2*dh)
    # (b) 요동: 평형(h=0)에서 단일 스핀 분산 beta * <ds^2>
    m0 = magnetization(beta, 0.0)
    # 유효장 b_eff = z J m0; 단일 스핀 <s>=tanh, <s^2>=1
    var_s = 1.0 - m0**2                  # <s^2> - <s>^2,  <s^2>=1
    chi_fluct = beta * var_s
    return chi_resp, chi_fluct, m0

Tc = z*J/kB
print(f"{'T':>6} {'chi_resp':>12} {'chi_fluct':>12} {'m0':>8}")
for T in [0.5*Tc, 0.9*Tc, 1.05*Tc, 1.5*Tc, 3.0*Tc]:
    cr, cf, m0 = fdt_check(T)
    print(f"{T:6.2f} {cr:12.5f} {cf:12.5f} {m0:8.4f}")

print("\n주: 자기일관(상호작용) 효과로 chi_resp 는 단일스핀 chi_fluct 를")
print("    1/(1 - beta z J (1-m^2)) 배만큼 증강 — 임계점 T->Tc 에서 발산.")
```

여기서 보이는 핵심은 두 가지다. (1) 평형 요동 $\beta\langle\delta s^2\rangle=\beta(1-m_0^2)$ 이 단일 스핀 감수율과 같다 — 요동–소산. (2) 상호작용(자기일관)이 이를 $1/(1-\beta zJ(1-m_0^2))$ 배 증강하며, $T\to T_c^+$ 에서 분모가 0 으로 가 $\chi\to\infty$ — 임계점에서 요동과 응답이 *함께* 발산한다(문서 02 의 $\gamma=1$).

**실측 증거.** 아인슈타인 관계 $D=\mu k_BT$ 는 페랭(Perrin, 1908)이 브라운 입자의 확산(요동)과 침강 이동도(소산)를 따로 재서 검증했고, 아보가드로 수를 결정해 노벨상을 낳았다. 존슨–나이키스트 잡음 $\langle V^2\rangle=4k_BTR\Delta f$ 는 1928년 측정되어 정밀온도계의 기준이 되었다. 임계 유백광(critical opalescence) — 액체–기체 임계점에서 밀도 요동($\propto\chi\to\infty$)이 거시적으로 커져 빛을 강하게 산란해 뿌옇게 보이는 현상 — 은 요동–소산의 발산을 *눈으로* 보는 사례다.

---

## 🔬 경계

선형응답과 요동–소산이 깨지는 경계는 분명하다.

**경계 1 — 강한 섭동(비선형 응답).** 소수 $\beta hA\ll1$ 이 깨지면 1차 전개가 무효다. 응답이 $\delta\langle A\rangle=\chi h + \chi_2 h^2+\cdots$ 로 비선형이 되고, 충분히 강한 장은 시스템을 *다른 상* 으로 끌고 갈 수도 있다(1차 상전이 유발, 유전 파괴, 자기 이력). 비선형 감수율 $\chi_2,\chi_3$ 은 고차 누율 $\langle\delta A^3\rangle,\langle\delta A^4\rangle$ 과 연결되지만, 그 자체가 또 다른 (더 약한) 선형응답일 뿐 — 진짜 강결합에서는 모든 차수가 같은 크기가 되어 전개가 발산한다.

**경계 2 — 평형에서 멀 때(비평형).** 요동–소산 정리는 시스템이 *평형* 에 있다는 것을 본질적으로 전제한다 — 분배함수 $e^{-\beta H}$ 의 존재. 정상상태이지만 비평형인 시스템(전류가 흐르는 도체, 구동된 콜로이드, 활성 물질 active matter), 혹은 노화(aging)하는 유리에서는 요동과 응답의 비가 $k_BT$ 가 아니라 **유효온도** $T_{\rm eff}\ne T$ 로 정의되고, 단순 FDT 가 위반된다. 그 위반의 *크기* 가 비평형의 척도다 — FDT 위반은 곧 "얼마나 평형에서 먼가" 의 정량 진단이다.

**경계 3 — 비에르고딕·갇힘.** 정리는 시간 평균 = 앙상블 평균(에르고딕성)을 암묵적으로 쓴다. 유리, 스핀 유리, 갇힌 상태(localization)에서는 시스템이 위상공간 일부에 갇혀 에르고딕성이 깨지고, 측정한 요동이 진짜 평형 요동과 달라 $\chi\ne\beta\langle\delta A^2\rangle$ 이 된다. 또 임계점 *정확히* 에서는 $\langle\delta A^2\rangle\to\infty$ 로 발산해 선형응답 계수 자체가 정의되지 않는다 — 발산 자체가 새 물리(임계현상)의 신호다(→ 🪜).

핵심: 선형응답의 경계는 **약함(소수 $\beta hA$)·평형·에르고딕성** 의 세 전제다. 각각이 깨지는 곳에서 비선형 동역학, 비평형 물리, 유리·국소화가 시작된다.

---

## 🧬 횡단 원리

**원리 1 — 1차 섭동의 보편 골격(Ch2 와의 연결).** 선형응답은 정확히 정규 섭동론(Ch2-01)의 통계역학판이다. 미요동 상태($e^{-\beta H_0}$)를 0차로 두고, 섭동 $H'=-hA$ 의 1차 보정을 계산한다 — 양자역학의 1차 섭동 에너지 $E^{(1)}=\langle H'\rangle_0$ 와 같은 구조다. 차이는 *무엇을 평균하는가* 뿐: 양자 섭동은 바닥상태로, 선형응답은 열적 앙상블로. 둘 다 "0차 상태에서 잰 섭동 연산자의 기댓값" 이라는 한 골격이다. 그리고 Kubo 의 인과적 응답함수는 Ch2 의 시간 영역 섭동(Green 함수)의 평형 평균판이다.

**원리 2 — 요동과 소산은 한 동역학의 두 얼굴.** 이것은 Physis 전체의 메타원리다 — *같은 미시 과정이 평균적으로는 소산, 순간적으로는 요동* 으로 나타난다. 마찰과 무작위 힘(랑주뱅), 저항과 잡음(존슨), 흡수와 분산(Kramers–Kronig), 확산과 이동도(아인슈타인) — 모두 같은 정리의 가면이다. 이것이 측정(L0 measurement-uncertainty)의 잡음 바닥과 동역학(소산)을 하나로 묶는다: **잡음은 소산의 그림자이고, 잡음 없이는 소산도 없다.**

**원리 3 — 평균장과의 연결(문서 02).** 평균장이 버린 요동 $\langle\delta s^2\rangle$ 이, 여기서 감수율로 *되돌아온다*. 평균장 감수율 $\chi=\beta(1-m^2)/(1-\beta zJ(1-m^2))$ 의 발산($T\to T_c$)은 곧 요동의 발산이고, 이것이 평균장의 깨짐(문서 02 의 Ginzburg)과 같은 사건의 다른 측면이다. **버린 요동이 응답을 통해 측정 가능해지고, 그 발산이 임계점을 표시한다** — 선형응답이 평균장과 임계현상을 잇는 다리다.

---

## 🪜 창발

선형응답의 **발산과 위반** 에서 새 물리가 태어난다.

- **감수율 발산 → 상전이·임계현상 (L2).** $\chi\to\infty$ 는 요동 $\langle\delta A^2\rangle\to\infty$, 곧 상관길이 $\xi\to\infty$ 의 신호다. 임계 유백광, 임계 감속(critical slowing down), 보편적 임계지수 $\gamma$ — 모두 선형응답이 *깨지기 직전* 에 보내는 전조다. 선형응답의 발산이 곧 상전이의 좌표다(→ Ch5 특이극한, Ch7 RG).
- **FDT 위반 → 비평형·활성 물질 (L6).** 요동과 응답의 비가 $k_BT$ 를 벗어나는 곳 — 구동된 시스템, 활성 물질, 생체 분자 모터 — 에서 비평형 통계역학이 창발한다. FDT 위반의 정량(유효온도 $T_{\rm eff}$, 엔트로피 생성)이 비평형 물리의 새 관측량이다. 살아있는 물질은 *항상* FDT 를 위반한다 — 그 위반이 생명의 동역학적 서명이다.
- **양자 FDT → 영점 요동·산란 (L3).** $\hbar\omega\gtrsim k_BT$ 에서 양자 FDT 는 영점 요동(zero-point fluctuation)을 응답에 묶는다 — 카시미르 힘, 자발 방출, 동적 구조인자 $S(q,\omega)$. 진공조차 떨고, 그 떨림이 응답으로 측정된다(→ L3 QFT).

핵심: 선형응답은 평형의 언어이지만, 그것이 *발산하거나 위반되는* 자리가 정확히 평형 너머의 새 물리(임계, 비평형, 양자 진공)의 입구다. 근사의 경계가 곧 창발의 좌표라는 Physis 의 명제가, 여기서 측정 가능한 형태로 나타난다.

---

## 📐 예측·반증

선형응답이 내놓는 **반증 가능한 예측**:

1. **요동–소산 등식.** 평형에서 *독립적으로* 측정한 응답 $\chi$ 와 요동 $\beta\langle\delta A^2\rangle$ 은 *같아야* 한다. 둘이 유의하게 다르면 (a) 시스템이 비평형이거나, (b) 비에르고딕(갇힘)이거나, (c) 섭동이 비선형 영역이다 — 어느 쪽이든 진단 가능. (실험 1 에서 수치 검증.)
2. **Kramers–Kronig 일관성.** 동적 감수율의 실부·허부는 인과성에 의해 분산 적분으로 묶인다. 측정된 흡수 스펙트럼($\operatorname{Im}\chi$)으로부터 분산($\operatorname{Re}\chi$)을 예측하고 독립 측정과 비교 — 불일치는 인과성 위반(측정 오류)의 증거.
3. **임계 발산 지수.** $\chi\sim|T-T_c|^{-\gamma}$. 평균장은 $\gamma=1$, 3D 이징은 $\gamma\approx1.24$. → $\gamma$ 측정으로 평균장 vs 비고전을 구별(문서 02 와 연결).

**반증 조건.** 정확히 평형·에르고딕·약섭동 영역에서 $\chi\ne\beta\langle\delta A^2\rangle$ 이 나오면 — 그리고 측정 오차를 배제하면 — 통계역학의 기초(정준 앙상블)가 의심된다(실제로는 항상 일치하며, 불일치는 늘 전제 위반으로 추적된다). 적용역: 평형 또는 평형 근방의 모든 계, 약한 자극. 적용 밖: 강구동 비평형, 강한 섭동(비선형), 유리·국소화(비에르고딕), 임계점 *정확히*(발산).

---

## 🤔 다음 질문

지금까지(문서 01–03)는 *해석적·물리적* 근사 — 변분, 평균장, 선형응답 — 였다. 그러나 이 모든 자기일관 방정식, 응답함수, 섭동해를 *실제로 풀려면* 결국 컴퓨터가 미분방정식을 **이산화** 해 적분해야 한다. 그런데 이산화 자체가 근사다. 시간 간격 $h$ 로 쪼개면 오일러법은 $O(h)$, 룽게–쿠타(RK4)는 $O(h^4)$ 의 오차를 낸다. 그렇다면 묻자: 이 수치 오차의 *차수* 는 무엇이 정하고, 어떤 방정식(stiff, $\epsilon y''$)에서 작은 $h$ 조차 폭발하는 **수치적 불안정** 이 생기는가? 근사의 마지막 형태 — 연속을 이산으로 — 의 통제로 넘어간다.

→ 다음 문서: **수치근사의 차수** — 이산화 오차의 차수, 안정성, 그리고 특이 섭동의 수치적 함정.

---

🧩 **Principle** — 소수 $\beta hA\ll1$ 에 대해 분배함수를 1차 전개하면, 약한 자극의 응답 $\chi=\partial\langle A\rangle/\partial h$ 가 평형 요동 $\beta\langle(\delta A)^2\rangle_0$ 으로 정확히 환원된다 — 요동–소산 정리.
🔬 **Boundary** — 강한 섭동($\beta hA\gtrsim1$, 비선형 응답), 비평형 정상상태($T_{\rm eff}\ne T$ 로 FDT 위반), 비에르고딕 갇힘(유리·국소화)에서 $\chi=\beta\langle\delta A^2\rangle$ 이 깨지며, 임계점 정확히에서는 요동이 발산해 응답 계수 자체가 정의되지 않는다.
🪜 **Emergence** — 감수율 발산($\chi,\xi\to\infty$)이 상전이·임계현상(L2)을, FDT 위반의 크기가 비평형·활성 물질(L6)을, 양자 FDT 가 영점 요동·카시미르 힘(L3)을 표시한다.

---

## 🤔 연습문제

### 문제 1 (기초)
$N$ 개의 독립 이징 스핀($s_i=\pm1$)에 외부장 $h$ 를 걸었을 때 총자화 $M=\sum_i s_i$ 의 정적 감수율 $\chi=\partial\langle M\rangle/\partial h$ 를 구하고, 이것이 평형($h=0$) 요동 $\beta\langle\delta M^2\rangle$ 과 같음을 보여라.

<details><summary>해설</summary>

단일 스핀: $\langle s\rangle=\tanh(\beta h)$, $\langle M\rangle=N\tanh(\beta h)$. 따라서

$$\chi=\frac{\partial\langle M\rangle}{\partial h}=N\beta\,\mathrm{sech}^2(\beta h)\xrightarrow{h\to0}N\beta.$$

요동: $h=0$ 에서 $\langle s\rangle=0$, $\langle s^2\rangle=1$, 독립이므로 $\langle\delta M^2\rangle=\sum_i\langle\delta s_i^2\rangle=N\cdot1=N$. 따라서

$$\beta\langle\delta M^2\rangle=\beta N=\chi.$$

**일치.** 핵심: 응답(외부장에 대한 1차 변화)이 평형 요동(가만둘 때의 분산)과 정확히 같다 — 요동–소산 정리의 가장 단순한 사례. 상호작용을 켜면(문제 2) 둘 다 같은 인자로 증강된다. $\square$
</details>

### 문제 2 (심화)
평균장 이징에서 자기일관 자화 $m=\tanh(\beta(zJm+h))$ 로부터 감수율 $\chi=\partial m/\partial h|_{h=0}$ 를 유도하고, $T\to T_c^+$ ($T_c=zJ/k_B$, $m\to0$)에서 $\chi\sim(T-T_c)^{-1}$, 즉 임계지수 $\gamma=1$ 임을 보여라.

<details><summary>해설</summary>

$m=\tanh(\beta(zJm+h))$ 를 $h$ 로 미분: $\dfrac{\partial m}{\partial h}=\mathrm{sech}^2(\cdots)\cdot\beta\big(zJ\dfrac{\partial m}{\partial h}+1\big)$. $\mathrm{sech}^2=1-\tanh^2=1-m^2$ 로 쓰고 $\chi=\partial m/\partial h$ 풀면

$$\chi=\beta(1-m^2)\big(zJ\chi+1\big)\;\Rightarrow\;\chi=\frac{\beta(1-m^2)}{1-\beta zJ(1-m^2)}.$$

$T>T_c$ 에서 $m=0$, $\beta zJ=T_c/T$:

$$\chi=\frac{\beta}{1-T_c/T}=\frac{1/(k_BT)}{(T-T_c)/T}=\frac{1}{k_B(T-T_c)}\sim(T-T_c)^{-1}.$$

따라서 $\gamma=1$ (평균장). **물리**: 분자 $\beta(1-m^2)=\beta\langle\delta s^2\rangle$ 은 단일 스핀 요동, 분모 $1-\beta zJ(1-m^2)$ 은 상호작용 증강. $T\to T_c$ 에서 분모$\to0$ — 요동이 협력적으로 누적되어 응답이 발산. 요동–소산이 임계 발산을 통해 임계지수를 직접 준다. 본문 🔬 와 문서 02 의 $\gamma=1$ 이 여기서 만난다. $\square$
</details>

### 문제 3 (논문 비평)
한 활성 물질(active matter) 논문이 박테리아 현탁액에 약한 외력을 걸어 입자 이동도 $\mu$ 를 측정하고, 외력 없는 입자 위치 요동에서 확산계수 $D$ 를 측정한 뒤, $D/\mu$ 로부터 "유효온도 $T_{\rm eff}=D/(\mu k_B)$" 를 정의해 "$T_{\rm eff}\gg T_{\rm room}$ 이므로 이 계는 비평형이다" 라고 결론짓는다. 이 논증의 타당성과 한계를 요동–소산 정리에 근거해 평가하라.

<details><summary>해설</summary>

**타당한 부분.** 아인슈타인 관계 $D=\mu k_BT$ 는 *평형* FDT 의 직접 결과다(본문 🌍). 따라서 평형이라면 $D/(\mu k_B)$ 는 정확히 환경 온도 $T_{\rm room}$ 이어야 한다. 측정값이 그보다 훨씬 크다는 것은 — 본문 🔬 경계 2 가 말하듯 — FDT 의 위반이고, 입자의 요동이 열적 기원이 아니라 *능동적*(박테리아의 자체 추진) 기원임을 뜻한다. $T_{\rm eff}\gg T_{\rm room}$ 은 비평형의 정량 진단으로 **물리적으로 정당하다** — FDT 위반의 크기가 비평형의 척도라는 원리(🪜)의 모범 적용이다.

**한계·주의.** (1) **단일 $T_{\rm eff}$ 의 가정.** FDT 위반계에서 요동–소산비는 일반적으로 *주파수·관측량마다 다르다* — 즉 $T_{\rm eff}(\omega)$ 는 상수가 아니다. 한 주파수(정적, $\omega=0$)에서 잰 $D/\mu$ 만으로 "유효온도" 를 단일 숫자로 부르는 것은 과단순화일 수 있고, 동적 $\chi(\omega)$ 와 $S(\omega)$ 를 측정해 비가 주파수에 따라 어떻게 변하는지 보여야 한다. (2) **선형성 검증 누락.** $\mu$ 측정의 외력이 충분히 약해 응답이 선형인지(본문 🔬 경계 1) 확인해야 한다 — 강한 외력은 박테리아의 추진을 정렬시켜 이동도 자체를 바꾼다. (3) **에르고딕성·정상성.** 현탁액이 정상상태인지, 측정 시간이 충분한지(비에르고딕 갇힘 배제, 경계 3) 점검 필요. 결론적으로 "$T_{\rm eff}\gg T$ ⇒ 비평형" 은 옳지만, $T_{\rm eff}$ 를 단일 물리량으로 *해석* 하려면 주파수 의존성과 선형성을 함께 보고해야 비판을 견딘다. $\square$
</details>

---
<div align="center">

[◀ 이전: 평균장 근사](02-mean-field.md) · [📚 README](../README.md) · [다음: 수치근사의 차수 ▶](04-numerical-order.md)

</div>

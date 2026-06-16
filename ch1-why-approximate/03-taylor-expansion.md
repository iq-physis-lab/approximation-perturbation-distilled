# ⚛️ 테일러 전개의 물리

*"$\sin\theta \approx \theta$ 는 게으름이 아니라 국소 선형화다 — 그리고 다음 차수 $-\theta^3/6$ 이야말로 진자가 등시성을 잃고 anharmonic 해지는 물리의 출발점이다."*

---

## 🎯 핵심 질문

물리학의 거의 모든 "단순한 경우"는 같은 한 가지 조작에서 나온다 — **함수를 동작점 근처에서 멱급수로 펼치고, 앞 몇 항만 남기는 것.** $\sin\theta \approx \theta$, $\sqrt{1+x} \approx 1 + x/2$, $e^x \approx 1+x$, 퍼텐셜 $V(x) \approx V(x_0) + \tfrac12 V''(x_0)(x-x_0)^2$. 이 조작이 테일러 전개다.

이 문서의 핵심 질문은 이것이다.

> **왜 국소 선형화(테일러 1차)가 거의 모든 물리의 출발점인가? 다음 차수항은 *무엇을 의미*하며 — 단순한 보정인가, 아니면 새로운 물리(비등시성·anharmonicity)인가? 그리고 이 전개는 *어디서* 깨지는가(수렴 반경·특이점)?**

핵심 답: 미분 가능한 함수는 충분히 작은 영역에서 항상 선형으로 보인다 — 이것이 1차 근사가 보편적인 이유다. 그러나 **다음 차수항이 종종 본질적 물리를 담는다.** 진자의 $-\theta^3/6$ 은 단순 보정이 아니라, 주기가 진폭에 의존하는 **비등시성**과 진동수 자체가 진폭에 따라 이동하는 **anharmonicity**의 근원이다. 그리고 전개는 가장 가까운 특이점까지의 거리, 즉 **수렴 반경** 안에서만 유효하다.

---

## 🌍 어디서 나타나나

테일러 전개는 물리의 "작은 진동·작은 변화" 거의 전부의 뼈대다.

- **모든 안정 평형의 작은 진동.** 임의 퍼텐셜 $V(x)$ 의 안정점 $x_0$ 근처: $V(x) \approx V_0 + \tfrac12 k(x-x_0)^2$ ($k=V''(x_0)$). 1차 도함수는 0(평형), 2차항이 조화 진동자를 준다. **모든 진동이 작은 진폭에서 조화 진동인 이유**가 바로 이 보편적 2차 전개다.
- **진자.** $\sin\theta = \theta - \theta^3/6 + \cdots$ → 작은 진동 $\theta'' + \omega_0^2\theta = 0$.
- **상대론적 에너지.** $E = mc^2/\sqrt{1-v^2/c^2} = mc^2 + \tfrac12 mv^2 + \tfrac38 m v^4/c^2 + \cdots$ — 정지에너지 + 뉴턴 운동에너지 + 상대론 보정.
- **광학.** $\sin\theta \approx \theta$ 가 근축(paraxial) 근사 — 렌즈 공식의 출발점. 다음 차수가 구면수차(aberration).
- **결정 격자.** 원자간 퍼텐셜의 3차항이 **열팽창**의 원인 — 조화(2차)만으로는 격자가 팽창하지 않는다. anharmonicity가 본질이다.
- **분자 진동.** Morse 퍼텐셜의 anharmonic 항이 진동 에너지 준위 간격을 불균등하게 만든다(분광학으로 측정됨).

패턴: **1차/2차 전개는 "이상적 단순 경우"를, 다음 차수는 "실제 세계의 핵심 효과"를 준다.** 열팽창·수차·anharmonicity는 모두 버려진 다음 차수에서 산다.

---

## 🔍 직관의 함정

**함정 1 — "다음 차수는 그냥 작은 보정일 뿐."**

조화 진동자만 보면 진동수는 진폭과 무관하다(등시성). 그러나 3차 anharmonic 항을 넣는 순간, 진동수가 진폭에 의존하기 시작한다 — 이것은 *정도의 차이*가 아니라 *질적으로 새로운 현상*이다. 열팽창은 anharmonic 항이 없으면 **0**이다(조화 격자는 팽창하지 않는다). **다음 차수가 0이냐 아니냐가 어떤 물리의 존재 자체를 결정**한다.

**함정 2 — "테일러 급수는 항상 함수로 수렴한다."**

거짓이다. 두 가지 방식으로 깨진다. (a) **수렴 반경 유한:** $\tfrac{1}{1+x^2} = 1 - x^2 + x^4 - \cdots$ 는 $|x|<1$ 에서만 수렴한다 — 함수는 실수 전체에서 매끄러운데도! 복소평면의 특이점 $x = \pm i$ 가 반경을 1로 묶는다. (b) **C무한대인데 테일러 급수가 함수를 표현하지 못함:** $f(x) = e^{-1/x^2}$ ($f(0)=0$)는 원점에서 모든 도함수가 0이라 테일러 급수가 항등적으로 0이지만 함수는 0이 아니다. **이 $e^{-1/x^2}$ 가 비섭동 효과(Ch4)의 원형**이다.

**함정 3 — "전개점은 아무 데나 잡아도 된다."**

진자를 $\theta = \pi$(거꾸로 선 불안정 평형) 근처에서 전개하면 $\sin\theta = -(\theta-\pi) + \cdots$ — 부호가 반대라 $\theta'' = +\omega_0^2(\theta-\pi)$, 즉 **지수적으로 발산**하는 운동이 된다. 같은 함수라도 전개점이 안정점이냐 불안정점이냐에 따라 물리가 정반대다. **전개점 선택이 물리의 절반이다.**

---

## ⚙️ 제1원리 유도

진자의 주기 보정 $T = T_0(1 + \tfrac{1}{16}\theta_0^2 + \cdots)$ 를, **무차원 소수 $\theta_0$ 의 차수별 전개**로 끝까지 유도하자.

**1단계 — 소수와 전개.** 무차원 진자 $\ddot\theta + \sin\theta = 0$. 소수는 진폭
$$
\boxed{\;\varepsilon \equiv \theta_0^2 \ll 1\;}
$$
$\sin\theta = \theta - \tfrac{\theta^3}{6} + O(\theta^5)$ 를 대입:
$$
\ddot\theta + \theta = \frac{\theta^3}{6} + O(\theta^5).
$$

**2단계 — Poincaré–Lindstedt: 변형된 시간.** 순진하게 $\theta = \theta_0\cos t + \cdots$ 로 전개하면 다음 장의 영년항이 나타나 발산한다. 이를 막으려면 **진동수 자체가 보정**됨을 받아들여야 한다. 변형된 시간 $\tau = \omega t$ 와 $\omega = 1 + \varepsilon\omega_1 + \cdots$ 를 도입($' = d/d\tau$):
$$
\omega^2\theta'' + \theta = \frac{\theta^3}{6}.
$$
해와 진동수를 동시에 전개:
$$
\theta(\tau) = \theta_0\big(\theta^{(0)} + \varepsilon\,\theta^{(1)} + \cdots\big), \qquad \omega^2 = 1 + \varepsilon\,\alpha_1 + \cdots
$$
(여기서 진폭 $\theta_0$ 를 따로 빼고 $\theta^{(0)} = \cos\tau$ 로 정규화.)

**3단계 — 차수별 분리.**

$O(\varepsilon^0)$:
$$
\theta^{(0){\prime\prime}} + \theta^{(0)} = 0 \;\Rightarrow\; \theta^{(0)} = \cos\tau.
$$
이것이 **국소 선형화 — 조화 진동.** 등시적($\omega=1$, 진폭 무관).

$O(\varepsilon^1)$: 변형된 시간 방정식 $\omega^2\theta'' + \theta = \tfrac16\theta^3$ 에 $\omega^2 = 1 + \varepsilon\alpha_1$ 과 $\theta = \cos\tau + \cdots$ 를 대입한다. $\omega^2\theta''$ 의 $\varepsilon$ 차수 기여는 $\alpha_1\,\theta^{(0){\prime\prime}} = \alpha_1(-\cos\tau) = -\alpha_1\cos\tau$ 이고, 이를 좌변에서 우변으로 옮기면 $+\alpha_1\cos\tau$ 가 된다. 또 $\theta^3 = \theta_0^3\cos^3\tau$, $\cos^3\tau = \tfrac34\cos\tau + \tfrac14\cos3\tau$. 무차원 $\varepsilon=\theta_0^2$ 로 차수를 맞추면 $\theta^{(1)}$ 방정식:
$$
\theta^{(1){\prime\prime}} + \theta^{(1)} = \alpha_1\cos\tau + \frac{1}{6}\left(\frac34\cos\tau + \frac14\cos3\tau\right).
$$
우변의 $\cos\tau$ 항은 **공명 forcing** — 좌변 연산자 $(d^2/d\tau^2 + 1)$ 의 고유진동수와 일치 — 이를 그대로 두면 특수해가 $\propto\tau\sin\tau$ 로 발산한다(영년항).

**4단계 — 가용성 조건(solvability).** 영년항이 생기지 않으려면 $\cos\tau$ 계수가 0이어야 한다:
$$
\alpha_1 + \frac{1}{6}\cdot\frac34 = 0 \;\Rightarrow\; \alpha_1 = -\frac{1}{8}.
$$
따라서 $\omega^2 = 1 - \tfrac18\theta_0^2 + \cdots$, 즉
$$
\omega = \sqrt{1 - \tfrac18\theta_0^2} = 1 - \frac{1}{16}\theta_0^2 + \cdots
$$
진동수가 진폭에 따라 *느려진다* — 비등시성의 직접적 표현이다.

**5단계 — 주기.** $T = 2\pi/\omega = 2\pi\left(1 - \tfrac{1}{16}\theta_0^2\right)^{-1} = 2\pi\left(1 + \frac{1}{16}\theta_0^2 + \cdots\right)$. 차원을 되돌리면
$$
\boxed{\;T = \frac{2\pi}{\omega_0}\left(1 + \frac{1}{16}\theta_0^2 + \frac{11}{3072}\theta_0^4 + \cdots\right).\;}
$$
**다음 차수 $\tfrac{1}{16}\theta_0^2$ 의 물리적 의미가 명확하다 — 진폭이 클수록 주기가 길어진다(비등시성).** 이것은 보정이 아니라 갈릴레오의 등시성이 깨지는 *새로운 물리*다. $\cos3\tau$ 항(공명이 아닌)은 $\theta^{(1)} = -\tfrac{1}{192}\cos3\tau$ 로 풀려, 운동에 3배음(third harmonic)을 더한다 — anharmonicity의 직접 신호다. $\square$

---

## 🧪 실험·관측 증거

진동수 보정 $-\tfrac{1}{16}\theta_0^2$ 와 3배음을 sympy로 자동 유도하고, scipy 수치해로 비등시성을 직접 관측하자.

### 실험 1 — sympy로 Poincaré–Lindstedt 진동수 보정 자동 도출

```python
import sympy as sp

tau, eps = sp.symbols('tau epsilon', positive=True)
a1 = sp.symbols('alpha1')            # ω² = 1 + ε α1 + ...

# 진자 ω²θ'' + θ - θ³/6 = 0, ω²=1+ε α1.  ω²θ'' 전개에서 θ0''=-cosτ 이므로
# ε¹ 방정식:  θ1'' + θ1 = +α1 cos τ + (1/6) cos³τ   (θ0²=ε 로 차수 맞춤, 진폭 정규화)
#   cos³τ = (3/4)cosτ + (1/4)cos3τ  (삼중각 공식)
rhs = a1*sp.cos(tau) + sp.Rational(1,6)*sp.cos(tau)**3

# cos τ (공명) 성분을 Fourier 사영으로 추출 → 가용성 조건: 그 진폭 = 0
#   (1/π)∫₀²π rhs·cosτ dτ = cos τ 성분의 진폭
resonant = sp.integrate(rhs*sp.cos(tau), (tau, 0, 2*sp.pi)) / sp.pi
sol_a1 = sp.solve(sp.Eq(sp.simplify(resonant), 0), a1)[0]
print("가용성 조건 → α1 =", sol_a1)            # -1/8

# ω = sqrt(1 + ε α1) 를 ε로 전개 → 진동수 보정
omega = sp.sqrt(1 + eps*sol_a1)
omega_series = sp.series(omega, eps, 0, 2).removeO()
print("ω =", omega_series, "   (ε=θ0² → 1 - θ0²/16, 진동수가 느려짐)")

# 주기 T = 2π/ω 전개 → 1/16 계수
T = 2*sp.pi/omega
T_series = sp.series(T, eps, 0, 2).removeO()
print("T/ (2π) =", sp.expand(T_series/(2*sp.pi)), "  → 보정계수 +1/16 (주기 길어짐)")
```

sympy는 가용성 조건에서 $\alpha_1 = -1/8$, 진동수 $\omega = \sqrt{1 - \tfrac18\theta_0^2} = 1-\tfrac1{16}\theta_0^2$(느려짐), 주기 보정 $+\tfrac{1}{16}\theta_0^2$(길어짐)를 자동으로 내놓는다. 손 유도가 검증된다.

### 실험 2 — scipy로 비등시성 직접 관측

```python
import numpy as np
from scipy.integrate import solve_ivp
import matplotlib.pyplot as plt

def pendulum(t, y):
    return [y[1], -np.sin(y[0])]

def measure_period(theta0, t_max=200):
    # 정지 상태에서 θ0 로 출발, 첫 한 주기 측정 (영점 통과 간격 ×2)
    sol = solve_ivp(pendulum, [0, t_max], [theta0, 0.0],
                    rtol=1e-11, atol=1e-13, dense_output=True, max_step=0.01)
    t = np.linspace(0, t_max, 200000)
    th = sol.sol(t)[0]
    # 부호 변화(영점 통과) 시각 찾기
    zc = np.where(np.diff(np.sign(th)))[0]
    if len(zc) >= 2:
        # 선형 보간으로 영점 시각 정밀화
        def zt(i):
            t0,t1 = t[i],t[i+1]; y0,y1 = th[i],th[i+1]
            return t0 - y0*(t1-t0)/(y1-y0)
        return 2*(zt(zc[1]) - zt(zc[0]))   # 반주기 ×2
    return np.nan

theta0s = np.linspace(0.1, 2.0, 20)
T_num = np.array([measure_period(th) for th in theta0s])
T_approx = 2*np.pi*(1 + theta0s**2/16)                 # 1차 보정
T_approx2 = 2*np.pi*(1 + theta0s**2/16 + 11*theta0s**4/3072)

print(f"{'θ0':>6} {'T_수치':>10} {'T_1차근사':>12} {'T_2차근사':>12}")
for th, tn, ta, ta2 in zip(theta0s[::4], T_num[::4], T_approx[::4], T_approx2[::4]):
    print(f"{th:6.2f} {tn:10.5f} {ta:12.5f} {ta2:12.5f}")

print("\n해석: 주기가 진폭과 함께 증가(비등시성). 1차근사 1+θ0²/16 이")
print("작은 각에서 정확히 일치, 큰 각에서 2차항(11/3072)θ0⁴ 가 필요해짐.")
```

수치 측정된 주기가 $2\pi(1 + \theta_0^2/16)$ 와 작은 각에서 정밀히 일치하고, 진폭이 커지면 $\theta_0^4$ 항이 필요해진다 — 비등시성이 눈으로 확인된다. 실험적으로도 정밀 진자(역사적으로 시계 제작자들이 씨름한 문제)에서 이 보정은 확증되었으며, 분자 분광학의 anharmonic 진동 준위, 결정의 열팽창 계수가 모두 다음 차수항의 직접 증거다.

---

## 🔬 경계

테일러 전개의 **붕괴 모드**는 명확하다 — 수렴 반경과 특이점.

**붕괴 모드 1 — 수렴 반경 유한.** 진자 주기 급수 $T = T_0(1 + \tfrac{1}{16}\theta_0^2 + \cdots)$ 는 $\theta_0 \to \pi$(분리점)에서 $T\to\infty$ 로 발산한다. 멱급수의 수렴 반경은 $\theta_0 = \pi$ 에서 끝난다 — 그 너머는 진동이 아니라 회전 운동이며, 같은 급수로 표현 불가능하다. **수렴 반경은 복소평면에서 가장 가까운 특이점까지의 거리로 정해진다**(Cauchy–Hadamard). 함수가 실축에서 아무리 매끄러워도, 복소 특이점이 반경을 묶는다.

**붕괴 모드 2 — 비해석적 점($e^{-1/\theta^2}$형).** 더 깊은 붕괴는 함수가 무한히 매끄러운데도 테일러 급수가 함수를 표현하지 못하는 경우다:
$$
f(\varepsilon) = e^{-1/\varepsilon}, \qquad f^{(n)}(0) = 0 \;\forall n.
$$
이 함수의 테일러 급수는 항등적으로 0이지만 $f \neq 0$. **모든 차수에 보이지 않는 이 항이 바로 비섭동 효과** — 양자 터널링 확률 $\sim e^{-1/\hbar}$, 인스탄톤 — 이며, 섭동 급수가 원리적으로 놓치는 물리다(Ch4). 테일러 전개의 가장 본질적 경계다.

진단 기준: **급수의 계수가 $n!$ 처럼 빨리 자라면 수렴 반경 0(점근급수)을 의심하고, 실축에서 매끄러운데 어떤 효과가 안 잡히면 $e^{-1/\varepsilon}$형 비섭동 항을 의심하라.**

---

## 🧬 횡단 원리

국소 선형화는 Physis 전 레이어에서 반복된다.

- **모든 작은 진동(L1).** 임의 퍼텐셜의 2차 전개가 조화 진동자를 준다 — 이것이 "왜 세상에 조화 진동이 흔한가"의 답이다. oscillations-waves-distilled의 출발점.
- **정규화군 선형화(L2).** RG 변환의 고정점 근처 선형화가 임계지수를 준다. 고정점 주변 테일러 1차의 고유값이 곧 보편 임계지수 — 국소 선형화가 보편성을 낳는다.
- **장이론 섭동(L3).** 작용을 결합상수로 테일러 전개한 것이 파인만 다이어그램 급수다. 그 급수가 발산(점근급수)하고 비섭동 인스탄톤($e^{-1/g}$)을 놓치는 것은 본문 🔬 경계의 직접 연장이다.
- **다음 차수 = 새 물리(전 레이어).** anharmonicity가 열팽창을, 상대론 보정이 세차운동(수성 근일점)을, 비선형 광학이 고조파 생성을 낳듯 — **다음 차수항이 새 현상의 자리**라는 패턴이 모든 레이어에서 반복된다.

관통 원리: **1차는 보편적 단순함을, 다음 차수는 개별적 풍부함을 준다.** 무엇을 1차에서 버렸는지가 어떤 풍부함을 잠시 미뤘는지를 말해준다.

---

## 🪜 창발

테일러 전개의 다음 차수와 그 경계에서 새 물리가 창발한다.

- **anharmonicity → 열팽창·열전도(L2).** 조화 격자는 팽창하지 않고 무한 열전도를 가진다. 3차 anharmonic 항이 비로소 유한 열팽창과 유한 열전도(phonon 산란)를 창발시킨다 — 다음 차수가 거시 열물성의 존재 조건이다.
- **약한 비선형 → 카오스(L1).** 진동수의 진폭 의존성(비등시성)은 KAM 정리에서 비축퇴(non-degeneracy) 조건의 핵심이며, 공명 중첩을 통해 카오스로 가는 길을 연다.
- **$e^{-1/\varepsilon}$ → 터널링·구속(L3).** 테일러 급수가 놓치는 비섭동 항이, 양자 터널링·순간자(instanton)·QCD 구속처럼 섭동으로 도달 불가능한 현상을 창발시킨다. **전개의 가장 깊은 경계가 가장 깊은 창발과 만난다.**

요약: 버려진 다음 차수와 보이지 않는 비섭동 항 — 테일러 전개가 *남기지 않은 것* — 이 위 레이어의 새 물리를 담는다.

---

## 📐 예측·반증

**예측 1.** 임의 안정 퍼텐셜의 작은 진동은 진폭이 충분히 작으면 등시적(조화)이며, 진동수 $\omega_0 = \sqrt{V''(x_0)/m}$. **반증 조건:** 작은 진폭 극한에서 진동수가 진폭에 의존하면, 평형점이 비조화적($V''=0$)이거나 측정 오차다.

**예측 2.** 진자 주기의 선도 비등시 보정은 $\Delta T/T_0 = \tfrac{1}{16}\theta_0^2$. 운동에 3배음 성분이 진폭 $\propto\theta_0^3$ 로 나타난다. **반증 조건:** 정밀 측정에서 계수가 $1/16$ 이 아니거나, 3배음의 진폭 의존성이 $\theta_0^3$ 가 아니면 전개가 틀렸다.

**예측 3(적용역).** 급수는 수렴 반경 $|\theta_0| < \pi$ 안에서만 유효하다. $\theta_0\to\pi$ 에서 주기는 로그 발산한다. **적용역 경계 명시.**

**예측 4.** $e^{-1/\varepsilon}$형 비섭동 효과는 어떤 유한 차수 테일러 부분합으로도 검출 불가능하다 — 별도의 비섭동 방법(WKB·인스탄톤)이 필요하다. 이는 섭동 이론의 원리적 한계에 대한 반증 불가능에 가까운 예측이며, 그 자체가 새 방법론의 필요를 알린다.

---

## 🤔 다음 질문

우리는 국소 선형화의 보편성과 다음 차수의 물리적 의미, 그리고 수렴 반경·비섭동 항이라는 경계를 보았다. 그런데 한 가지 불편한 사실이 남았다 — **수렴 반경이 0인 급수도 있다.** $e^{-1/\varepsilon}$ 가 테일러 급수에 안 보였듯, 어떤 급수는 항을 더할수록 *나빠진다.*

> **수렴하지 않는데도 유용한 급수가 있는가? "좋은 근사(수렴)"와 "나쁜 근사(발산)"는 어떻게 구별되며, 발산하는 점근급수가 *왜* 그럼에도 유용한가? 더 많은 항이 항상 더 정확한가?**

다음 문서 **[좋은 근사 vs 나쁜 근사](./04-good-vs-bad-approximation.md)** 에서, 수렴급수와 점근급수의 결정적 차이, 오차 추정 $|f - S_N| \sim |a_{N+1}|$, 그리고 "더 많은 항 ≠ 더 정확"이라는 최적 절단의 첫 예고를 다룬다.

---

🧩 **Principle** — 미분 가능한 함수는 동작점 근처에서 항상 선형으로 보인다(테일러 1차) — 이것이 작은 진동·작은 변화의 보편적 출발점이다. 소수 $\varepsilon=\theta_0^2$ 의 다음 차수항($-\theta^3/6$)은 보정이 아니라 비등시성·anharmonicity라는 새 물리를 담으며, Poincaré–Lindstedt 가용성 조건이 주기 보정 $\tfrac{1}{16}\theta_0^2$ 를 준다.

🔬 **Boundary** — 멱급수는 복소평면 최근접 특이점까지의 수렴 반경 안에서만 유효하다($\theta_0\to\pi$ 분리점에서 주기 로그 발산). 더 깊게는 $e^{-1/\varepsilon}$형 비해석적 항이 모든 테일러 차수에 보이지 않아, 섭동이 원리적으로 놓치는 비섭동 물리가 존재한다.

🪜 **Emergence** — 다음 차수와 비섭동 항에서 창발한다: anharmonicity → 열팽창·유한 열전도(L2), 비등시성 → KAM·카오스(L1), $e^{-1/\varepsilon}$ → 양자 터널링·인스탄톤·구속(L3).

---

## 🤔 연습문제

### 문제 1 (기초)

임의 퍼텐셜 $V(x)$ 의 안정 평형점 $x_0$ 에서 작은 진동의 진동수가 $\omega_0 = \sqrt{V''(x_0)/m}$ 임을, $V$ 의 테일러 전개로 유도하라. 왜 1차 도함수 항은 나타나지 않는가?

<details><summary>해설</summary>

평형점 $x_0$ 근처에서 $V$ 를 테일러 전개:
$$
V(x) = V(x_0) + V'(x_0)(x-x_0) + \tfrac12 V''(x_0)(x-x_0)^2 + \cdots
$$
평형 조건은 힘이 0, 즉 $V'(x_0) = 0$ — **따라서 1차항이 사라진다.** 이것이 평형점의 정의다. $u = x-x_0$ 로 두면 운동방정식:
$$
m\ddot u = -\frac{dV}{dx} = -V''(x_0)\,u + O(u^2).
$$
선도 차수에서 $m\ddot u + V''(x_0)u = 0$, 즉 조화 진동자. 안정 평형이면 $V''(x_0)>0$ 이므로
$$
\omega_0 = \sqrt{V''(x_0)/m}.
$$
**핵심:** 1차항이 평형 조건으로 0이 되므로, *어떤* 안정 퍼텐셜이든 작은 진동은 보편적으로 조화적이다. 이것이 조화 진동자가 물리 어디에나 등장하는 이유다. 다음 차수($V'''$)가 비로소 anharmonicity를 준다. $\square$

</details>

### 문제 2 (심화)

$\cos^3\tau = \tfrac34\cos\tau + \tfrac14\cos3\tau$ 임을 보이고, 진자 1차 섭동 방정식 $\theta^{(1){\prime\prime}} + \theta^{(1)} = \alpha_1\cos\tau + \tfrac16(\tfrac34\cos\tau + \tfrac14\cos3\tau)$ 에서, (a) 가용성 조건으로 $\alpha_1$ 을 정하고, (b) 비공명 $\cos3\tau$ 항이 주는 3배음 진폭을 구하라.

<details><summary>해설</summary>

**삼각 항등식:** $\cos^3\tau = \cos\tau\cdot\cos^2\tau = \cos\tau\cdot\tfrac{1+\cos2\tau}{2} = \tfrac12\cos\tau + \tfrac12\cos\tau\cos2\tau$. 곱-합 공식 $\cos\tau\cos2\tau = \tfrac12(\cos3\tau + \cos\tau)$ 이므로
$$
\cos^3\tau = \tfrac12\cos\tau + \tfrac14(\cos3\tau + \cos\tau) = \tfrac34\cos\tau + \tfrac14\cos3\tau. \checkmark
$$

**(a) 가용성 조건.** 우변의 $\cos\tau$ 계수(공명항)가 0이어야 영년항이 안 생긴다:
$$
\alpha_1 + \frac16\cdot\frac34 = 0 \;\Rightarrow\; \alpha_1 = -\frac{1}{8}.
$$
($\omega^2 = 1 + \varepsilon\alpha_1 = 1 - \tfrac18\theta_0^2$ 이므로 $\omega = 1 - \tfrac1{16}\theta_0^2$, 진동수가 느려진다 — 본문 유도와 일치.)

**(b) 3배음.** 공명이 제거된 후 남는 방정식:
$$
\theta^{(1){\prime\prime}} + \theta^{(1)} = \frac16\cdot\frac14\cos3\tau = \frac{1}{24}\cos3\tau.
$$
특수해를 $\theta^{(1)} = A\cos3\tau$ 로 가정: $(-9 + 1)A\cos3\tau = \tfrac{1}{24}\cos3\tau$, 즉 $-8A = \tfrac{1}{24}$, $A = -\tfrac{1}{192}$. 따라서
$$
\theta^{(1)} = -\frac{1}{192}\cos3\tau.
$$
운동에 진동수 3배의 성분(3배음)이 진폭 $\sim\theta_0^3/192$ (소수 $\varepsilon=\theta_0^2$ 곱하면)로 나타난다 — anharmonicity가 파형을 왜곡시키는 직접 증거다. **순수 조화 진동이라면 단일 진동수만 있어야 하는데, 다음 차수가 고조파를 낳았다.** $\square$

</details>

### 문제 3 (논문 비평)

분광학 논문이 분자 진동을 "조화 진동자 + 1차 섭동"으로 모델링하여 에너지 준위를 $E_n = \hbar\omega(n+\tfrac12) - \chi\hbar\omega(n+\tfrac12)^2$ 로 적합한다($\chi$ 는 anharmonicity 상수). 이 모델의 타당성과 한계를, 테일러 전개의 관점에서 비평하라. 특히 (a) 높은 $n$ 에서 무엇이 깨지는가, (b) 해리(dissociation)는 왜 이 급수로 표현 불가능한가?

<details><summary>해설</summary>

**모델의 정당성.** 실제 분자 퍼텐셜(예: Morse 퍼텐셜)을 평형 결합 길이 근처에서 테일러 전개하면, 2차항이 조화 진동자를, 3차·4차항이 anharmonicity를 준다. $E_n$ 의 $(n+\tfrac12)^2$ 항은 4차 anharmonic 보정의 섭동 결과로, 작은 $n$ 에서 분광 데이터와 잘 맞는다. 이는 본문의 다음 차수 = 새 물리 패턴의 분광학판이다.

**(a) 높은 $n$ 에서의 붕괴.** 섭동 보정 $-\chi\hbar\omega(n+\tfrac12)^2$ 는 $n$ 이 커지면 1차항 $\hbar\omega(n+\tfrac12)$ 와 비등해지고, 결국 준위 간격 $E_{n+1}-E_n = \hbar\omega(1 - 2\chi(n+1))$ 이 음수가 되는 비물리적 결과를 준다. 이는 평형점 근처 테일러 전개의 **수렴 반경**을 넘어선 외삽이다 — 진폭이 커지면 전개가 무효(본문 🔬 경계).

**(b) 해리의 비표현성.** 해리는 분자가 무한히 멀어지는($x\to\infty$) 과정으로, 평형점 근처의 *국소* 테일러 전개로는 원리적으로 도달 불가능하다. Morse 퍼텐셜의 해리 에너지 $D_e$ 는 결합 상태의 *대역적* 구조이며, 유한 차수 다항식 근사는 항상 $x\to\infty$ 에서 발산해 해리 연속 스펙트럼을 놓친다. 이는 테일러 전개가 국소 정보만 담는다는 본질적 한계의 물리적 발현이다.

**비평적 결론.** "조화 + 1차 anharmonic" 모델은 *낮은 들뜸* 영역의 통제된 근사로서 우수하지만, 적용역(낮은 $n$, 평형 근처)을 명시하지 않으면 위험하다. 정직한 논문이라면 (i) 소수($\chi$ 또는 $\sqrt{\hbar\omega/D_e}$)를 식별하고, (ii) 급수가 유효한 $n$ 범위를 명시하며, (iii) 해리는 별도의 대역적 모델(Morse, RKR)로 다뤄야 함을 밝혀야 한다. 다음 문서의 "더 많은 항 ≠ 더 정확"이 여기서도 — 높은 차수 anharmonic 항을 무작정 더하는 것이 해리를 포착하지 못함 — 미리 울린다. $\square$

</details>

---
<div align="center">

[◀ 이전: 작은 것을 버리는 기술](./02-small-parameter.md) · [📚 README](../README.md) · [다음: 좋은 근사 vs 나쁜 근사 ▶](./04-good-vs-bad-approximation.md)

</div>

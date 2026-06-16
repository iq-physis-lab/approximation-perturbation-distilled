# ⚛️ 다중 스케일 · Poincaré–Lindstedt

*느린 시간 $T=\epsilon t$ 와 진동수 보정 $\omega=1+\epsilon\omega_1$ — 영년항을 가용성 조건으로 제거해 유계해를 회복한다.*

---

## 🎯 핵심 질문

Ch2-04 에서 못 박았다: Duffing 의 영년항 $-\tfrac38\epsilon t\sin t$ 는 진폭 발산이 *아니라* 진동수 이동 $\omega = 1+\tfrac38\epsilon a^2$ 의 위장된 위상 오차다. 진단이 처방을 가리킨다 — **진동수가 이동했으니 진동수를 전개하고, 빠른 진동과 느린 변조를 분리하라.**

**핵심 질문 세 가지.** (1) *느린 시간* $T = \epsilon t$ 를 빠른 시간 $t$ 와 **독립 변수**로 도입하면, 영년항이 어떻게 *원천 차단*되는가? — 영년항을 낳던 공명항을 0으로 만드는 조건(가용성 조건/solvability condition)이 진폭·위상의 *느린 진화 방정식*을 강제한다. (2) **Poincaré–Lindstedt** — 진동수를 $\omega = 1 + \epsilon\omega_1 + \cdots$ 로 전개하고 $\tau=\omega t$ 로 시간을 늘리면, "영년항이 생기지 않을 조건" 이 $\omega_1$ 을 *유일하게* 결정한다. 왜 $\omega_1 = \tfrac38$ 인가? (3) 두 방법이 회복하는 유계해는 scipy 수치 참값과 *장시간까지* 일치하는가? — 그렇다. 영년항이 없는 균등 타당(uniformly valid) 근사가 마침내 손에 들어온다.

이 장은 두 방법을 sympy 로 유도하고 scipy 로 검증하며, **근사가 깨지던 곳(영년항)에서 자란 새 방법(다중 스케일)이 어떻게 그 붕괴를 치유하는지** 를 완결한다. $\square$

> "다중 스케일로 풀었다" 고 말하는 것과, 가용성 조건이 *왜* 진폭·위상의 느린 방정식을 강제하고 $\omega_1=\tfrac38$ 을 유일하게 정하는지를 한 줄씩 유도하는 것은 다르다.

---

## 🌍 어디서 나타나나

다중 스케일·Poincaré–Lindstedt 는 **두 시간(또는 공간) 스케일이 분리된 모든 약한 비선형 문제**의 표준 도구다.

- **약한 비선형 진동.** Duffing(진동수 이동), van der Pol(극한 주기 궤도 진폭), Mathieu(매개 공명) — 빠른 진동 위에 느린 진폭·위상 변조가 얹힌다.
- **천체역학.** 행성 운동의 빠른 공전 + 느린 세차. 평균화 방법(method of averaging)·정준 섭동(Lie 변환)이 다중 스케일의 정준 형식이다.
- **양자 단열 정리.** 빠른 양자 진동 + 느린 매개변수 변화. 단열 근사·Berry 위상이 다중 스케일의 양자판.
- **WKB·기하광학.** 빠른 위상 $S/\hbar$ + 느린 진폭 변조 (Ch3-04). $\hbar$ 가 작은 매개변수, 위상이 빠른 스케일.
- **유체·패턴 형성.** 진폭 방정식(Ginzburg–Landau, NLS) — 빠른 캐리어 파동 위의 느린 포락선 진화. 다중 스케일이 진폭 방정식을 *유도*한다.
- **재규격화군(Ch7).** 빠른(고에너지) 자유도를 적분해 느린(저에너지) 유효 이론을 얻는 것 — 다중 스케일의 장론 버전.

공통 골격: **빠른 스케일은 진동을, 느린 스케일은 진폭·위상의 진화를 담당하고, 둘의 결합이 영년항 제거 조건으로 나타난다.** 이 장은 그 골격을 Duffing 에서 가장 깨끗하게 본다.

---

## 🔍 직관의 함정

**함정 1 — "$t$ 와 $T=\epsilon t$ 는 같은 변수다."** 다중 스케일의 핵심 도약은 $t$ 와 $T$ 를 **독립 변수로 취급**하는 것이다. 물리적으로는 종속($T=\epsilon t$)이지만, 형식적으로 독립으로 다뤄야 추가 자유도가 생겨 영년항을 제거할 수 있다. "둘은 같으니 하나만 쓰면 된다" 고 하면 처방이 작동하지 않는다.

**함정 2 — "진동수는 보정 안 해도 된다."** Ch2-04 의 교훈을 잊으면 다시 영년항에 빠진다. Poincaré–Lindstedt 의 본질은 진동수를 *전개에 처음부터 넣는 것*이다. 진동수 보정 $\omega_1$ 을 빼먹으면 영년항이 되살아난다.

**함정 3 — "가용성 조건은 임의적이다."** 영년항 제거 조건은 임의 선택이 아니라 **Fredholm 가용성 조건** — 유계해가 *존재하기 위한 필요조건*이다. 우변이 동차해(영공간)와 직교해야만 유계 특수해가 존재한다. 이 직교성이 $\omega_1$ 또는 진폭 방정식을 *유일하게* 강제한다. 물리(에너지 보존)가 수학(Fredholm)으로 나타난 것.

**함정 4 — "다중 스케일과 Poincaré–Lindstedt 는 다른 답을 준다."** 둘은 *같은 진동수 이동* $\omega_1=\tfrac38$ 을 다른 경로로 얻는다. Poincaré–Lindstedt 는 *주기 해*에 특화(진동수만 보정), 다중 스케일은 *더 일반적*(진폭·위상의 느린 변화 + 비보존계도 처리). 보존계의 순수 진동에서는 두 답이 일치한다.

---

## ⚙️ 제1원리 유도

대상: Duffing $\ddot x + x + \epsilon x^3 = 0$, $x(0)=a,\ \dot x(0)=0$. ($a=1$ 로 두면 $\omega_1=\tfrac38$; 일반 $a$ 면 $\omega_1=\tfrac38 a^2$.)

### 방법 A — Poincaré–Lindstedt

**아이디어.** 진동수가 이동했으니 시간을 *늘려* 그 이동을 흡수한다. 새 시간 $\tau = \omega t$, 진동수와 해를 함께 전개:

$$\omega = 1 + \epsilon\omega_1 + \epsilon^2\omega_2 + \cdots, \qquad x = x_0(\tau) + \epsilon x_1(\tau) + \cdots. \tag{1}$$

$\dfrac{d}{dt} = \omega\dfrac{d}{d\tau}$ 이므로 $\ddot x = \omega^2 x''$ ($' = d/d\tau$). Duffing 은

$$\omega^2 x'' + x + \epsilon x^3 = 0. \tag{2}$$

$\omega^2 = 1 + 2\epsilon\omega_1 + \epsilon^2(\omega_1^2 + 2\omega_2) + \cdots$ 를 (2)에 대입하고 차수 분리:

$$\epsilon^0:\quad x_0'' + x_0 = 0 \quad\Rightarrow\quad x_0 = a\cos\tau \tag{3a}$$

($x_0(0)=a, x_0'(0)=0$). 1차:

$$\epsilon^1:\quad x_1'' + x_1 = -2\omega_1 x_0'' - x_0^3. \tag{3b}$$

$x_0'' = -a\cos\tau$, $x_0^3 = a^3\cos^3\tau = a^3(\tfrac34\cos\tau + \tfrac14\cos3\tau)$. 대입:

$$x_1'' + x_1 = 2\omega_1 a\cos\tau - a^3\big(\tfrac34\cos\tau + \tfrac14\cos3\tau\big) = \big(2\omega_1 a - \tfrac34 a^3\big)\cos\tau - \tfrac14 a^3\cos3\tau. \tag{4}$$

**가용성 조건 — 핵심 단계.** 우변의 $\cos\tau$ 성분은 좌변 연산자 $\mathcal{L}=d^2/d\tau^2+1$ 의 동차해(영공간)와 공명한다 → 영년항을 낳는다. 유계해가 존재하려면 **이 공명 계수가 0이어야 한다**:

$$2\omega_1 a - \tfrac34 a^3 = 0 \quad\Longrightarrow\quad \boxed{\;\omega_1 = \tfrac38 a^2\;} \tag{5}$$

$a=1$ 이면 $\omega_1 = \tfrac38$. **이것이 영년항 제거 조건이 진동수 보정을 유일하게 결정하는 메커니즘이다.** $\square$

그러면 (4)는 $x_1'' + x_1 = -\tfrac14 a^3\cos3\tau$ — 비공명만 남아 유계해 $x_1 = \tfrac{a^3}{32}\cos3\tau + (\text{동차 보정})$. 초기조건 $x_1(0)=x_1'(0)=0$ 맞추면 $x_1 = \tfrac{a^3}{32}(\cos3\tau - \cos\tau)$. 최종(균등 타당):

$$\boxed{\;x(t) = a\cos(\omega t) + \epsilon\tfrac{a^3}{32}\big(\cos3\omega t - \cos\omega t\big) + O(\epsilon^2),\quad \omega = 1+\tfrac38\epsilon a^2\;} \tag{6}$$

**영년항이 사라졌다.** 진폭은 유계, 진동수가 $\tfrac38\epsilon a^2$ 이동. 모든 $t$ 에서 균등 타당. $\square$

### 방법 B — 다중 스케일

**아이디어.** 빠른 시간 $t_0=t$ 와 느린 시간 $t_1=\epsilon t$ 를 *독립 변수*로 도입. $x=x(t_0,t_1)$, 연쇄 법칙:

$$\frac{d}{dt} = \partial_{t_0} + \epsilon\partial_{t_1}, \qquad \frac{d^2}{dt^2} = \partial_{t_0}^2 + 2\epsilon\,\partial_{t_0}\partial_{t_1} + \epsilon^2\partial_{t_1}^2. \tag{7}$$

$x = x_0(t_0,t_1) + \epsilon x_1(t_0,t_1) + \cdots$. Duffing 에 대입, 차수 분리:

$$\epsilon^0:\quad \partial_{t_0}^2 x_0 + x_0 = 0 \tag{8a}$$

해는 빠른 진동, *진폭·위상이 느린 시간에 의존*:

$$x_0 = A(t_1)\cos\big(t_0 + \phi(t_1)\big) \tag{8b}$$

(또는 복소: $x_0 = A(t_1)e^{it_0} + \text{c.c.}$). 1차:

$$\epsilon^1:\quad \partial_{t_0}^2 x_1 + x_1 = -2\,\partial_{t_0}\partial_{t_1}x_0 - x_0^3. \tag{9}$$

우변 계산. $\partial_{t_0}\partial_{t_1}x_0 = -(A'\sin\psi + A\phi'\cos\psi)$ 의 $t_0$-미분… 깔끔히 복소 표기로: $x_0 = Ae^{it_0}+\bar A e^{-it_0}$ 라 하면 $-2\partial_{t_0}\partial_{t_1}x_0 = -2iA'e^{it_0} + \text{c.c.}$, 그리고 $x_0^3$ 의 $e^{it_0}$ 성분은 $3A^2\bar A\, e^{it_0} = 3|A|^2 A\,e^{it_0}$. 우변의 $e^{it_0}$ (공명) 계수:

$$\big[-2iA' - 3|A|^2 A\big]e^{it_0} + (\text{비공명 } e^{3it_0}) + \text{c.c.} \tag{10}$$

**가용성 조건.** $e^{it_0}$ 는 좌변 연산자 $\partial_{t_0}^2+1$ 의 영공간 → 공명. 유계해 조건은 그 계수 $=0$:

$$-2iA' - 3|A|^2 A = 0 \quad\Longrightarrow\quad A' = \frac{3i}{2}|A|^2 A. \tag{11}$$

$A = \tfrac12 R\, e^{i\theta}$ ($R$=실 진폭, $\theta$=위상)로 쓰고 (11)을 실·허수부로 분리:

$$\boxed{\;\frac{dR}{dt_1} = 0,\qquad \frac{d\theta}{dt_1} = \tfrac38 R^2\;} \tag{12}$$

**진폭의 느린 방정식·위상의 느린 방정식이 가용성 조건에서 직접 나왔다.** $R$ 은 보존(진폭 유계!), 위상은 $\theta = \tfrac38 R^2 t_1 = \tfrac38\epsilon R^2 t$ 로 느리게 진행. $\square$

$R = a$ (초기 진폭), $x_0 = a\cos(t_0 + \tfrac38\epsilon a^2 t_1\cdot\tfrac{1}{\epsilon}\cdots)$ — 정리하면

$$x \approx a\cos\big(t + \tfrac38\epsilon a^2 t\big) = a\cos\big((1+\tfrac38\epsilon a^2)t\big). \tag{13}$$

**Poincaré–Lindstedt 의 (6)과 정확히 일치하는 진동수 이동.** 두 방법이 같은 $\omega_1=\tfrac38 a^2$ 를 준다. $\square$

**왜 가용성 조건이 물리인가.** Fredholm 정리: 연산자 $\mathcal{L}$ 이 자기수반이고 영공간 $\{\cos\tau,\sin\tau\}$ 를 가질 때, $\mathcal{L}u = f$ 가 유계해를 가지려면 $f \perp \ker\mathcal{L}$, 곧 $\int_0^{2\pi} f\cos\tau\, d\tau = \int_0^{2\pi} f\sin\tau\, d\tau = 0$. 이 직교성이 (5)·(11)이다. **에너지 보존(유계 진폭)이 Fredholm 직교성으로, 그것이 진동수/진폭 방정식으로 나타난다** — 물리와 수학의 일치. $\square$

### 실험 1 — sympy 로 Poincaré–Lindstedt: 가용성 조건 → $\omega_1=3/8$ 자동 도출

```python
import sympy as sp
from sympy.simplify.fu import TR8   # cosⁿ → 다중각(power-reduction)

tau, eps, a = sp.symbols('tau epsilon a')
w1 = sp.symbols('omega1')
x0 = a*sp.cos(tau)

# 1차 방정식 우변: -2 ω1 x0'' - x0³
rhs = -2*w1*sp.diff(x0, tau, 2) - x0**3
rhs = TR8(sp.expand(rhs))     # cos³τ → (3/4)cos τ + (1/4)cos 3τ 로 환원
print("1차 우변 =", rhs)       # 2 a ω1 cos τ - a³((3/4)cos τ + (1/4)cos 3τ)

# cos τ (공명) 계수 추출 → 가용성 조건: = 0
res_coeff = sp.expand(rhs).coeff(sp.cos(tau))
print("공명 cos τ 계수 =", sp.simplify(res_coeff))   # 2 a ω1 - (3/4)a³

omega1_sol = sp.solve(sp.Eq(res_coeff, 0), w1)[0]
print("가용성 조건 ⇒ ω1 =", sp.simplify(omega1_sol))  # 3 a²/8
print("a=1 ⇒ ω1 =", omega1_sol.subs(a, 1))            # 3/8
```

`TR8` 이 우변의 $\cos^3\tau$ 를 $\cos\tau,\cos3\tau$ 로 환원하고, $\cos\tau$ 계수 $=0$ (가용성 조건)이 $\omega_1 = \tfrac38 a^2$ 를 *유일하게* 내놓는다 — 손 유도 (5)와 일치. (`expand_trig` 는 거듭제곱을 *늘리는* 방향이라 부적합; 거듭제곱-환원은 `TR8`.) $\square$

### 실험 2 — 균등 타당 다중 스케일 해 vs 순진한 해 vs scipy 참값 (장시간 일치)

```python
import numpy as np
from scipy.integrate import solve_ivp
import matplotlib.pyplot as plt

eps, a = 0.1, 1.0
omega = 1 + 3/8*eps*a**2                     # 보정 진동수

# (1) 순진한 섭동 (영년항)
def naive(t):
    return np.cos(t) + eps*(-3/8*t*np.sin(t) + (np.cos(3*t)-np.cos(t))/32)
# (2) 다중 스케일 / Poincaré–Lindstedt (균등 타당)
def uniform(t):
    return a*np.cos(omega*t) + eps*a**3/32*(np.cos(3*omega*t) - np.cos(omega*t))
# (3) 수치 참값
def duff(t, s):
    x, v = s; return [v, -x - eps*x**3]
sol = solve_ivp(duff, [0, 150], [a, 0], rtol=1e-11, atol=1e-13,
                dense_output=True, max_step=0.02)

tt = np.linspace(0, 150, 8000)
plt.figure(figsize=(11, 5))
plt.plot(tt, sol.sol(tt)[0], 'k', lw=1.1, label='수치 참값')
plt.plot(tt, uniform(tt), 'b--', lw=1, label='다중 스케일 (균등 타당)')
plt.plot(tt, naive(tt),   'r:',  lw=1, label='순진한 섭동 (영년항)')
plt.axvline(1/eps, color='g', ls=':', alpha=.6, label='t ~ 1/ε')
plt.ylim(-2.5, 2.5)
plt.xlabel('t'); plt.ylabel('x(t)'); plt.legend(loc='upper left'); plt.grid(alpha=.3)
plt.title(f'Duffing ε={eps}: 다중 스케일은 장시간까지 참값과 일치, 순진한 해는 발산')
plt.tight_layout(); plt.show()

# 정량: 장시간 오차 비교
for tv in [10, 50, 100, 150]:
    xt = sol.sol(tv)[0]
    print(f"t={tv:>4}: 참값={xt:+.3f}  다중스케일 오차={abs(uniform(tv)-xt):.4f}  "
          f"순진한 오차={abs(naive(tv)-xt):.4f}")
```

다중 스케일 해는 $t=150$ ($\gg 1/\epsilon=10$)까지 참값과 오차 $O(\epsilon^2)$ 로 일치하는 반면, 순진한 해는 $t\sim10$ 부터 발산·위상 어긋남으로 오차가 폭증한다. **영년항 제거가 균등 타당성을 회복함**이 수치로 확정된다. $\square$

### 실험 3 — 진동수 보정 $\omega_1=3/8$ 을 수치 주기로 측정

```python
import numpy as np
from scipy.integrate import solve_ivp
from scipy.signal import find_peaks

def measure_omega(eps, a=1.0):
    def duff(t, s):
        x, v = s; return [v, -x - eps*x**3]
    sol = solve_ivp(duff, [0, 400], [a, 0], rtol=1e-12, atol=1e-14,
                    dense_output=True, max_step=0.01)
    tt = np.linspace(0, 400, 200000)
    x = sol.sol(tt)[0]
    peaks, _ = find_peaks(x)
    T = np.mean(np.diff(tt[peaks]))      # 평균 주기
    return 2*np.pi / T                   # 측정 진동수

print("ε       측정 ω      예측 1+3ε/8   (ω-1)/ε ≈ ω1")
for eps in [0.05, 0.1, 0.2]:
    w = measure_omega(eps)
    print(f"{eps:<7} {w:.5f}    {1+3/8*eps:.5f}      {(w-1)/eps:.4f}")
print("\n(ω-1)/ε → 0.375 = 3/8 ⇒ Poincaré–Lindstedt 진동수 보정 검증")
```

수치로 측정한 진동수가 $\omega \approx 1 + \tfrac38\epsilon$ 를 따르고, $(\omega-1)/\epsilon \to 0.375 = \tfrac38$ 로 수렴 — 가용성 조건이 도출한 $\omega_1=\tfrac38$ 이 *실제 진동*에서 직접 확인된다. $\square$

---

## 🧪 실험·관측 증거

- **진동수 이동의 직접 측정(실험 3).** Duffing 진동의 수치 주기에서 $\omega_1=\tfrac38$ 이 회복된다. 비등시 진자의 주기 보정 $T=T_0(1+\tfrac1{16}\theta_0^2)$, 딱딱해지는 용수철의 frequency pulling 이 모두 같은 진동수 이동의 물리적 발현.
- **van der Pol 극한 주기 궤도.** $\ddot x - \epsilon(1-x^2)\dot x + x=0$ 에 다중 스케일을 적용하면, 가용성 조건이 *진폭 방정식* $R' = \tfrac{R}{2}(1-\tfrac{R^2}{4})$ 를 주고 안정 진폭 $R=2$ 를 *예측*한다 — 실측 극한 주기 진폭과 일치. 다중 스케일이 창발 구조(limit cycle)를 정량 예측.
- **양자 단열·Rabi.** 다중 스케일의 양자판인 단열 근사·회전파 근사(RWA)가 Rabi 진동수·Berry 위상을 정확히 예측, NMR·양자광학에서 검증.
- **NLS·진폭 방정식.** 다중 스케일이 광섬유·물결의 포락선 진화를 NLS 방정식으로 환원, 솔리톤 속도·형상이 실험과 일치.

핵심: 다중 스케일이 회복한 *유계 균등 타당 해*는 짧은 시간만이 아니라 *장시간*까지 측정과 맞는다 — 정규 섭동이 줄 수 없던 것.

---

## 🔬 경계

다중 스케일·Poincaré–Lindstedt 도 만능이 아니다. **구체적 경계**:

**경계 1 — 강한 비선형성 $\epsilon a^2 = O(1)$.** 무차원 소수는 $\epsilon a^2$. 진폭이 커지면($\theta_0\to\pi$ 진자) $\epsilon a^2\to O(1)$, 두 스케일 분리가 무너진다. **구체적 실패:** 진자가 분리점(separatrix)에 접근하면 주기 $\to\infty$ — 어떤 다중 스케일 차수도 잡지 못하는 *비섭동* 영역. 균등 타당성도 $\epsilon a^2\ll1$ 에서만 보장.

**경계 2 — 추가 스케일·공명 중첩.** 빠른·느린 두 스케일로 부족한 경우($\epsilon^2 t$ 의 더 느린 스케일, 또는 여러 진동수의 공명)가 있다. **구체적 실패:** 여러 공명이 겹치면(Chirikov 기준) 느린 방정식 자체가 혼돈을 보여 KAM 토러스가 부서진다 — 다중 스케일의 *전제*(매끄러운 느린 동역학)가 깨진다. 이것은 실패가 아니라 *혼돈의 신호*(L1).

**경계 3 — 점근급수의 발산.** 다중 스케일도 결국 $\epsilon$ 의 점근급수다. 고차로 갈수록 수렴이 아닐 수 있고, 비섭동 효과 $e^{-c/\epsilon}$ (터널링·인스탄톤)는 *모든 차수에 안 보인다*(Ch4-04). **구체적 실패:** 매개 공명·분리점 근처 터널링은 다중 스케일 급수 밖.

**경계 4 — 가용성 조건의 비자명성.** 연산자가 자기수반이 아니거나 영공간이 복잡하면 가용성 조건이 단순 직교성이 아니다. 적절한 수반 영공간(adjoint kernel)에 대한 직교성을 써야 한다 — 잘못 적용하면 틀린 진폭 방정식.

이 경계들은 다중 스케일이 "두 스케일의 매끄러운 분리" 라는 가정 위에 서 있음을 상기시킨다. 그 가정이 깨지는 곳(분리점·공명 중첩·비섭동)에 다시 새 물리가 있다 — Ch3(특이 섭동), Ch4(비섭동), L1(혼돈)으로 이어진다.

---

## 🧬 횡단 원리

- **가용성 조건 = Fredholm = 보존 법칙.** 영년항 제거가 진폭·위상 방정식을 강제하는 것은, 우변이 영공간과 직교해야 한다는 Fredholm 정리의 발현이고, 그 직교성은 에너지/작용 보존의 수학적 그림자다. 분기 이론(Lyapunov–Schmidt 환원), 비선형 모드 결합, 양자 축퇴 분해가 모두 같은 구조.
- **스케일 분리 = 재규격화의 씨앗.** "빠른 자유도를 적분해 느린 유효 동역학을 얻는다" 는 다중 스케일의 본질이 곧 재규격화군(Ch7)의 본질. $T=\epsilon t$ 가 RG 흐름의 시간 버전, 진동수 보정이 결합 상수 재정의.
- **진폭 방정식의 보편성.** 다중 스케일이 유도하는 진폭 방정식(Stuart–Landau, Ginzburg–Landau, NLS)은 *대칭만으로* 결정되는 보편 형태 — 미시 세부와 무관(L6 창발의 핵심).
- **단열 불변량.** 느린 시간에 대해 보존되는 양($R$=진폭, 작용 변수)이 단열 불변량. WKB·양자 단열 정리·플라스마 자기 거울이 공유.

---

## 🪜 창발

- **L1 진동·혼돈.** 가용성 조건이 낳는 느린 진폭·위상 방정식이 약한 비선형 진동의 *느린 동역학*이다. van der Pol 의 극한 주기, 동기화(synchronization), 그리고 공명 중첩에서 KAM → 혼돈이 창발한다. **다중 스케일이 혼돈으로 가는 입구다.**
- **L2 패턴 형성.** Ginzburg–Landau·진폭 방정식이 대류 롤, 화학 패턴, 초전도 질서변수의 진화를 지배 — 다중 스케일이 거시 패턴을 미시에서 유도.
- **L3 양자.** 단열 근사·Berry 위상·RWA 가 다중 스케일의 양자판. 빠른 양자 위상 + 느린 매개변수 = 기하 위상의 창발.
- **L6 창발·재규격화.** 빠른 자유도 적분 → 느린 유효 이론 = 윌슨 재규격화·EFT 의 원형. *"왜 각 레이어가 자율적인가"* 의 가장 단순한 모형 — 느린 동역학이 빠른 세부와 무관한 보편 형태를 가지기 때문(Ch7).

**다중 스케일은 "영년항이라는 근사의 붕괴" 에서 자란 방법이지만, 그것이 낳는 느린 동역학·진폭 방정식이 위 레이어 전체의 혼돈·패턴·재규격화·창발의 골격이 된다.**

---

## 📐 예측·반증

**예측 1.** Duffing 의 진동수는 $\omega = 1 + \tfrac38\epsilon a^2 + O(\epsilon^2)$. → 실험 3 처럼 수치 주기를 측정해 $(\omega-1)/\epsilon \to \tfrac38 a^2$ 인지 확인. 다른 값이면 가용성 조건 적용이 틀린 것.

**예측 2.** 다중 스케일 해 (6)·(13)은 *모든* $t$ 에서 오차 $O(\epsilon^2)$ 로 균등 타당. → 실험 2 처럼 $t\gg1/\epsilon$ 까지 수치 참값과 비교, 오차가 $t$ 와 무관하게 $O(\epsilon^2)$ 에 머무는지 측정. $t$ 에 따라 커지면 균등 타당성 실패(추가 스케일 필요).

**예측 3 (van der Pol).** 다중 스케일은 극한 주기 진폭 $R=2$ 를 예측. → 임의 초기 조건에서 진폭이 $2$ 로 수렴하는지 수치 확인(반증 가능).

**반증 가능성.** "다중 스케일이 장시간 거동을 잡는다" 는 주장은, (a) 측정 진동수가 $1+\tfrac38\epsilon$ 와 다르거나, (b) 균등 타당 해의 오차가 $t$ 에 따라 자라거나, (c) $\epsilon a^2 = O(1)$ 에서 분리점을 못 잡으면 (경계 1) 반증·제한된다.

---

## 🤔 다음 질문

Chapter 2 의 여정이 완결됐다. 정규 섭동(Ch2-01)의 골격 → 대수 섭동의 정규/특이 첫 구분(Ch2-02) → Duffing 의 공명항 분리(Ch2-03) → 영년항의 파국과 $t\sim1/\epsilon$ 붕괴(Ch2-04) → 그리고 마침내 다중 스케일·Poincaré–Lindstedt 로 가용성 조건에서 $\omega_1=\tfrac38$ 을 끌어내 **유계 균등 타당 해를 회복**(이 장)했다. 영년항이라는 근사의 붕괴가 다중 스케일이라는 새 방법을 낳았다 — *근사가 깨지는 곳에 새 물리가 있다*의 첫 번째 완전한 사례.

하지만 우리는 줄곧 "겉보기 정규" 섭동만 다뤘다 — 최고차 도함수에 $\epsilon$ 이 없었다. Ch2-02 의 대수 반례 $\epsilon x^2 + x - 1 = 0$ 이 예고했듯, **최고차 도함수에 $\epsilon$ 이 붙으면** 차원이 떨어지고 해의 개수가 줄어든다. 미분방정식 $\epsilon y'' + y' + y = 0$ 에서 $\epsilon\to0$ 은 2계 → 1계 — 멱급수도, 다중 스케일도 처음부터 작동하지 않는다. 빠른 변화가 얇은 *경계층*에 갇히고, 내부해와 외부해를 정합해야 한다.

다음 챕터 Ch3 는 이 **특이 섭동**의 세계로 들어간다. 거기서 dominant balance(Ch2-02 에서 본)가 경계층 두께를 정하고, 정합 점근전개가 두 영역을 잇고, WKB 가 반고전 양자로 가는 다리를 놓는다.

> 다음 질문: 최고차 도함수에 $\epsilon$ 이 붙어 *차원이 떨어질* 때, 멱급수도 다중 스케일도 통하지 않는 그곳에서 근사는 어떤 새 형식(경계층)을 요구하는가?

---

🧩 **Principle** — 무차원 소수 $\epsilon$ 에 대해 느린 시간 $T=\epsilon t$ 와 진동수 $\omega=1+\epsilon\omega_1$ 를 함께 전개하면, 영년항을 낳는 공명 계수 $=0$ (가용성/Fredholm 조건)이 진폭·위상의 느린 방정식과 $\omega_1=\tfrac38 a^2$ 를 유일하게 강제한다 — 유계 균등 타당 해 회복.

🔬 **Boundary** — 강한 비선형 $\epsilon a^2=O(1)$(분리점·주기 발산), 공명 중첩(KAM 붕괴·혼돈), 비섭동 $e^{-c/\epsilon}$(모든 차수에 안 보임), 비자기수반 연산자(수반 영공간 직교 필요)에서 제한.

🪜 **Emergence** — 가용성 조건의 느린 동역학 → L1 극한주기·동기화·KAM·혼돈, 진폭 방정식 → L2 Ginzburg–Landau 패턴, 빠른 자유도 적분 → L6 윌슨 RG·EFT 자율성.

## 🤔 연습문제

### 문제 1 (기초)
다중 스케일 진폭·위상 방정식 (12) $dR/dt_1=0,\ d\theta/dt_1=\tfrac38 R^2$ 로부터, 초기 진폭 $a$ 의 Duffing 진동의 진동수가 $\omega=1+\tfrac38\epsilon a^2$ 임을 보여라.

<details><summary>해설</summary>

(12)에서 $R$ 은 느린 시간에 보존 → $R = a$ (초기 진폭). 위상 방정식 $d\theta/dt_1 = \tfrac38 a^2$ 를 적분: $\theta(t_1) = \tfrac38 a^2 t_1 = \tfrac38 a^2\epsilon t$ (∵ $t_1=\epsilon t$).

0차 해 $x_0 = a\cos(t_0 + \theta) = a\cos(t + \tfrac38\epsilon a^2 t) = a\cos\big((1+\tfrac38\epsilon a^2)t\big)$.

따라서 유효 진동수 $\omega = 1 + \tfrac38\epsilon a^2$. ✓ ($a=1 \Rightarrow \omega=1+\tfrac38\epsilon$.) 핵심: 진폭은 *보존*(영년항 없음), 비선형성은 *위상*에 들어가 진동수를 이동시킨다 — Ch2-04 의 진단과 정확히 일치. $\square$
</details>

### 문제 2 (심화)
van der Pol 진동자 $\ddot x - \epsilon(1-x^2)\dot x + x = 0$ 에 다중 스케일을 적용해 진폭 방정식을 구하고, 안정 극한 주기 진폭이 $R=2$ 임을 보여라.

<details><summary>해설</summary>

$x = A(t_1)e^{it_0} + \text{c.c.}$, $t_1=\epsilon t$. 1차 방정식:
$$\partial_{t_0}^2 x_1 + x_1 = -2\partial_{t_0}\partial_{t_1}x_0 + (1-x_0^2)\partial_{t_0}x_0.$$

$\partial_{t_0}x_0 = iAe^{it_0}+\text{c.c.}$, $x_0^2 = A^2 e^{2it_0} + 2|A|^2 + \bar A^2 e^{-2it_0}$.
$(1-x_0^2)\partial_{t_0}x_0$ 의 $e^{it_0}$ 성분: $iA(1 - 2|A|^2) - iA^2\bar A = iA(1-|A|^2)$ … (정리하면 $iA - i|A|^2 A$).
$-2\partial_{t_0}\partial_{t_1}x_0$ 의 $e^{it_0}$ 성분: $-2iA'$.

**가용성 조건** ($e^{it_0}$ 계수 $=0$):
$$-2iA' + iA(1 - |A|^2) = 0 \Rightarrow A' = \tfrac12 A(1-|A|^2).$$

$A=\tfrac12 R e^{i\theta}$ ($|A|^2 = R^2/4$): 실수부 →
$$\frac{dR}{dt_1} = \frac{R}{2}\Big(1 - \frac{R^2}{4}\Big).$$

고정점: $R=0$ (불안정) 과 $R=2$ ($R^2/4=1$). $R=2$ 의 안정성: $f(R)=\tfrac{R}{2}(1-R^2/4)$, $f'(2) = \tfrac12(1-3\cdot4/4)\cdot$… 직접 부호 점검 — $R<2$ 면 $dR/dt_1>0$, $R>2$ 면 $<0$ → $R=2$ 는 **안정 극한 주기 궤도**. ✓

**교훈:** 가용성 조건이 *진폭의 비선형 동역학*을 주고, 그 안정 고정점이 극한 주기 진폭을 *예측*한다. 보존계(Duffing)는 $R'=0$ (진폭 보존)이지만, 소산계(van der Pol)는 $R$ 이 끌개로 진화한다 — 다중 스케일이 창발 구조를 정량 예측. $\square$
</details>

### 문제 3 (논문 비평)
어느 논문이 강한 비선형 진동자($\epsilon = 0.8$)를 "다중 스케일 1차로 풀어 장시간 거동을 정량 예측" 했다고 주장한다. 비판하라.

<details><summary>해설</summary>

**비판 1 — 무차원 소수가 작지 않음.** $\epsilon=0.8$ (게다가 진폭 $a$ 가 크면 유효 소수 $\epsilon a^2$ 는 더 큼)은 *작은 매개변수가 아니다*. 다중 스케일은 점근급수 $\sum\epsilon^n$ 의 1차 절단이며, $\epsilon=0.8$ 에서 1차 오차 $O(\epsilon^2)=O(0.64)$ 는 *주항과 비슷한 크기*. "정량 예측" 은 근거 없다.

**비판 2 — 스케일 분리 가정 붕괴.** 다중 스케일의 전제는 빠른 시간($t$)과 느린 시간($\epsilon t$)의 *명확한 분리*다. $\epsilon\sim1$ 이면 두 스케일이 겹쳐 분리 자체가 무의미하다. 느린 진폭 방정식의 도출 근거가 사라진다.

**비판 3 — 분리점·비섭동 영역 가능성.** 강한 비선형에서는 분리점(separatrix) 근처·주기 발산·비섭동 효과($e^{-c/\epsilon}$, 그런데 $\epsilon$ 크면 이마저 무의미)가 나타날 수 있다. 1차 다중 스케일은 이를 원리적으로 못 잡는다.

**비판 4 — 검증 부재 의심.** $\epsilon=0.8$ 이면 수치 참값과 1차 해의 차이가 *육안으로 보일* 만큼 클 것이다. 논문이 scipy `solve_ivp` 같은 수치 참값과 *정량 비교*를 제시했는가? 안 했다면 "정량 예측" 은 미검증.

**올바른 접근.** (a) $\epsilon$ 이 작은 영역으로 제한하거나, (b) 고차 다중 스케일/재합산(Padé, Shanks)으로 수렴을 개선하거나, (c) 강한 비선형이면 *수치 적분 자체*를 1차 도구로 삼고 섭동은 정성적 안내로만 써야 한다. "다중 스케일 1차" 의 정량성은 $\epsilon\ll1$ 에서만 정당하며, $\epsilon=0.8$ 은 그 영역 밖이다 — 경계 1(강한 비선형)의 직접 위반. $\square$
</details>

---
<div align="center">

[◀ 이전: 영년항 문제](04-secular-terms.md) · [📚 README](../README.md) · [다음: 특이 섭동 ▶](../ch3-singular-perturbation/01-singular-perturbation.md)

</div>

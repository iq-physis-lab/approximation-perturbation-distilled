# ⚛️ 미분방정식 섭동 (Duffing)

*약한 비선형 진동자에 정규 섭동을 돌리면, 1차 우변에서 무해한 $\cos 3t$ 와 치명적인 공명 $\cos t$ 가 갈라진다.*

---

## 🎯 핵심 질문

대수방정식에서는 최고차 계수가 $\epsilon$ 에 의해 소멸할 때만 특이성이 나타났다. 그렇다면 **미분방정식**에서 최고차 도함수가 멀쩡한, 곧 *겉보기엔 완전히 정규*인 섭동은 안전한가?

가장 깨끗한 시험대는 **Duffing 진동자**다:

$$\ddot x + x + \epsilon\, x^3 = 0, \qquad x(0)=a,\ \dot x(0)=0. \tag{$\star$}$$

이것은 약한 3차 비선형성($\epsilon x^3$)을 가진 단진동자다. 무차원 소수 $\epsilon$ 이 작으니, 정규 섭동 $x = x_0 + \epsilon x_1 + \cdots$ 를 그대로 적용해 보자. 최고차 도함수 $\ddot x$ 의 계수는 $1$ — $\epsilon$ 과 무관하다. 차수 붕괴는 없다.

**핵심 질문:** 차수별로 분리하면 어떤 방정식들이 나오는가? 0차는 $\ddot x_0 + x_0 = 0 \Rightarrow x_0 = a\cos t$ — 단진동. 그런데 1차 방정식 $\ddot x_1 + x_1 = -x_0^3 = -a^3\cos^3 t$ 의 **우변**을 삼각 항등식으로 펼치면 무슨 일이 일어나는가? $\cos^3 t = \tfrac34\cos t + \tfrac14\cos 3t$ 이다. 우변에 **좌변 연산자 $\mathcal{L}=d^2/dt^2+1$ 의 고유진동수와 똑같은 $\cos t$** 가 들어 있다 — 이것이 *공명 forcing* 이다. 공명은 특수해를 $\propto t\sin t$ 로 자라게 만든다. 곧 **영년항(secular term)** 의 씨앗이다.

이 장은 sympy 로 Duffing 의 차수별 방정식을 자동 도출하며, 우변에서 **무해한 비공명 $\cos 3t$ 와 치명적인 공명 $\cos t$ 를 분리**한다. 영년항의 *발생*을 이 장에서 진단하고, 그 *파국*과 *치유*는 각각 Ch2-04·05 로 넘긴다. $\square$

> "Duffing 을 섭동으로 풀었다" 고 말하는 것과, 1차 우변의 $\cos t$ 가 *왜* 공명이고 *어떻게* 영년항을 낳는지를 한 줄씩 유도하는 것은 다르다.

---

## 🌍 어디서 나타나나

Duffing 방정식 $\ddot x + x + \epsilon x^3 = 0$ (또는 강제·감쇠 버전)은 **약한 비선형 진동의 보편 정규형**이다.

- **비등시 진자.** 큰 각의 진자 $\ddot\theta + \omega_0^2\sin\theta = 0$ 를 $\sin\theta \approx \theta - \tfrac{\theta^3}{6}$ 로 전개하면 정확히 Duffing 형 ($\epsilon \sim -\omega_0^2/6$). 진폭이 커질수록 주기가 길어지는 *비등시성*이 $\epsilon x^3$ 항에서 나온다.
- **딱딱해지는/물러지는 용수철.** Hooke 법칙의 비선형 보정 $F = -kx - \beta x^3$. $\beta>0$ (딱딱해짐, hardening), $\beta<0$ (물러짐, softening). 진폭-진동수 곡선의 휘어짐(frequency pulling)이 직접 관측된다.
- **비선형 광학·전자기.** 매질의 3차 비선형 감수율 $\chi^{(3)}$ 가 Duffing 형 운동방정식을 준다 — 광학 쌍안정성, Kerr 효과.
- **분자 진동.** 결합 퍼텐셜의 비조화성(anharmonicity)이 Morse·Duffing 형으로 근사되어, 진동 준위 간격이 등간격에서 벗어남을 설명한다.
- **공학 구조물.** 보·판의 대변형 진동, MEMS 공진기 — 모두 약한 3차 비선형성을 가진 Duffing 진동자다.

공통점: **약한 비선형성이 진동수를 진폭에 의존하게 만든다.** 그리고 그 진폭 의존성이 정규 섭동을 영년항으로 깨뜨린다 — 바로 이 장의 주제다.

---

## 🔍 직관의 함정

**함정 1 — "최고차가 멀쩡하니 정규 섭동은 안전하다."** Duffing 은 최고차 도함수에 $\epsilon$ 이 없으므로 Ch2-02·03 의 차수 붕괴는 없다. 그래서 "정규" 라 안심한다. 하지만 *시간*이라는 무한정 영역(domain)이 새 특이성을 연다: 공명 forcing 이 $t\to\infty$ 에서 발산하는 항을 낳는다. **균등 타당성(uniform validity)** 은 차수와 무관하게 깨질 수 있다.

**함정 2 — "1차 보정은 항상 작다."** $\epsilon x_1$ 이 작다는 가정은 $x_1$ 이 유계일 때만 옳다. $x_1 \supset \tfrac38 a^3\, t\sin t$ 라면, $\epsilon x_1 \sim \epsilon t$ 는 $t \sim 1/\epsilon$ 에서 $O(1)$ — 더 이상 작지 않다. "작은 매개변수 곱하기 큰 함수 = 작음" 은 거짓이다.

**함정 3 — "공명항은 우연이다."** 1차 우변의 $\cos t$ 는 우연이 아니다. *어떤* 진동 비선형 섭동이든, 0차 단진동의 거듭제곱을 펼치면 반드시 기본 진동수 성분이 섞여 나온다($\cos^3 = \tfrac34\cos + \tfrac14\cos3$). 공명은 비선형 진동의 *구조적 필연*이다.

**함정 4 — "진동수는 안 변한다."** 정규 섭동은 진동수를 0차 값 $\omega=1$ 에 고정한 채 보정을 쌓는다. 하지만 비선형성의 진짜 효과는 *진동수 자체*를 $\omega = 1 + \tfrac38\epsilon a^2 + \cdots$ 로 바꾸는 것이다. 고정된 진동수로 전개하니 진짜 효과(진동수 이동)가 영년항이라는 *가짜 발산*으로 위장한다 (Ch2-05 에서 풀림).

---

## ⚙️ 제1원리 유도

**소수 식별·전개.** $\epsilon$ 이 무차원 소수(비선형 강도). 단순화를 위해 $a=1$ ($x(0)=1$) 로 두고 전개:

$$x(t;\epsilon) = x_0(t) + \epsilon\, x_1(t) + \epsilon^2 x_2(t) + \cdots. \tag{1}$$

**대입.** $(\star)$ 에 (1)을 넣는다. $\ddot x = \ddot x_0 + \epsilon\ddot x_1 + \cdots$. 비선형 항 $x^3$ 을 전개:

$$x^3 = (x_0 + \epsilon x_1 + \cdots)^3 = x_0^3 + 3\epsilon\, x_0^2 x_1 + \epsilon^2(3x_0^2 x_2 + 3x_0 x_1^2) + \cdots. \tag{2}$$

$(\star)$ 의 $\epsilon x^3$ 항이므로 (2)에 $\epsilon$ 을 곱해 차수가 하나씩 밀린다.

**차수별 분리.** $\epsilon$ 의 동일 차수 계수 $=0$:

$$\boxed{\;\epsilon^0:\quad \ddot x_0 + x_0 = 0\;} \tag{3a}$$

$$\boxed{\;\epsilon^1:\quad \ddot x_1 + x_1 = -\,x_0^3\;} \tag{3b}$$

$$\boxed{\;\epsilon^2:\quad \ddot x_2 + x_2 = -\,3 x_0^2 x_1\;} \tag{3c}$$

좌변 연산자는 모든 차수에서 **같다**: $\mathcal{L} = d^2/dt^2 + 1$ (정규 섭동의 반복 역연산, Ch2-01). 초기조건은 0차가 전부 떠맡는다: $x_0(0)=1,\ \dot x_0(0)=0$; $x_{n\geq1}(0)=\dot x_{n\geq1}(0)=0$.

**0차 해.** (3a): $x_0 = \cos t$. $\square$

**1차 우변의 분해 — 핵심 단계.** (3b)의 우변:

$$-x_0^3 = -\cos^3 t.$$

삼각 항등식 $\cos^3 t = \tfrac34\cos t + \tfrac14\cos 3t$ 를 쓰면:

$$\boxed{\;\ddot x_1 + x_1 = -\tfrac34\cos t \;-\; \tfrac14\cos 3t\;} \tag{4}$$

우변이 **두 부분**으로 갈라졌다:

- $-\tfrac14\cos 3t$ — **비공명(non-resonant)**: 진동수 $3$ 은 $\mathcal{L}$ 의 고유진동수 $1$ 과 다르다. 특수해 $x_1^{(\text{nr})} = \tfrac{1}{32}\cos 3t$ 는 유계. ($\ddot{} + 1$ 을 $\cos 3t$ 에 작용 → $(-9+1)A\cos3t = -\tfrac14\cos3t \Rightarrow A = \tfrac{1}{32}$.)
- $-\tfrac34\cos t$ — **공명(resonant)**: 진동수 $1$ 이 $\mathcal{L}$ 의 고유진동수와 **정확히 일치**. 이것이 *공명 forcing* 이다.

**공명 → 영년항.** $\mathcal{L}x_1 = -\tfrac34\cos t$ 의 특수해는 동차해 $\{\cos t, \sin t\}$ 와 공명하므로 $t$ 를 곱한 형태여야 한다. 시도 $x_1^{(\text{r})} = C\, t\sin t$:

$$\frac{d^2}{dt^2}(C t\sin t) + C t\sin t = C(2\cos t - t\sin t) + C t\sin t = 2C\cos t.$$

$2C\cos t = -\tfrac34\cos t \Rightarrow C = -\tfrac38$. 따라서

$$\boxed{\;x_1 = -\tfrac38\, t\sin t + \tfrac{1}{32}(\cos 3t - \cos t)\;} \tag{5}$$

(마지막 괄호는 초기조건 $x_1(0)=\dot x_1(0)=0$ 을 맞추는 동차항 보정.) **영년항** $-\tfrac38 t\sin t$ 가 정확히 등장했다 — 진폭이 시간에 비례해 자란다. $\square$

**왜 "영년(secular)"?** 천체역학에서 century(세기)에 걸쳐 천천히 누적되는 항을 secular 라 불렀다. 여기서도 $t\sin t$ 는 진동을 *변조*하며 천천히 커진다. 그러나 물리적 진폭은 보존되어야 하므로(에너지 보존), 이 발산은 **가짜** — 정규 섭동의 형식적 결함이다.

**누적되는 영년항.** (3c)의 2차에서는 $x_0^2 x_1$ 에 $t\sin t$ 가 곱해져 우변에 $t\cos t,\ t\sin 3t$ 등이 생기고, 특수해는 $\propto t^2$ 의 더 빠른 영년항을 낳는다. 일반적으로 $n$ 차에서 $t^n$ 영년항이 누적된다 — **차수를 높일수록 더 빨리 발산**한다(직관의 함정 1·2의 정량적 확인). $\square$

### 실험 1 — sympy 로 차수별 방정식 자동 도출 + 공명/비공명 분리

```python
import sympy as sp
from sympy.simplify.fu import TR8   # cosⁿ → 다중각(power-reduction)

t, eps = sp.symbols('t epsilon')
x0 = sp.Function('x0')(t)
x1 = sp.Function('x1')(t)
x2 = sp.Function('x2')(t)
x = x0 + eps*x1 + eps**2*x2

# Duffing: x'' + x + ε x³ = 0
expr = sp.expand(sp.diff(x, t, 2) + x + eps*x**3)

print("=== 차수별 방정식 (좌변 = 0) ===")
for n in range(3):
    print(f"ε^{n}:  {expr.coeff(eps, n)} = 0")

# 0차 해 대입: x0 = cos t  →  1차 방정식 우변 -x0³
sol0 = sp.cos(t)
# TR8 이 cos³t = (3/4)cos t + (1/4)cos 3t 로 거듭제곱을 다중각으로 환원
rhs1 = TR8(sp.expand(-(sol0**3)))
print("\n=== 1차 우변 -x0³ 의 삼각 분해 ===")
print("  -cos³t =", rhs1)                      # = -(3/4)cos t - (1/4)cos 3t

# 공명(cos t) 과 비공명(cos 3t) 계수 추출
print("  공명 계수 [cos t]   =", rhs1.coeff(sp.cos(t)))    # -3/4  (공명!)
print("  비공명 계수 [cos 3t] =", rhs1.coeff(sp.cos(3*t)))  # -1/4
print("\n  → cos t 계수 ≠ 0  ⇒  공명 forcing ⇒ 영년항 t·sin t 발생")
```

`TR8` (sympy 의 거듭제곱-환원 변환)이 $-\cos^3 t = -\tfrac34\cos t - \tfrac14\cos 3t$ 를 다중각 형태로 펼쳐, **$\cos t$ 계수가 0이 아님(공명)** 을 기호적으로 확인한다. (주의: `expand_trig` 는 $\cos 3t \to$ 거듭제곱 *방향*이라 여기선 `TR8` 을 쓴다.) 이 공명 계수 $\tfrac34$ 가 영년항 진폭 $\tfrac38$ 을 결정한다. $\square$

### 실험 2 — 1차 방정식을 sympy 로 직접 풀어 영년항 추출

```python
import sympy as sp
from sympy.simplify.fu import TR8

t = sp.symbols('t')
x1 = sp.Function('x1')

# 1차 방정식: x1'' + x1 = -cos³t = -(3/4)cos t - (1/4)cos 3t
rhs = TR8(sp.expand(-sp.cos(t)**3))     # 거듭제곱 → 다중각 환원
ode = sp.Eq(x1(t).diff(t, 2) + x1(t), rhs)

# 초기조건 x1(0)=0, x1'(0)=0
sol = sp.dsolve(ode, x1(t),
                ics={x1(0): 0, x1(t).diff(t).subs(t, 0): 0})
sol_simpl = sp.expand(sol.rhs)
print("x1(t) =", sol_simpl)             # -3 t sin(t)/8 - cos(t)/32 + cos(3t)/32

# 영년항 분리: 삼각함수를 1로 치환했을 때 t 가 남는 항 = 비유계 성장 항
def is_secular(term):
    s = term
    for f in term.atoms(sp.sin, sp.cos):
        s = s.subs(f, 1)
    return s.has(t)
secular = sum(term for term in sp.Add.make_args(sol_simpl) if is_secular(term))
print("\n영년항 (∝ t):", sp.simplify(secular))   # -(3/8) t sin t
print("⇒ x1 의 진폭이 t 에 비례해 발산: 정규 섭동의 균등 타당성 붕괴")
```

`dsolve` 가 1차 해 $x_1(t) = -\tfrac38 t\sin t + \tfrac1{32}(\cos 3t - \cos t)$ 를 내놓고, $t$ 에 비례하는 영년항 $-\tfrac38 t\sin t$ 가 명시적으로 분리된다 — 손 유도 (5)와 정확히 일치. $\square$

### 실험 3 — 순진한 섭동해 vs scipy 수치해 (영년항 발산 미리보기)

```python
import numpy as np
from scipy.integrate import solve_ivp
import matplotlib.pyplot as plt

eps = 0.1

# 순진한 2차 섭동해 (영년항 포함)
def naive(t, eps):
    x0 = np.cos(t)
    x1 = -3/8 * t*np.sin(t) + (np.cos(3*t) - np.cos(t))/32
    return x0 + eps*x1

# 수치 정적분 (참값)
def duffing(t, s):
    x, v = s
    return [v, -x - eps*x**3]
sol = solve_ivp(duffing, [0, 80], [1, 0], rtol=1e-11, atol=1e-13, max_step=0.02)

tt = np.linspace(0, 80, 4000)
plt.figure(figsize=(11, 4.5))
plt.plot(sol.t, sol.y[0], 'k', lw=1, label='수치해 (참값)')
plt.plot(tt, naive(tt, eps), 'r--', lw=1, label='순진한 섭동 (영년항)')
plt.axvline(1/eps, color='b', ls=':', label='유효성 붕괴 t ~ 1/ε')
plt.xlabel('t'); plt.ylabel('x(t)'); plt.legend(); plt.grid(alpha=.3)
plt.title(f'Duffing ε={eps}: 영년항이 진폭을 발산시킴 (참값은 유계)')
plt.tight_layout(); plt.show()

# 정량: t=40 에서 순진한 해의 진폭 vs 참값
print(f"t≈40: 순진한 해 = {naive(40, eps):.3f},  수치 참값 = {np.interp(40, sol.t, sol.y[0]):.3f}")
print("순진한 해의 포락선 ~ ε·(3/8)·t 로 자람 (틀림); 참값은 |x|≤1 유계")
```

수치 참값은 진폭이 $\lesssim 1$ 로 유계인데, 순진한 섭동해는 $\epsilon\cdot\tfrac38 t$ 의 포락선으로 부풀어 $t\sim1/\epsilon$ 근처에서 어긋나기 시작한다. 영년항의 파국이 눈앞에 보인다 — 그 정밀 분석이 Ch2-04 다. $\square$

---

## 🧪 실험·관측 증거

- **진폭-진동수 곡선의 휘어짐.** 딱딱해지는 용수철($\beta>0$)의 강제 진동에서, 공진 봉우리가 *오른쪽으로* 휘어진다(frequency pulling). 측정된 휘어짐 양 $\Delta\omega \approx \tfrac38\epsilon a^2$ 는 정확히 영년항이 가리키던 진동수 이동(Ch2-05) 과 일치한다 — 영년항은 *가짜 발산*이지만 그것이 인코딩한 진동수 이동은 *실측 가능한 진짜* 물리다.
- **비등시 진자.** 큰 진폭 진자의 주기가 $T = T_0(1 + \tfrac{1}{16}\theta_0^2 + \cdots)$ 로 길어짐(Ch1-03). 이 $\theta_0^2$ 보정이 Duffing 영년항이 인코딩한 진동수 이동의 물리적 발현이다.
- **분자 진동 스펙트럼.** 비조화성으로 진동 준위 간격이 등간격에서 벗어나 $\nu_n = \nu_0(n+\tfrac12) - \nu_0 x_e(n+\tfrac12)^2$ 로 줄어든다. 비조화 상수 $x_e$ 가 Duffing 형 $\epsilon x^3$ (또는 $x^4$) 항의 직접 측정값이다.
- **MEMS 공진기.** 미세 기계 공진기는 진폭이 커지면 Duffing 비선형성으로 공진 주파수가 이동·쌍안정해진다 — 센서 설계의 핵심 한계.

요점: 영년항 자체는 정규 섭동의 *형식적 결함*이지만, 그것이 발생하는 *위치와 계수*($\tfrac38$)는 진동수 이동이라는 측정 가능한 물리를 가리킨다. 실험 3 의 수치 비교가 그 결함의 모양을 보여준다.

---

## 🔬 경계

Duffing 정규 섭동이 깨지는 **구체적 경계**:

**경계 1 — 영년항에 의한 균등 타당성 붕괴.** 1차 해 $x_1 \supset -\tfrac38 t\sin t$ 의 진폭이 $t$ 에 비례한다. 따라서 보정 항의 크기는 $|\epsilon x_1| \sim \tfrac38\epsilon t$. **구체적 실패 시각:** $\epsilon x_1 \sim x_0 = O(1)$ 이 되는 $t$, 곧

$$t_{\text{붕괴}} \sim \frac{1}{\epsilon}.$$

$\epsilon=0.1$ 이면 $t \sim 10$ 부터 순진한 해가 참값에서 이탈한다(실험 3). 이것이 $t = O(1)$ 에서만 균등하게 타당한 정규 섭동의 **시간 경계**다.

**경계 2 — 차수 증가가 악화시킴.** 2차 $x_2 \propto t^2$, $n$ 차 $\propto t^n$. 차수를 높일수록 *더 빨리* 발산한다 → "더 많은 항 = 더 정확" 의 명백한 반례. 어떤 유한 차수도 $t\sim1/\epsilon$ 을 넘지 못한다 — 균등 타당성은 차수가 아니라 *형식*의 문제다.

**경계 3 — 큰 진폭에서 비선형성 자체의 비섭동화.** $\epsilon a^2$ 가 더 이상 작지 않으면($a$ 큰 진자, $\theta_0 \to \pi$) 멱급수의 무차원 소수 $\epsilon a^2$ 가 $O(1)$ 이 되어 섭동 전체가 무의미해진다. 진자의 경우 $\theta_0\to\pi$ 에서 주기가 $\to\infty$ (분리점, separatrix) — 멱급수로 도달 불가능한 비섭동 영역.

세 경계는 모두 *"공명이 시간 영역에서 통제 불능의 누적을 낳는다"* 의 발현이다. **그 누적이 가짜임을 알고(에너지 보존), 진동수 이동으로 재해석해 유계해를 회복하는 것이 Ch2-05 의 다중 스케일·Poincaré–Lindstedt 다.** 근사가 깨지는 곳(영년항)에 새 방법(다중 스케일)이 있다.

---

## 🧬 횡단 원리

- **공명 = 위험 신호.** 우변이 좌변 연산자의 고유모드와 일치하면 특수해가 발산한다 — 이것은 강제 진동(forced oscillator)의 공명, LCR 회로의 공진, 양자 축퇴 섭동론의 발산, NMR 의 Rabi 진동까지 *같은 수학*이다. "고유진동수와 일치하는 forcing → 선형 성장" 은 보편 원리다.
- **가용성 조건(solvability).** 공명항을 *제거*하는 조건(다음 장)이 Fredholm 가용성 조건이다 — 우변이 동차해(=영공간 핵)와 직교해야 유계해 존재. 이 조건이 진폭·진동수의 느린 방정식을 낳는다. 같은 구조가 분기 이론, 비선형 모드 결합, 양자 축퇴 분해에서 반복된다.
- **스케일 분리의 붕괴.** 영년항은 "빠른 진동" 과 "느린 변조" 두 시간 스케일이 섞였다는 신호다. 분리를 명시적으로 도입하는 것(다중 스케일 $T=\epsilon t$)이 치유책 — 재규격화군(Ch7)의 원형.
- **진폭-진동수 결합.** 비선형 진동수가 진폭에 의존($\omega = \omega(a)$)하는 것은 KAM 이론(L1)·자기진동(self-oscillation)의 핵심이다.

---

## 🪜 창발

- **L1 진동·혼돈.** Duffing 의 영년항 → 다중 스케일 → 진폭·위상 느린 동역학. 강제·감쇠 Duffing 은 *혼돈*(strange attractor)의 표준 모형이며, 약한 비선형 진동의 KAM 토러스가 여기서 창발한다.
- **공명 중첩 → 혼돈.** 여러 공명이 겹치면(Chirikov 기준) KAM 토러스가 부서지고 혼돈이 창발한다 — 공명항의 통제 불능이 거시적 혼돈으로 올라간다.
- **L3 양자 비조화 진동자.** $\epsilon x^4$ 비조화 진동자의 에너지 준위 섭동은 *발산하는 점근급수*(Bender–Wu)를 낳는다 — Duffing 영년항의 양자적 사촌. 그 발산이 비섭동 효과(인스탄톤)를 가린다(Ch4-04, L3).
- **진동수 이동 = 재규격화.** "고정된 진동수로 전개하면 영년항, 진동수를 재정의하면 유계" 는 재규격화(Ch7)의 가장 단순한 사례 — 매개변수($\omega$)를 차수별로 재정의해 발산을 흡수한다.

**Duffing 의 작은 $\epsilon x^3$ 가, 영년항을 거쳐 위 레이어의 혼돈·재규격화·비섭동 물리로 가는 문을 연다.**

---

## 📐 예측·반증

**예측 1.** Duffing $\ddot x + x + \epsilon x^3=0$ 의 1차 섭동해는 영년항 $-\tfrac38\epsilon t\sin t$ 를 포함한다. → 순진한 섭동해의 진폭이 $\propto \epsilon t$ 로 자라는지(실험 3) 확인. 안 자라면 우변 분해(공명 계수 $\tfrac34$)가 틀린 것.

**예측 2.** 순진한 섭동해와 수치 참값의 어긋남이 시작되는 시각은 $t \sim 1/\epsilon$. → $\epsilon$ 을 절반으로 줄이면 어긋남 시각이 2배로 늦춰지는지 측정(반증 가능).

**예측 3 (진동수 이동).** 영년항이 인코딩한 진동수 이동은 $\omega = 1 + \tfrac38\epsilon a^2 + O(\epsilon^2)$ (Ch2-05 에서 도출). → 진폭 $a$ 를 키울 때 진동 주기가 $T \approx 2\pi(1 - \tfrac38\epsilon a^2)$ 로 *짧아지는지*($\epsilon>0$, hardening) 수치/실험으로 측정.

**반증 가능성.** "Duffing 은 정규 섭동으로 장시간 풀린다" 는 주장은, 순진한 해가 $t\sim1/\epsilon$ 에서 참값과 위상이 어긋나는 것으로 반증된다(Ch2-04 에서 정량 측정).

---

## 🤔 다음 질문

우리는 Duffing 정규 섭동의 1차 우변에서 **공명 $\cos t$** 를 분리하고, 그것이 영년항 $-\tfrac38 t\sin t$ 를 낳음을 sympy 로 자동 도출했다. 영년항의 *발생*은 진단했다.

하지만 핵심은 아직 남았다. (1) 이 영년항이 *정확히 어떻게* 순진한 해를 발산시키는가 — $t\sin t$ 의 포락선이 어떻게 진폭을 부풀리는가? (2) 유효성이 붕괴하는 시각 $t\sim1/\epsilon$ 을 수치로 정밀하게 측정하면, 위상 어긋남은 어떤 모양인가? (3) 에너지 보존이 명령하는 *유계*해와 발산하는 섭동해의 모순을 어떻게 화해시키는가?

다음 문서 Ch2-04 는 영년항의 파국을 scipy 수치해와 나란히 놓고 정밀 해부하며, 정규 섭동이 *왜 틀렸는지*를 못 박는다. 그 다음 Ch2-05 가 다중 스케일·Poincaré–Lindstedt 로 진동수를 $\omega = 1 + \tfrac38\epsilon + \cdots$ 보정해 유계해를 회복한다.

> 다음 질문: 공명이 낳은 $t\sin t$ 는 *어떻게* 정규 섭동을 틀리게 만들고, 그 붕괴는 정확히 *언제* 시작되는가?

---

🧩 **Principle** — 무차원 소수 $\epsilon$ 에 대해 $x=\sum_n\epsilon^n x_n$ 으로 전개하면 같은 연산자 $\mathcal{L}=d^2/dt^2+1$ 의 반복 역연산이 되고, 1차 우변 $-\cos^3 t = -\tfrac34\cos t - \tfrac14\cos3t$ 에서 공명($\cos t$)과 비공명($\cos3t$)이 갈라진다.

🔬 **Boundary** — 공명항이 영년항 $-\tfrac38 t\sin t$ 를 낳아 균등 타당성이 $t\sim1/\epsilon$ 에서 붕괴; 차수를 높이면 $t^n$ 으로 더 빨리 발산; 큰 진폭($\epsilon a^2\sim1$, $\theta_0\to\pi$)에서 비섭동.

🪜 **Emergence** — 영년항 → L1 다중 스케일·KAM·혼돈, 진동수 이동 → 재규격화(Ch7)의 원형, 발산 점근급수 → L3 비조화 진동자·비섭동 인스탄톤.

## 🤔 연습문제

### 문제 1 (기초)
$\cos^3 t = \tfrac34\cos t + \tfrac14\cos 3t$ 임을 보이고, Duffing 1차 우변 $-\cos^3 t$ 에서 어느 항이 공명인지 밝혀라.

<details><summary>해설</summary>

오일러 공식 또는 배각공식: $\cos 3t = 4\cos^3 t - 3\cos t \Rightarrow \cos^3 t = \tfrac14(\cos 3t + 3\cos t) = \tfrac34\cos t + \tfrac14\cos 3t$. ✓

1차 방정식 $\ddot x_1 + x_1 = -\cos^3 t = -\tfrac34\cos t - \tfrac14\cos 3t$.

좌변 연산자 $\mathcal{L}=d^2/dt^2+1$ 의 고유진동수는 $1$ (동차해 $\cos t, \sin t$). 따라서:
- $-\tfrac34\cos t$: 진동수 $1$ = 고유진동수 → **공명** → 영년항 $t\sin t$ 발생.
- $-\tfrac14\cos 3t$: 진동수 $3 \neq 1$ → 비공명 → 유계 특수해 $\tfrac1{32}\cos3t$.

공명항의 계수 $\tfrac34$ 가 영년항 진폭 $\tfrac38 = \tfrac34/2$ ($t\sin t$ 시도 시 나오는 인수 2)를 결정한다. $\square$
</details>

### 문제 2 (심화)
$\ddot x_1 + x_1 = -\tfrac34\cos t$ 의 특수해가 $-\tfrac38 t\sin t$ 임을 시도해(ansatz)로 직접 유도하고, 일반 forcing $F\cos t$ 에 대한 영년항 진폭을 구하라.

<details><summary>해설</summary>

공명 forcing 이므로 ansatz $x_1^{(r)} = t(A\cos t + B\sin t)$. 미분:
$\dot x_1^{(r)} = (A\cos t + B\sin t) + t(-A\sin t + B\cos t)$,
$\ddot x_1^{(r)} = 2(-A\sin t + B\cos t) + t(-A\cos t - B\sin t)$.

$\ddot x_1^{(r)} + x_1^{(r)} = 2(-A\sin t + B\cos t) + t(-A\cos t - B\sin t) + t(A\cos t + B\sin t)$
$= -2A\sin t + 2B\cos t$ (t 항 상쇄).

이를 $-\tfrac34\cos t$ 와 비교: $-2A=0 \Rightarrow A=0$; $2B = -\tfrac34 \Rightarrow B = -\tfrac38$.
따라서 $x_1^{(r)} = -\tfrac38 t\sin t$. ✓

**일반화:** $\ddot x_1 + x_1 = F\cos t$ 면 $2B = F \Rightarrow B = F/2$, 영년항 $= \tfrac{F}{2} t\sin t$. 진폭은 *공명 forcing 계수의 절반*. Duffing 은 $F = -\tfrac34 \Rightarrow$ 영년항 $-\tfrac38 t\sin t$. 핵심 교훈: **영년항 진폭 = 공명 성분의 절반에 비례, $t$ 의 1제곱.** $\square$
</details>

### 문제 3 (논문 비평)
어느 공학 논문이 MEMS 공진기를 Duffing 으로 모형화하고 "정규 섭동 2차까지로 큰 진폭·장시간 응답을 예측" 했다고 보고한다. 영년항 관점에서 비판하라.

<details><summary>해설</summary>

**비판 1 — 장시간 무효.** 정규 섭동은 영년항 $-\tfrac38\epsilon t\sin t$ (및 2차의 $\propto t^2$) 때문에 $t = O(1)$ 에서만 균등 타당하다. "장시간 응답" 예측은 $t \gtrsim 1/\epsilon$ 에서 *형식적으로 발산*하므로 무효다. 2차까지 갔다는 것은 오히려 $t^2$ 영년항을 추가했을 뿐, 장시간에서 *더 빨리* 틀린다.

**비판 2 — 큰 진폭 무효.** 무차원 소수는 사실 $\epsilon a^2$ 다. "큰 진폭" 에서는 $\epsilon a^2$ 가 $O(1)$ 이 되어 멱급수 전체가 발산한다. MEMS 의 쌍안정·풀인(pull-in) 같은 강한 비선형 현상은 *비섭동* 영역으로, 어떤 유한 차수 섭동도 포착 못 한다.

**비판 3 — 진동수 이동 누락.** Duffing 의 핵심 물리는 진폭 의존 진동수 $\omega = 1 + \tfrac38\epsilon a^2$ (frequency pulling). 정규 섭동은 진동수를 $1$ 에 고정하므로 이 *측정 가능한 주 효과*를 영년항이라는 가짜 발산으로 위장한다. MEMS 센서의 공진 주파수 이동을 예측하려면 다중 스케일/Poincaré–Lindstedt 가 *필수*다.

**올바른 방법.** 진폭·장시간 응답은 다중 스케일($T=\epsilon t$)로 느린 진폭·위상 방정식을 세우거나, Poincaré–Lindstedt 로 진동수를 보정해야 한다(Ch2-05). 논문은 "차수를 높여서" 가 아니라 "형식을 바꿔서" 해결했어야 한다 — 균등 타당성은 차수의 문제가 아니다. $\square$
</details>

---
<div align="center">

[◀ 이전: 대수방정식 섭동](02-algebraic-perturbation.md) · [📚 README](../README.md) · [다음: 영년항 문제 ▶](04-secular-terms.md)

</div>

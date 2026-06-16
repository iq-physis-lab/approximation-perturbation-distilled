# ⚛️ 대수방정식 섭동

*근이 어떻게 이동하는가 — 그리고 언제 근 하나가 통째로 사라지는가: 정규와 특이를 가르는 첫 칼날.*

---

## 🎯 핵심 질문

가장 단순한 섭동 무대는 미분도, 적분도, 연산자도 없는 **대수방정식**이다. 다항식 $P(x;\epsilon)=0$ 에서 작은 무차원 소수 $\epsilon$ 이 계수를 살짝 흔들 때, **근은 어디로 이동하는가?**

$\epsilon = 0$ 의 근 $x_0$ 를 알면, $\epsilon \neq 0$ 의 근을

$$x(\epsilon) = x_0 + \epsilon x_1 + \epsilon^2 x_2 + \cdots$$

로 전개해 차수별로 $x_1, x_2, \dots$ 를 읽어낼 수 있을까? **대부분은 그렇다** — 이것이 정규 대수 섭동이다. 하지만 핵심 질문은 그 다음이다: **언제 이 멱급수 형식 자체가 무너지는가?**

극적인 반례가 있다. $\epsilon x^2 + x - 1 = 0$ 은 $\epsilon \neq 0$ 일 때 *두 개*의 근을 갖지만, $\epsilon = 0$ 에서는 *하나*뿐이다 ($x = 1$). 나머지 근은 $\epsilon \to 0$ 에서 $\to \infty$ 로 달아난다. 멱급수 $x_0 + \epsilon x_1 + \cdots$ 는 그 사라지는 근을 *원리적으로 표현할 수 없다*. 이 한 줄짜리 방정식이 **정규 vs 특이** 섭동의 본질을 — Ch3 의 미분방정식 특이성을 예고하며 — 가장 투명하게 드러낸다. $\square$

> "근을 구했다" 고 말하는 것과, *왜* 한 근은 멱급수로 잡히고 다른 근은 형식 자체를 바꿔야 하는지를 차수 세기로 유도하는 것은 다르다.

---

## 🌍 어디서 나타나나

대수방정식 섭동은 추상적 연습이 아니라, **거의 모든 물리 문제의 마지막 단계**에 숨어 있다.

- **분산 관계(dispersion relation).** 플라스마·고체·광학에서 모드의 진동수·파수는 다항식(또는 초월) 방정식의 근이다. 약한 결합·작은 감쇠 $\epsilon$ 가 근(=고유진동수)을 이동시킨다. 근의 이동이 곧 모드 분리(level splitting)·감쇠율이다.
- **고유값 문제.** 행렬 $A + \epsilon B$ 의 고유값은 특성다항식 $\det(A + \epsilon B - \lambda I) = 0$ 의 근이다. 양자 섭동론의 에너지 보정이 본질적으로 *이 대수 섭동*이다 (→ L3). 축퇴(degenerate) 고유값이 갈라지는 것은 근의 분기다.
- **평형점·고정점.** 비선형 동역학에서 평형점은 $f(x;\epsilon)=0$ 의 근이다. 매개변수 $\epsilon$ 변화에 따른 평형점 이동·생성·소멸이 분기(bifurcation)이며, *근이 사라지는* 안장-마디 분기(saddle-node)는 본 장의 특이 사례와 정확히 같은 구조다.
- **상태방정식·임계점.** 반데르발스 기체 등에서 등온선의 변곡·임계점이 다항식 근의 합류(coalescence)로 나타난다.

요컨대 대수 섭동은 **"근의 운명"** 을 묻는다 — 이동하는가, 갈라지는가, 사라지는가. 이 세 운명이 정규·축퇴·특이 섭동의 원형이다.

---

## 🔍 직관의 함정

**함정 1 — "근은 늘 연속적으로 움직인다."** 직관은 "$\epsilon$ 을 조금 바꾸면 근도 조금 움직인다" 고 속삭인다. 최고차 계수가 *0이 되지 않는 한* 맞다. 하지만 최고차 계수 자체가 $\epsilon$ 에 비례하면($\epsilon x^2 + \cdots$), $\epsilon \to 0$ 에서 차수가 줄고 근이 무한대로 *불연속적으로* 달아난다. **근의 개수가 보존되지 않는다.**

**함정 2 — "멱급수가 유일한 전개다."** $x = x_0 + \epsilon x_1 + \cdots$ 만이 전개라고 믿으면 특이 근을 영영 못 본다. 사라지는 근은 $x \sim \epsilon^{-1}$ 처럼 *음의 거듭제곱*으로 시작해야 한다. 올바른 ansatz 는 $x = \epsilon^{\alpha}(y_0 + \epsilon y_1 + \cdots)$ 로, 지수 $\alpha$ 를 **dominant balance** 로 결정해야 한다 (Ch3 의 핵심 기법).

**함정 3 — "축퇴는 신경 안 써도 된다."** $\epsilon=0$ 에서 두 근이 *겹치면*(중근), 단순 멱급수가 깨진다. 갈라지는 근은 흔히 $x = x_0 \pm \sqrt{\epsilon}\,x_{1/2} + \cdots$ 처럼 **반정수 거듭제곱(Puiseux 급수)** 으로 전개된다. $\epsilon$ 의 정수 멱급수만 시도하면 모순(예: $0 = $ 상수)에 부딪힌다.

**함정 4 — "정규면 항상 수렴한다."** 정규 대수 섭동의 멱급수는 *유한 수렴 반경*을 가지며, 그 반경은 가장 가까운 분기점(근이 합류하는 $\epsilon$ 값)까지의 거리다. 그 안에서만 멱급수가 타당하다. "정규" 는 "수렴 반경 무한" 을 뜻하지 않는다.

---

## ⚙️ 제1원리 유도

### 정규 사례 — 근의 이동

방정식

$$P(x;\epsilon) = x^2 - (1+\epsilon)x + \epsilon = 0 \tag{1}$$

을 보자. $\epsilon = 0$: $x^2 - x = 0 \Rightarrow x_0 \in \{0, 1\}$ — 두 단순근. 최고차 계수($x^2$ 의 계수 $= 1$)가 $\epsilon$ 에 무관하므로 차수가 보존된다 → **정규**가 기대된다.

**소수 식별·전개.** $\epsilon$ 이 무차원 소수. $x_0 = 1$ 가지에서

$$x = 1 + \epsilon x_1 + \epsilon^2 x_2 + \cdots. \tag{2}$$

**대입·차수 분리.** (2)를 (1)에 넣고 $\epsilon$ 멱급수로 정리한다. $x^2 = 1 + 2\epsilon x_1 + \epsilon^2(x_1^2 + 2x_2) + \cdots$, $(1+\epsilon)x = 1 + \epsilon(1 + x_1) + \epsilon^2(x_1 + x_2) + \cdots$. 따라서

$$P = \big[1 - 1 + 0\big] + \epsilon\big[2x_1 - 1 - x_1 + 1\big] + \epsilon^2\big[x_1^2 + 2x_2 - x_1 - x_2\big] + \cdots$$

각 차수 $= 0$:

$$\boxed{\;\epsilon^0:\ 0 = 0\ \checkmark\;}\qquad \boxed{\;\epsilon^1:\ x_1 = 0\;}\qquad \boxed{\;\epsilon^2:\ x_1^2 + x_2 - x_1 = 0 \Rightarrow x_2 = x_1 - x_1^2 = 0\;}$$

흥미롭게도 $x_0=1$ 가지는 $x = 1 + O(\epsilon^3)$. (실은 (1)을 인수분해하면 $x^2-(1+\epsilon)x+\epsilon = (x-1)(x-\epsilon)$ 이므로 두 근은 정확히 $x = 1$ 과 $x = \epsilon$.) 정규 섭동이 정확한 근 $x=1$ 을 0차에서, 그리고 $x = \epsilon$ 을 $x_0=0$ 가지에서 ($x_1 = 1$, 이후 0) 깨끗이 잡는다. $\square$

이번엔 인수분해되지 않는 진짜 섭동 $x^2 - (1+\epsilon)x + 1 = 0$ ($\epsilon=0$ 에서 중근 $x=1$ 직전) 대신, 두 단순근이 *이동*하는 표준 예 $x^2 - x + \epsilon = 0$ 을 보자. $\epsilon=0$: $x_0 \in\{0,1\}$. $x_0=1$ 가지: $x=1+\epsilon x_1 + \cdots$ 대입 →

$$\epsilon^1:\ 2x_1 - x_1 + 1 = 0 \Rightarrow x_1 = -1.$$
$$\epsilon^2:\ x_1^2 + 2x_2 - x_2 = 0 \Rightarrow x_2 = -x_1^2 = -1.$$

따라서 $x = 1 - \epsilon - \epsilon^2 + \cdots$. 정확근 $x = \tfrac12(1+\sqrt{1-4\epsilon})$ 의 Taylor 전개와 일치한다. **근이 $-\epsilon$ 만큼 부드럽게 이동** — 정규 섭동의 전형. $\square$

### 특이 사례 — 근의 소멸

이제 반례

$$\epsilon x^2 + x - 1 = 0 \tag{3}$$

을 보자. **최고차 계수가 $\epsilon$** 이다. $\epsilon=0$: 방정식이 $x - 1 = 0$ 으로 *차수가 떨어져* 근이 $x=1$ **하나뿐**. 그러나 $\epsilon \neq 0$ 에서는 이차식이므로 *두* 근. 한 근이 어디론가 사라졌다.

**정규 시도가 실패함을 보이기.** $x = x_0 + \epsilon x_1 + \cdots$ 를 (3)에 넣으면:

$$\epsilon(x_0 + \cdots)^2 + (x_0 + \epsilon x_1 + \cdots) - 1 = 0.$$
$$\epsilon^0:\ x_0 - 1 = 0 \Rightarrow x_0 = 1.\qquad \epsilon^1:\ x_0^2 + x_1 = 0 \Rightarrow x_1 = -1.$$

이렇게 *정규 가지* $x = 1 - \epsilon + 2\epsilon^2 - \cdots$ 하나는 얻는다. 하지만 **두 번째 근은 멱급수로 결코 나타나지 않는다** — 모든 $x_n$ 이 유한한데, 사라진 근은 $\to\infty$ 다. $\square$

**올바른 재척도(rescaling).** 큰 근을 잡으려면 ansatz 를 바꾼다. 사라진 근이 큰 만큼, 균형 잡힐 척도를 dominant balance 로 찾자. (3)의 세 항: $\epsilon x^2,\ x,\ 1$. 큰 근에서는 첫 두 항이 균형을 이뤄야 한다(셋째 $1$ 은 상대적으로 무시):

$$\epsilon x^2 \sim x \quad\Rightarrow\quad x \sim \frac{1}{\epsilon}.$$

따라서 $x = X/\epsilon$ 로 재척도하면 (3)은

$$\epsilon \cdot \frac{X^2}{\epsilon^2} + \frac{X}{\epsilon} - 1 = 0 \quad\Rightarrow\quad \frac{X^2 + X}{\epsilon} - 1 = 0 \quad\Rightarrow\quad X^2 + X - \epsilon = 0.$$

이제 *이것*이 정규다! $X = X_0 + \epsilon X_1 + \cdots$, $\epsilon=0$: $X_0(X_0+1)=0 \Rightarrow X_0 \in \{0, -1\}$. $X_0 = -1$ 가지가 큰 근: $\epsilon^1$ 차수 $2X_0 X_1 + X_1 - 1 = 0 \Rightarrow -2X_1 + X_1 = 1 \Rightarrow X_1 = -1$. 정리하면 $X = -1 - \epsilon + \cdots$, 곧

$$\boxed{\;x = \frac{X}{\epsilon} = -\frac{1}{\epsilon} - 1 + O(\epsilon)\;}$$

라는 **$\epsilon^{-1}$ 로 시작하는 특이 가지**를 회복한다 (정확근 $x=\tfrac{-1-\sqrt{1+4\epsilon}}{2\epsilon} = -\tfrac1\epsilon - 1 + \epsilon - \cdots$ 와 일치). $X_0 = 0$ 가지는 앞서의 정규 근 $x \to 1$ 을 되준다. $\square$

**핵심 교훈:** 정규/특이를 가르는 것은 **최고차 계수가 $\epsilon$ 에 의해 소멸하는가** 다. 소멸하면 차수가 떨어지고, 근 하나가 멱급수 밖($\epsilon^{-1}$)으로 달아나며, 올바른 척도를 dominant balance 로 찾아야 한다. 이것이 Ch3 의 미분방정식 특이 섭동($\epsilon y'' + \cdots$, 최고차 도함수 소멸 → 경계층)의 **대수적 원형**이다. $\square$

### 실험 1 — sympy 로 정규 근 이동 vs 특이 근 소멸

```python
import sympy as sp

eps = sp.symbols('epsilon', positive=True)

# ── (A) 정규 사례: x² - x + ε = 0,  x0 = 1 가지
print("=== 정규: x² - x + ε = 0 (x0=1 가지) ===")
xs = sp.symbols('x0 x1 x2 x3')
x = sum(c*eps**n for n, c in enumerate(xs))
P = sp.expand(x**2 - x + eps)
subs = {xs[0]: 1}
for n in range(1, 4):
    c = P.coeff(eps, n).subs(subs)
    subs[xs[n]] = sp.solve(c, xs[n])[0]
print("  x(ε) ≈", sp.expand(sum(subs[xs[n]]*eps**n for n in range(4))))
# 정확근과 비교
exact = (1 + sp.sqrt(1 - 4*eps))/2
print("  정확근 Taylor:", sp.series(exact, eps, 0, 4))

# ── (B) 특이 사례: ε x² + x - 1 = 0
print("\n=== 특이: ε x² + x - 1 = 0 ===")
# (1) 정규 가지 (작은 근)
subs2 = {xs[0]: 1}
Q = sp.expand(eps*x**2 + x - 1)
for n in range(1, 4):
    c = Q.coeff(eps, n).subs(subs2)
    subs2[xs[n]] = sp.solve(c, xs[n])[0]
print("  정규(작은) 근:", sp.expand(sum(subs2[xs[n]]*eps**n for n in range(4))))
# (2) 재척도 x = X/ε → X² + X - ε = 0
X = sp.symbols('X0 X1 X2')
Xexp = sum(c*eps**n for n, c in enumerate(X))
R = sp.expand(Xexp**2 + Xexp - eps)
subsX = {X[0]: -1}        # 큰 근 가지
for n in range(1, 3):
    c = R.coeff(eps, n).subs(subsX)
    subsX[X[n]] = sp.solve(c, X[n])[0]
Xser = sum(subsX[X[n]]*eps**n for n in range(3))
print("  특이(큰) 근 x = X/ε:", sp.expand(Xser/eps))
```

이 코드는 정규 가지가 $x = 1 - \epsilon - \epsilon^2 - \cdots$ 로 부드럽게 이동하고, 특이 가지가 $x = -1/\epsilon - 1 + \cdots$ 로 $\epsilon^{-1}$ 에서 시작함을 *기호적으로* 확인한다. 정규 멱급수로는 둘째 근을 영영 볼 수 없음이 명백해진다. $\square$

### 실험 2 — 근의 운명을 수치로 추적 (정규는 머물고 특이는 달아난다)

```python
import numpy as np
import matplotlib.pyplot as plt

eps = np.logspace(-3, -0.3, 200)   # ε: 0.001 → 0.5

# 정규: x² - x + ε = 0  →  두 근 모두 유한, [0,1] 근처
reg = np.array([np.sort(np.roots([1, -1, e])) for e in eps])
# 특이: ε x² + x - 1 = 0  →  한 근 ~1, 한 근 ~ -1/ε (달아남)
sing = np.array([np.sort(np.roots([e, 1, -1])) for e in eps])

fig, ax = plt.subplots(1, 2, figsize=(12, 4.5))
ax[0].plot(eps, reg[:, 0], label='근 1'); ax[0].plot(eps, reg[:, 1], label='근 2')
ax[0].set_title('정규: x² - x + ε = 0 (두 근 모두 유계)')
ax[0].set_xlabel('ε'); ax[0].set_ylabel('근'); ax[0].legend(); ax[0].grid(alpha=.3)

ax[1].plot(eps, sing[:, 1], label='정규 근 → 1')
ax[1].plot(eps, sing[:, 0], label='특이 근 ~ -1/ε (달아남)')
ax[1].plot(eps, -1/eps, 'k--', alpha=.5, label='-1/ε 예측')
ax[1].set_title('특이: ε x² + x - 1 = 0 (한 근이 -∞로)')
ax[1].set_xlabel('ε'); ax[1].set_ylabel('근'); ax[1].set_yscale('symlog')
ax[1].legend(); ax[1].grid(alpha=.3)
plt.tight_layout(); plt.show()

# 특이 근이 -1/ε 를 따르는지 정량 확인
print("ε        특이근        -1/ε        비율")
for e in [0.1, 0.01, 0.001]:
    r = np.sort(np.roots([e, 1, -1]))[0]
    print(f"{e:<8} {r:<12.4f} {-1/e:<12.4f} {r/(-1/e):.4f}")
```

오른쪽 그림에서 특이 근이 $-1/\epsilon$ 점선을 정확히 따라 $\epsilon\to0$ 에서 $-\infty$ 로 달아남이 보인다 — 멱급수가 잡을 수 없는 운명이 수치로 확인된다. $\square$

---

## 🧪 실험·관측 증거

- **양자 준위 분리.** 약한 섭동 $\epsilon V$ 가 켜진 두준위계의 에너지는 $2\times2$ 행렬의 고유값 = 특성다항식 근이다. 비축퇴면 근이 $\propto\epsilon^2$ 로 부드럽게 밀린다(정규, 2차 섭동); 축퇴면 $\propto|\epsilon|$ 로 *갈라진다*(반정수 멱급수의 물리적 화신 — avoided crossing). 분광학에서 직접 측정된다.
- **안장-마디 분기.** $\dot x = \epsilon - x^2$ 의 고정점은 $x = \pm\sqrt\epsilon$. $\epsilon$ 이 양에서 음으로 가면 두 고정점이 합류해 *사라진다* — 본 장의 "근의 소멸" 이 동역학으로 실현된 것. 레이저 문턱, 좌굴(buckling), 임계 현상에서 관측된다.
- **분산 관계의 감쇠 모드.** 약한 점성·저항 $\epsilon$ 가 진동수 근에 작은 허수부를 더한다 — 근의 이동이 곧 감쇠율 측정값과 일치한다.

실험 2 의 수치 추적이 보여주듯, "근이 머무는가 달아나는가" 는 *측정 가능한* 구분이다. 최고차 계수가 작아지는(예: 질량→0, 점성→0) 극한에서 모드 하나가 무한 진동수로 달아나는 것이 특이 섭동의 관측적 서명이다.

---

## 🔬 경계

대수 섭동에서 정규 전개가 깨지는 **구체적 경계**는 세 가지다.

**경계 1 — 최고차 계수의 소멸 (특이성).** $\epsilon x^2 + x - 1 = 0$ 처럼 최고차 계수가 $\propto\epsilon$ 이면, $\epsilon=0$ 에서 차수가 $2\to1$ 로 떨어진다. **구체적 실패:** 멱급수 $\sum_n\epsilon^n x_n$ 의 모든 항이 유한한데 사라진 근은 $\sim\epsilon^{-1}\to\infty$. 정규 가지 하나만 잡고 나머지를 *원리적으로* 놓친다. 재척도 $x = X/\epsilon$ 가 필요. 이것이 Ch3 의 $\epsilon y'' + y' + y=0$ (해 개수 $2\to1$, 경계층)의 직계 조상이다.

**경계 2 — 근의 합류(분기점)·축퇴.** $\epsilon=0$ 에서 두 근이 겹치면(중근), 정수 멱급수가 모순을 낳는다. **구체적 실패:** $x^2 - 2x + (1-\epsilon)=0$ 은 $\epsilon=0$ 에서 중근 $x=1$; 정규 전개 $x=1+\epsilon x_1+\cdots$ 를 넣으면 $\epsilon^1$ 차수에서 $0\cdot x_1 = \text{const}\neq0$ 모순. 올바른 형식은 $x = 1\pm\sqrt\epsilon + \cdots$ (Puiseux). 멱급수의 **수렴 반경 = 가장 가까운 분기점까지 거리**.

**경계 3 — 수렴 반경의 한계.** 정규 근의 멱급수조차 무한히 타당하지 않다. $x^2 - x + \epsilon=0$ 의 근 $\tfrac12(1\pm\sqrt{1-4\epsilon})$ 는 $\epsilon = 1/4$ 에서 두 근이 합류(판별식 0)하므로, 멱급수의 수렴 반경은 정확히 $|\epsilon| < 1/4$. **구체적 실패:** $\epsilon > 1/4$ 에서 근이 복소수가 되어 실수 멱급수가 발산.

세 경계는 모두 "멱급수의 정수 차수 구조가 근의 진짜 분기 구조를 담는가" 라는 한 질문의 변주다. **근의 운명이 멱급수의 형식을 넘어서는 순간이 곧 특이성이고, 거기에 새 물리(분기·경계층·상전이)가 있다.**

---

## 🧬 횡단 원리

- **Dominant balance.** 특이 근을 잡는 재척도 $x\sim\epsilon^{-1}$ 는 "어떤 항들이 균형을 이루는가" 를 묻는 dominant balance 의 첫 등장이다. 같은 기법이 경계층 두께(Ch3-02), WKB 위상(Ch3-04), 라플라스 법의 안장점(Ch4-02)을 결정한다 — 모두 *"지배하는 항을 찾아 척도를 맞춘다"*.
- **차수 붕괴 = 특이성.** "최고차가 $\epsilon$ → 차수 감소 → 자유도 소실" 은 대수(근 개수), 미분(경계조건 개수), 고유값(상태 개수)에서 동일하게 반복된다. 특이 섭동의 보편 문법.
- **분기 = 근의 합류.** 근이 합류·소멸하는 곳이 곧 분기점이며, 동역학(L1)·상전이(L2)의 임계점과 같은 수학이다. 임계 지수 $\propto|\epsilon|^{1/2}$ 는 Puiseux 급수의 반정수 지수 그 자체다.
- **재규격화의 씨앗.** 큰 근이 $\epsilon^{-1}$ 로 달아나는 것은 "무한대가 작은 매개변수에 숨어 있다" 는 신호 — cutoff·재규격화(Ch7)의 가장 단순한 전조다.

---

## 🪜 창발

- **L1 동역학·분기.** 근의 소멸·합류는 안장-마디·갈래(pitchfork) 분기로 창발한다. 본 장의 $x=\pm\sqrt\epsilon$ 가 곧 분기 다이어그램의 포물선이다.
- **L2 상전이.** 자유에너지 극값(=근)의 합류가 1차/2차 상전이의 수학적 골격. 평균장 임계지수 $1/2$ 는 여기 Puiseux 지수의 직접 후손이다.
- **L3 양자.** 축퇴 섭동론의 준위 갈라짐, avoided crossing 이 근의 분기로 창발한다.
- **Ch3 특이 섭동.** 본 장의 "최고차 계수 소멸" 이 미분방정식으로 올라가면 *경계층* — 가장 직접적인 창발.

**대수방정식의 한 줄짜리 특이성이, 위 레이어 전체의 분기·상전이·경계층의 원형이다.**

---

## 📐 예측·반증

**예측 1.** 다항식 $P(x;\epsilon)$ 의 최고차 계수가 $\epsilon$ 에 무관하면 모든 근이 $\epsilon\to0$ 에서 유계로 머문다(정규). 최고차 계수가 $\epsilon$ 에 비례해 소멸하면, 차수 감소분만큼의 근이 $\sim\epsilon^{-1}$ 로 발산한다. → 실험 2 로 직접 추적·반증 가능.

**예측 2.** 정규 근 멱급수의 수렴 반경 = $\epsilon$-평면에서 가장 가까운 분기점(판별식 0)까지의 거리. $x^2-x+\epsilon$ 의 경우 정확히 $1/4$. → $\epsilon$ 을 $1/4$ 너머로 키우면 실수 멱급수가 발산함을 확인하라.

**예측 3.** $\epsilon=0$ 에서 중근이면 근이 $\pm\sqrt\epsilon$ 로 갈라진다(반정수 지수). → 분리폭이 $\propto\sqrt\epsilon$ (정수 $\epsilon$ 아님)인지 측정하면 축퇴 여부를 반증할 수 있다.

**반증 가능성.** "이 근은 정규 멱급수로 잡힌다" 는 주장은 (a) 근이 $\epsilon\to0$ 에서 발산하거나, (b) 분리폭이 $\sqrt\epsilon$ 거동을 보이거나, (c) 멱급수가 유한 $\epsilon$ 에서 발산하면 반증된다.

---

## 🤔 다음 질문

대수방정식에서 우리는 정규 섭동의 *성공*(근의 부드러운 이동)과 *실패*(근의 소멸·합류)를 한눈에 봤다. 핵심은 **최고차 계수가 $\epsilon$ 에 의해 소멸하는가** 였다.

이제 같은 절차를 **미분방정식**으로 옮기자. 약한 비선형 진동자 $\ddot x + x + \epsilon x^3 = 0$ 에서 정규 섭동을 돌리면 — 최고차 도함수에 $\epsilon$ 이 없으니 *겉보기엔 정규*다 — 그런데 1차 방정식의 우변에 *공명항* $\cos t$ 가 나타난다. 이 공명이 대수 섭동에는 없던 새로운 종류의 특이성, 곧 **영년항**을 낳는다. 다음 문서는 sympy 로 Duffing 의 차수별 방정식을 자동 도출하며, 우변에서 $\cos 3t$ 와 위험한 $\cos t$ 를 분리한다.

> 다음 질문: 최고차 계수가 멀쩡한데도(겉보기 정규), 미분방정식 섭동은 어떻게 *시간*이라는 새 변수를 통해 특이성을 숨겨두는가?

---

🧩 **Principle** — 무차원 소수 $\epsilon$ 에 대해 근을 $\sum_n\epsilon^n x_n$ 으로 전개하면 근의 이동이 차수별로 결정된다; 버리는 것은 $O(\epsilon^{N+1})$, 남기는 것은 통제된 근의 보정.

🔬 **Boundary** — 최고차 계수가 $\epsilon$ 에 의해 소멸하면 차수가 $2\to1$ 로 떨어지고 근 하나가 $\sim\epsilon^{-1}$ 로 달아난다; 중근에서는 $\pm\sqrt\epsilon$ 의 Puiseux 분기; 멱급수 수렴 반경 = 가장 가까운 분기점($\epsilon=1/4$).

🪜 **Emergence** — 근의 소멸·합류는 L1 분기·L2 상전이($\propto\sqrt\epsilon$)·L3 축퇴 갈라짐으로 창발하고, "최고차 계수 소멸" 은 Ch3 경계층의 대수적 원형이다.

## 🤔 연습문제

### 문제 1 (기초)
$x^2 + \epsilon x - 1 = 0$ 의 두 근을 $\epsilon^2$ 까지 정규 섭동으로 전개하라. 이 방정식은 특이한가, 정규인가?

<details><summary>해설</summary>

최고차 계수($x^2$ 의 계수 $=1$)가 $\epsilon$ 에 무관 → **정규**, 두 근 모두 유계 기대.

$\epsilon=0$: $x_0 = \pm1$. $x = \pm1 + \epsilon x_1 + \epsilon^2 x_2 + \cdots$ 대입.
$x^2 = 1 \pm 2\epsilon x_1 + \epsilon^2(x_1^2 \pm 2x_2)+\cdots$, $\epsilon x = \pm\epsilon + \epsilon^2 x_1 + \cdots$.

$x_0=+1$ 가지:
- $\epsilon^1$: $2x_1 + 1 = 0 \Rightarrow x_1 = -\tfrac12$.
- $\epsilon^2$: $x_1^2 + 2x_2 + x_1 = 0 \Rightarrow \tfrac14 + 2x_2 - \tfrac12 = 0 \Rightarrow x_2 = \tfrac18$.

$x = 1 - \tfrac12\epsilon + \tfrac18\epsilon^2 + \cdots$. 정확근 $\tfrac12(-\epsilon + \sqrt{\epsilon^2+4})$ 의 Taylor 와 일치 ✓. 다른 근은 $x_0=-1$ 가지로 $x = -1 - \tfrac12\epsilon - \tfrac18\epsilon^2+\cdots$. 두 근 모두 유계 → 정규 확정. $\square$
</details>

### 문제 2 (심화)
$\epsilon x^3 - x + 1 = 0$ ($\epsilon$ 작음). 정규 가지 하나와, $\epsilon\to0$ 에서 달아나는 *두* 특이 근을 dominant balance 로 찾아라.

<details><summary>해설</summary>

**정규 가지:** $\epsilon=0 \Rightarrow x_0 = 1$. $x = 1 + \epsilon x_1 + \cdots$: $\epsilon(1) - (1+\epsilon x_1) + 1 = 0 \Rightarrow \epsilon - \epsilon x_1 = 0 \Rightarrow x_1 = 1$. 정규 근 $x = 1 + \epsilon + \cdots$.

**특이 가지 (dominant balance):** 차수가 $3\to1$ 로 떨어졌으니 *두* 근이 달아난다. 세 항 $\epsilon x^3,\ -x,\ 1$. 큰 근에서 첫 두 항 균형: $\epsilon x^3 \sim x \Rightarrow x \sim \epsilon^{-1/2}$. 재척도 $x = X/\sqrt\epsilon$:

$$\epsilon\frac{X^3}{\epsilon^{3/2}} - \frac{X}{\sqrt\epsilon} + 1 = 0 \Rightarrow \frac{X^3 - X}{\sqrt\epsilon} + 1 = 0 \Rightarrow X^3 - X + \sqrt\epsilon = 0.$$

이제 정규! $\sqrt\epsilon=0$: $X(X^2-1)=0 \Rightarrow X\in\{0,+1,-1\}$. $X=0$ 가지는 앞의 정규 근으로 되돌아간다. $X=\pm1$ 두 가지가 특이 근:

$$x = \frac{X}{\sqrt\epsilon} \approx \frac{\pm1}{\sqrt\epsilon} + (\text{보정}).$$

곧 두 특이 근이 $\pm\epsilon^{-1/2}$ 로 달아난다. 핵심: 최고차가 $\epsilon$ 이면 사라진 근의 척도는 $\epsilon^{-1/(\text{차수차})}$ — 여기선 차수차 2 이므로 $\epsilon^{-1/2}$. $\square$
</details>

### 문제 3 (논문 비평)
어느 수치 논문이 행렬 고유값 문제 $\det(A + \epsilon B - \lambda I)=0$ 를 "특성다항식의 근을 정규 섭동으로 전개해 $\epsilon^2$ 까지 정확히 추적했다" 고 주장하나, $A$ 에 축퇴 고유값이 있다. 비판하라.

<details><summary>해설</summary>

**핵심 결함:** $A$ 의 축퇴(중복) 고유값 근방에서 특성다항식은 *중근*을 가지므로, 정수 멱급수 $\lambda = \lambda_0 + \epsilon\lambda_1 + \epsilon^2\lambda_2 + \cdots$ 가 *깨진다*.

(1) **반정수 분기.** 축퇴가 1차 섭동으로 *완전히 풀리지 않으면*(즉 $B$ 의 해당 블록이 비대각), 갈라진 고유값은 $\lambda = \lambda_0 \pm c\sqrt\epsilon + \cdots$ 처럼 $\sqrt\epsilon$ 으로 분기한다(Puiseux). 정수 멱급수로 전개하면 $\epsilon^1$ 차수에서 모순(0 = 상수)에 부딪힌다.

(2) **올바른 방법 = 축퇴 섭동론.** 축퇴 부분공간 안에서 $B$ 의 사영 블록을 *먼저 대각화*해야 한다(Rayleigh–Schrödinger 축퇴 처리). 그래야 1차 보정 $\lambda_1$ = 그 블록의 고유값으로 올바르게 갈라진다. 논문이 비축퇴 공식을 그대로 썼다면 $\epsilon^1$ 계수가 발산하거나 무의미해진다.

(3) **수치적 징후.** "정규 섭동" 코드가 축퇴 근방에서 *발산*하거나, 추적된 곡선의 기울기가 $\epsilon\to0$ 에서 $\to\infty$($d\lambda/d\epsilon \sim \epsilon^{-1/2}$)면, 이는 반정수 분기의 서명이다 — 정수 멱급수가 부적합함을 *데이터 자체가* 말한다.

**결론:** "정규 섭동으로 추적" 은 비축퇴 가정에 의존한다. 축퇴가 있으면 형식($\sqrt\epsilon$)을 바꿔야 하며, 차수를 높이는 것으로는 해결되지 않는다 — 대수 섭동의 경계 2(근의 합류)가 정확히 이 상황이다. $\square$
</details>

---
<div align="center">

[◀ 이전: 정규 섭동](01-regular-perturbation.md) · [📚 README](../README.md) · [다음: 미분방정식 섭동(Duffing) ▶](03-ode-perturbation-duffing.md)

</div>

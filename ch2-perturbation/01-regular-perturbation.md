# ⚛️ 정규 섭동 (Regular Perturbation)

*해를 $\epsilon$ 의 멱급수로 펼치고, 차수별로 같은 선형 연산자를 반복 역연산하는 — 모든 섭동의 기본형.*

---

## 🎯 핵심 질문

방정식 $\mathcal{N}[x; \epsilon] = 0$ 가 $\epsilon = 0$ 에서는 **정확히 풀리지만**, $\epsilon \neq 0$ 에서는 닫힌 해가 없다고 하자. $\epsilon$ 이 무차원 소수라면, 우리는 해 $x$ 를 $\epsilon$ 의 멱급수로 전개하고 싶어진다:

$$x(\epsilon) = x_0 + \epsilon x_1 + \epsilon^2 x_2 + \cdots = \sum_{n=0}^{\infty} \epsilon^n x_n.$$

**핵심 질문은 세 가지다.** (1) 이 전개를 방정식에 대입하면 무슨 일이 일어나는가? (2) 각 $x_n$ 은 어떻게 *순차적으로* 결정되는가 — 즉 무한 차원의 비선형 문제가 어떻게 *유한하고 선형인* 부분문제들의 사슬로 환원되는가? (3) 이 사슬이 깨지지 않는 조건, 곧 "정규(regular)" 라는 형용사가 보장하는 것은 무엇인가?

답을 미리 말하면: 대입 후 $\epsilon$ 의 동일 차수끼리 묶으면, 0차는 미지의 비선형 문제 $\mathcal{N}_0[x_0] = 0$ (대개 풀 수 있는 출발점), 그리고 1차부터는 **같은 선형 연산자** $\mathcal{L}$ 에 대해

$$\mathcal{L}\,x_n = F_n(x_0, x_1, \dots, x_{n-1})$$

라는 형태가 된다. 우변 $F_n$ 은 *이미 구한 낮은 차수들만으로* 결정되므로, $\mathcal{L}^{-1}$ 을 한 번 알면 $x_1, x_2, \dots$ 를 차례로 적분기로 찍어내듯 얻는다. 이것이 섭동론의 심장이다. $\square$

> Physis 의 규율: "섭동론을 쓴다" 고 말하는 것과, $\epsilon$ 차수 분리가 *왜* 선형 연산자의 반복 역연산으로 귀결되는지를 한 줄씩 유도하는 것은 다르다.

---

## 🌍 어디서 나타나나

정규 섭동은 물리학의 거의 모든 곳에서 **첫 번째 도구**로 등장한다.

- **양자역학 — Rayleigh–Schrödinger 섭동론.** 해밀토니안 $H = H_0 + \epsilon V$ 에서 $\epsilon V$ 가 작은 교란일 때, 에너지 $E_n = E_n^{(0)} + \epsilon E_n^{(1)} + \cdots$ 와 상태 $|\psi_n\rangle$ 를 차수별로 전개한다. 1차 보정 $E_n^{(1)} = \langle n|V|n\rangle$ 은 정규 섭동의 직접적 결과다 (→ L3 quantum).
- **천체역학.** 두 물체 문제(케플러)는 정확히 풀리지만, 세 번째 물체나 비구형 중력장이 작은 섭동 $\epsilon$ 을 준다. 행성의 근일점 이동, 달의 운동 보정이 정규 섭동의 고전적 무대다.
- **유체·탄성.** 약한 비선형성, 작은 점성비, 얇은 막의 변형 — 무차원 소수가 작은 한 정규 전개가 출발점이다.
- **회로·제어.** 작은 비선형 소자, 약한 결합. 선형 응답에 대한 보정.

공통 골격은 언제나 같다: **풀리는 0차 문제 + 작은 무차원 소수 $\epsilon$ + 같은 선형 연산자의 반복 역연산.** 이 장은 그 골격 자체를 추상적으로 해부한다. Ch2-03 의 Duffing 진동자는 이 골격의 가장 깨끗한 미분방정식 사례이고, Ch2-02 의 대수방정식은 가장 단순한 사례다.

---

## 🔍 직관의 함정

**함정 1 — "전개하면 항상 풀린다."** 정규 섭동이 *언제나* 작동한다는 믿음은 위험하다. 멱급수 $\sum \epsilon^n x_n$ 이 의미를 가지려면 (a) $\epsilon \to 0$ 에서 해가 0차 해에 *매끄럽게* 수렴해야 하고, (b) 각 $x_n$ 이 유계여야 한다. 둘 중 하나라도 깨지면 "특이(singular)" 섭동이며, 멱급수 형태 자체가 틀린 가정이 된다. 최고차 도함수에 $\epsilon$ 이 붙거나(Ch3), 시간이 길어지며 항이 발산하면(Ch2-04 영년항) 정규 전개는 실패한다.

**함정 2 — "더 많은 항 = 더 정확."** 멱급수가 수렴하더라도, 그리고 *특히* 발산하는 점근급수일 때(Ch4), 항을 더 더하는 것이 오차를 키울 수 있다. 정규 섭동은 *유한 차수까지의 근사*를 주는 도구이지, 무한급수의 합을 주는 것이 아니다.

**함정 3 — "0차가 유일하다."** 비선형 0차 문제 $\mathcal{N}_0[x_0]=0$ 는 여러 해를 가질 수 있다. 어느 0차 가지(branch)를 출발점으로 잡느냐에 따라 전혀 다른 섭동 해가 자란다. 대수방정식 $x^2 - (1+\epsilon)x + \epsilon = 0$ 은 두 가지를, 그리고 Ch2-02 의 특이 사례 $\epsilon x^2 + x - 1 = 0$ 은 *한 가지가 통째로 사라지는* 극적인 경우를 보여준다.

**함정 4 — "$x_n$ 의 미정 상수는 신경 안 써도 된다."** 미분방정식 섭동에서 각 $x_n$ 은 동차해(homogeneous solution)의 자유도를 가진다. 그 자유도는 *초기조건을 차수별로 분배*해서 고정한다. 흔히 0차가 모든 초기조건을 떠맡고, $x_{n\geq1}(0) = \dot x_{n\geq1}(0) = 0$ 으로 둔다 — 하지만 이 선택이 영년항 문제를 *숨길 뿐 해결하지 못한다*는 것을 Ch2-04 에서 본다.

---

## ⚙️ 제1원리 유도

**소수의 식별.** 무차원 소수 $\epsilon$ 는 방정식 안에 명시적으로 들어 있다고 가정한다 (소수를 *찾는* 절차는 Ch1-02 의 무차원화). 일반적 문제를

$$\mathcal{N}[x; \epsilon] \equiv \mathcal{L}\,x + \epsilon\, \mathcal{M}[x] = g, \tag{1}$$

으로 쓰자. 여기서 $\mathcal{L}$ 은 $\epsilon$ 에 무관한 **선형** 연산자, $\mathcal{M}$ 은 (일반적으로 비선형인) 섭동 항, $g$ 는 주어진 비동차항이다. 정규 섭동의 핵심 가정은 **해가 $\epsilon$ 의 멱급수로 매끄럽게 전개된다**는 것이다:

$$x(\epsilon) = \sum_{n=0}^{\infty} \epsilon^n x_n. \tag{2}$$

**대입.** (2)를 (1)에 넣는다. 선형 연산자 $\mathcal{L}$ 은 합과 차수를 보존하므로 $\mathcal{L}x = \sum_n \epsilon^n \mathcal{L}x_n$. 비선형 항 $\mathcal{M}[x]$ 는 $x$ 를 (2)로 치환한 뒤 $\epsilon$ 에 대해 Taylor 전개해야 한다. $\mathcal{M}$ 이 예컨대 $x^3$ 같은 다항식이면, $\mathcal{M}[x_0 + \epsilon x_1 + \cdots]$ 를 전개해 $\epsilon$ 의 멱급수로 정리한다:

$$\mathcal{M}[x] = \mathcal{M}[x_0] + \epsilon\, \mathcal{M}'[x_0]\,x_1 + \epsilon^2\Big(\mathcal{M}'[x_0]\,x_2 + \tfrac12 \mathcal{M}''[x_0]\,x_1^2\Big) + \cdots \tag{3}$$

여기서 $\mathcal{M}'[x_0]$ 은 $x_0$ 에서의 Fréchet(또는 단순 도함수) 미분이다.

**차수별 분리.** (1)에 (2)·(3)을 대입하면 좌변은 $\epsilon$ 의 멱급수가 된다. *모든 $\epsilon$ 에 대해 등식이 성립*하려면 각 $\epsilon^n$ 의 계수가 따로따로 (1)의 같은 차수와 일치해야 한다. 차수별로 정리하면:

$$\boxed{\;\epsilon^0:\quad \mathcal{L}\,x_0 = g\;} \tag{4a}$$

$$\boxed{\;\epsilon^1:\quad \mathcal{L}\,x_1 = -\,\mathcal{M}[x_0]\;} \tag{4b}$$

$$\boxed{\;\epsilon^2:\quad \mathcal{L}\,x_2 = -\,\mathcal{M}'[x_0]\,x_1\;} \tag{4c}$$

$$\epsilon^n:\quad \mathcal{L}\,x_n = F_n(x_0, \dots, x_{n-1}), \tag{4d}$$

여기서 일반항의 우변

$$F_n = -\big[\text{(3)의 }\epsilon^n\text{ 계수}\big]$$

은 **오직 낮은 차수 $x_0, \dots, x_{n-1}$ 만으로** 표현된다. 이것이 정규 섭동의 **재귀 구조(recursion)** 다. $\square$

**반복 역연산.** 모든 방정식 (4a)–(4d)는 *같은 좌변 연산자* $\mathcal{L}$ 을 가진다. $\mathcal{L}$ 이 가역(적절한 경계·초기조건 하에서)이면:

$$x_0 = \mathcal{L}^{-1} g, \qquad x_n = \mathcal{L}^{-1} F_n(x_0, \dots, x_{n-1}). \tag{5}$$

즉 무한히 많은 미지함수 $\{x_n\}$ 을 한 번 구한 역연산자 $\mathcal{L}^{-1}$ 을 *반복 적용*해 순차적으로 얻는다. 비선형·무한차원 문제가 **하나의 선형 역문제의 반복**으로 환원된 것이다. 이것이 "정규 섭동의 기본형" 이라는 표현의 정확한 의미다. $\square$

**오차의 차수.** $N$ 차까지 절단한 부분합 $S_N = \sum_{n=0}^N \epsilon^n x_n$ 의 잔차(residual)를 (1)에 넣어 계산하면, 다음 차수의 비대칭으로 인해 $\mathcal{N}[S_N; \epsilon] = O(\epsilon^{N+1})$ 이다. 멱급수가 수렴하는(정규) 경우 실제 오차도 $\|x - S_N\| = O(\epsilon^{N+1})$. 이 차수 보존이 정규 섭동의 *통제 가능성*의 핵심이다. $\square$

### 실험 1 — sympy 로 차수별 방정식 자동 도출 (대수 모형)

대수방정식 $x^2 - x + \epsilon = 0$ 의 한 근을 $\epsilon$ 멱급수로 전개하고, 차수별로 계수를 분리해 재귀적으로 $x_n$ 을 푼다. 0차 근은 $x_0 = 1$ (또 다른 가지 $x_0 = 0$ 도 있다). 이 방정식은 인수분해되지 않아 *진짜* 멱급수 $x = 1 - \epsilon - \epsilon^2 - \cdots$ 를 낳는다.

```python
import sympy as sp

eps = sp.symbols('epsilon')
# 미정 계수 x0, x1, x2, x3
xs = sp.symbols('x0 x1 x2 x3')
x = sum(c * eps**n for n, c in enumerate(xs))   # x = x0 + ε x1 + ε² x2 + ε³ x3

# 방정식 N[x;ε] = x² - x + ε
N = sp.expand(x**2 - x + eps)

# ε 차수별 계수 = 0  (x0 = 1 가지 선택)
eqs = []
subs = {xs[0]: 1}          # 0차 근 고정
for n in range(4):
    coeff = N.coeff(eps, n).subs(subs)
    # 가장 높은 미지수에 대해 풀기
    unknown = xs[n]
    sol = sp.solve(coeff, unknown)
    if sol:
        subs[unknown] = sp.simplify(sol[0])
    eqs.append((n, sp.simplify(coeff)))

print("0차 근 x0 = 1 가지에서의 차수별 계수:")
for n, c in eqs:
    print(f"  ε^{n}:  {c} = 0")
print("\n구한 계수:")
for n in range(4):
    print(f"  x{n} = {subs.get(xs[n])}")

# 멱급수 해 재구성
x_series = sum(subs[xs[n]] * eps**n for n in range(4))
print("\nx(ε) ≈", sp.expand(x_series))
```

이 코드는 $x_0=1$ 가지에서 $x_1=-1,\ x_2=-1,\ x_3=-2$ 가 *낮은 차수만으로* 닫힌 형태로 결정됨을 보여준다 ($x = 1 - \epsilon - \epsilon^2 - 2\epsilon^3 - \cdots$) — (5)의 반복 역연산이 대수 모형에서는 "낮은 차수 대입 후 선형 1차식 풀기" 로 나타난다.

### 실험 2 — 멱급수 절단 차수와 오차의 $O(\epsilon^{N+1})$ 검증

같은 방정식의 *정확한* 근을 근의 공식으로 구해, 절단 차수 $N$ 을 올릴 때 오차가 $\epsilon^{N+1}$ 로 줄어드는지 수치로 확인한다.

```python
import numpy as np
import sympy as sp

eps = sp.symbols('epsilon')
xs = sp.symbols('x0 x1 x2 x3 x4')
x = sum(c*eps**n for n, c in enumerate(xs))
N = sp.expand(x**2 - x + eps)

subs = {xs[0]: 1}
for n in range(1, 5):
    c = N.coeff(eps, n).subs(subs)
    subs[xs[n]] = sp.solve(c, xs[n])[0]

x_series = [sp.lambdify(eps, sum(subs[xs[k]]*eps**k for k in range(n+1)), 'numpy')
            for n in range(5)]

# 정확한 근 (1에 가까운 가지): x = [1 + sqrt(1 - 4ε)]/2
def exact(e):
    return (1 + np.sqrt(1 - 4*e)) / 2

eps_val = 0.05
print(f"ε = {eps_val}, 정확근 = {exact(eps_val):.10f}")
for n in range(5):
    err = abs(x_series[n](eps_val) - exact(eps_val))
    print(f"  N={n}: |x - S_N| = {err:.3e}   (~ ε^{n+1} = {eps_val**(n+1):.3e})")
```

출력에서 절단 차수 $N$ 을 1씩 올릴 때마다 오차가 대략 $\epsilon$ 배씩 작아짐 — 곧 $\|x-S_N\|\sim\epsilon^{N+1}$ — 을 확인할 수 있다. 정규 섭동의 통제 가능성이 수치로 드러난다. $\square$

---

## 🧪 실험·관측 증거

정규 섭동은 추상적 절차가 아니라 **측정과 맞아떨어지는 예측 엔진**이다.

- **양자 Stark 효과.** 수소 원자에 약한 전기장 $\mathcal{E}$ 를 걸면 에너지 준위가 이동한다. 무차원 소수는 $\epsilon \sim e\mathcal{E}a_0/(\text{준위 간격})$. 바닥상태의 2차 Stark 이동 $\Delta E = -\tfrac12 \alpha \mathcal{E}^2$ 는 정규 섭동의 2차항에서 나오고, 측정된 분극률 $\alpha$ 와 일치한다.
- **수성 근일점.** 일반상대론 보정을 작은 $\epsilon \sim GM/(c^2 a)$ 로 다룬 정규 섭동은 세기당 $43''$ 의 근일점 이동을 예측하고, 관측과 정밀하게 맞는다.
- **비등시 진자.** 진폭이 작을 때 주기 보정 $T = T_0(1 + \tfrac{1}{16}\theta_0^2 + \cdots)$ (Ch1-03) 는 $\sin\theta$ 의 정규 섭동에서 나온다 — 단, *공간*(주기)에 대한 전개에서는 정규지만, *시간*에 대한 단순 전개에서는 영년항이 생긴다(Ch2-04). 같은 문제가 어느 변수로 전개하느냐에 따라 정규/특이가 갈린다는 첫 경고다.

실험 1·2 의 sympy/numpy 결과가 보여주듯, 차수별 보정이 정확해에 *단조적으로* 접근하는 한 정규 섭동은 신뢰할 수 있다. 그 단조성이 깨지는 지점이 곧 경계다.

---

## 🔬 경계

정규 섭동은 **다음 세 조건 중 하나라도 깨지면 무너진다**, 그리고 그 붕괴는 항상 더 깊은 물리를 가리킨다.

**경계 1 — 멱급수 가정의 실패(특이 섭동).** 최고차 도함수에 $\epsilon$ 이 붙으면 ($\epsilon y'' + y' + y = 0$), $\epsilon \to 0$ 에서 방정식의 *차수가 떨어져* 해의 개수가 줄어든다. 멱급수 $y_0 + \epsilon y_1 + \cdots$ 는 경계조건 둘을 모두 만족할 자유도가 없다. 구체적 실패: 0차 외부해가 한쪽 경계조건을 *원리적으로* 만족 못 한다. → Ch3 특이 섭동·경계층.

**경계 2 — 영년항(secular term) 발산.** 진동 문제에서 1차 우변 $F_1$ 이 *공명 forcing* ($\mathcal{L}$ 의 동차해와 같은 진동수)을 포함하면, 특수해가 $\propto t\sin t$ 처럼 시간에 비례해 자란다. 그러면 $\epsilon x_1$ 항이 $\epsilon t$ 처럼 커지고, **$t \sim 1/\epsilon$ 에서 1차 보정이 0차와 같은 크기가 되어** 전개 자체가 무의미해진다. Duffing 진동자에서 이 일이 정확히 일어난다 (Ch2-04). 구체적 실패 시각: $t_{\text{붕괴}} \sim 1/\epsilon$.

**경계 3 — 0차 가지의 소멸.** 대수방정식 $\epsilon x^2 + x - 1 = 0$ 에서는 $\epsilon \to 0$ 일 때 한 근이 $\to \infty$ 로 달아나, 멱급수 $x_0 + \epsilon x_1 + \cdots$ 형태로는 *애초에 표현 불가능*하다. 정규 전개는 한 근만 포착하고 나머지를 놓친다 (Ch2-02). 구체적 실패: 근의 개수가 $2 \to 1$ 로 줄어듦 — 차수 붕괴의 대수적 화신.

세 경계는 모두 *"멱급수라는 형식이 해의 진짜 구조를 담지 못함"* 의 다른 얼굴이다. **근사가 깨지는 바로 그곳에 새 물리(경계층·다중 스케일·특이 극한)가 있다.**

---

## 🧬 횡단 원리

정규 섭동의 골격은 물리 전체에서 *같은 모양*으로 반복된다.

- **스케일 분리.** 정규 섭동이 작동하는 근본 이유는 $\epsilon$ 이 두 스케일(0차의 스케일과 보정의 스케일)을 *깨끗이 분리*하기 때문이다. 이 분리가 무너지는 곳이 다중 스케일(Ch2-05)·재규격화군(Ch7)의 출발점이다.
- **반복 역연산 = Green 함수.** $\mathcal{L}^{-1}$ 은 본질적으로 $\mathcal{L}$ 의 Green 함수 적분이다. 양자 산란의 Born 급수, Dyson 급수, Feynman 도표 전개 모두 "같은 자유 전파자(propagator) $\mathcal{L}^{-1}$ 를 반복 적용" 하는 정규 섭동이다 (→ L3 QFT).
- **선형 응답.** 1차 보정만 남기면 그것이 곧 선형 응답 이론이다 — 약한 자극 $\epsilon$ 에 대한 1차 반응 (Ch6-03, 요동-소산).
- **차수 세기.** "$\epsilon^{N+1}$ 까지 정확" 이라는 진술은 차원해석·스케일링(L0 dimensional)의 차수 세기와 같은 언어다.

정규 섭동은 이 모든 것의 *문법*이다: 소수를 식별하고, 차수별로 분리하고, 같은 연산자를 반복 역연산한다.

---

## 🪜 창발

정규 섭동의 *성공*보다 *실패*가 위 레이어에서 더 큰 물리를 부른다.

- **L1 진동·혼돈.** 정규 섭동이 영년항으로 깨지는 곳(Ch2-04)에서 다중 스케일·KAM 이론이 자라, 약한 비선형 진동의 진폭·위상 느린 동역학이 창발한다.
- **L2 통계역학.** 정규 섭동의 반복 역연산이 상호작용 전개(virial, cluster expansion)로 이어지고, 그것이 깨지는 곳(임계점)에서 재규격화군이 필요해진다.
- **L3 양자·QFT.** Rayleigh–Schrödinger·Dyson 급수가 정규 섭동의 직접 후손이며, 그 발산(무한대)이 재규격화(Ch7)를 부른다.
- **L6 창발.** 정규 전개가 *원리적으로 불가능*한 비섭동 효과 $e^{-1/\epsilon}$ (Ch4-04) 는 인스탄톤·터널링 — 섭동의 모든 차수에 안 보이는 새 물리 — 의 신호다.

**정규 섭동은 "버려도 되는 항" 을 통제하는 가장 단순한 기계이고, 그것이 통제에 실패하는 위치가 곧 다음 레이어의 좌표다.**

---

## 📐 예측·반증

**예측 1.** 정규 섭동이 유효한 영역에서, $N$ 차 절단 오차는 $O(\epsilon^{N+1})$ 이다. → 절단 차수를 1 올릴 때마다 오차가 $\epsilon$ 배 줄어드는지 측정하라 (실험 2). 줄지 않으면 정규 전개가 아니다 (점근급수이거나 특이 섭동).

**예측 2.** 1차 보정 $\epsilon x_1$ 의 크기가 0차 $x_0$ 와 비슷해지는 $\epsilon$ (또는 $t$, 또는 영역) 이 곧 **유효성 경계**다. Duffing 의 경우 그 경계는 $t \sim 1/\epsilon$ (Ch2-04 에서 측정).

**반증 가능성.** "이 문제는 정규 섭동으로 풀린다" 는 주장은 다음으로 반증된다: (a) 오차가 $\epsilon^{N+1}$ 로 줄지 않음, (b) 어떤 $x_n$ 이 정의역에서 유계가 아님(영년항), (c) $\epsilon \to 0$ 에서 해의 개수·구조가 불연속적으로 변함(특이). 이 세 검사를 통과해야만 정규 섭동이 정당화된다.

**정량 예측.** 실험 2 의 모형에서 $\epsilon = 0.05$ 일 때 $N=4$ 절단 오차는 $\sim \epsilon^5 \approx 3\times10^{-7}$ 차수여야 한다 — 코드로 직접 확인 가능한 반증 가능 명제다.

---

## 🤔 다음 질문

정규 섭동의 골격을 손에 쥐었으니, 이제 그것을 **가장 단순한 사례부터** 시험하자. 대수방정식 $x^2 - (1+\epsilon)x + \epsilon = 0$ 에서 근이 어떻게 이동하는가? 그리고 *언제* 정규 섭동이 근 하나를 통째로 놓치는가($\epsilon x^2 + x - 1 = 0$)? 다음 문서는 정규와 특이를 가르는 **첫 번째 칼날**을 대수 모형에서 본다. 그 다음 Ch2-03 에서 같은 절차를 미분방정식(Duffing)으로 옮기면, 우변에 *공명항*이 나타나며 영년항이라는 함정이 모습을 드러낸다.

> 다음 질문: 정규 섭동의 멱급수 형식이 *원리적으로 불가능*한 순간을, 가장 단순한 이차방정식에서 어떻게 진단하는가?

---

🧩 **Principle** — 무차원 소수 $\epsilon$ 에 대해 해를 $\sum_n \epsilon^n x_n$ 으로 전개하면, 비선형·무한차원 문제가 같은 선형 연산자 $\mathcal{L}$ 의 반복 역연산 $x_n = \mathcal{L}^{-1}F_n(x_0,\dots,x_{n-1})$ 으로 환원된다 — 버리는 것은 $O(\epsilon^{N+1})$, 남기는 것은 통제된 차수별 보정.

🔬 **Boundary** — 멱급수 가정이 깨지는 세 경계: 최고차에 $\epsilon$ (특이 섭동, 해 개수 감소), 공명항에 의한 영년항($t\sim1/\epsilon$ 발산), 0차 가지의 소멸(근 하나 실종).

🪜 **Emergence** — 정규 섭동의 실패 위치가 곧 다음 레이어의 좌표: 영년항 → L1 다중 스케일·KAM, 발산 → L3 재규격화, 비섭동 $e^{-1/\epsilon}$ → L6 인스탄톤·창발.

## 🤔 연습문제

### 문제 1 (기초)
방정식 $(1+\epsilon)x = 1 + \epsilon x^2$ 의 $x_0 = 1$ 가지 해를 $x = 1 + \epsilon x_1 + \epsilon^2 x_2 + O(\epsilon^3)$ 으로 전개해 $x_1, x_2$ 를 구하라.

<details><summary>해설</summary>

$x = 1 + \epsilon x_1 + \epsilon^2 x_2 + \cdots$ 를 대입한다. 좌변: $(1+\epsilon)(1+\epsilon x_1 + \epsilon^2 x_2) = 1 + \epsilon(1 + x_1) + \epsilon^2(x_1 + x_2) + O(\epsilon^3)$. 우변: $1 + \epsilon(1 + 2\epsilon x_1 + \cdots)^{\!}$ — 정확히는 $1 + \epsilon x^2 = 1 + \epsilon(1 + 2\epsilon x_1 + \cdots) = 1 + \epsilon + 2\epsilon^2 x_1 + O(\epsilon^3)$.

**$\epsilon^1$:** $1 + x_1 = 1 \Rightarrow x_1 = 0$.
**$\epsilon^2$:** $x_1 + x_2 = 2 x_1 \Rightarrow x_2 = x_1 = 0$.

따라서 이 가지에서 $x = 1 + O(\epsilon^3)$ — 실은 $x=1$ 이 정확해다 (대입하면 $(1+\epsilon)\cdot1 = 1+\epsilon = 1+\epsilon\cdot1^2$ ✓). 정규 섭동이 *정확해*를 0차에서 이미 잡은 경우. $\square$
</details>

### 문제 2 (심화)
선형 연산자 문제 $x'' + x = \epsilon\, x'$, $x(0)=1,\ x'(0)=0$ 을 정규 섭동으로 1차까지 풀어라. $x_1$ 에 영년항(시간에 비례해 자라는 항)이 나타나는가? 물리적으로 무엇을 뜻하는가?

<details><summary>해설</summary>

$\mathcal{L} = d^2/dt^2 + 1$. 0차: $x_0'' + x_0 = 0$, $x_0(0)=1, x_0'(0)=0 \Rightarrow x_0 = \cos t$.
1차: $x_1'' + x_1 = x_0' = -\sin t$, $x_1(0)=0, x_1'(0)=0$.

우변 $-\sin t$ 는 $\mathcal{L}$ 의 동차해 $\{\cos t, \sin t\}$ 와 **공명**한다. 특수해는 $x_1^{p} = \tfrac{1}{2} t\cos t$ 형태 — 영년항. 실제로 시도 $x_1 = A t\cos t + B t\sin t$ 를 넣으면 $x_1'' + x_1 = -2A\sin t + 2B\cos t = -\sin t \Rightarrow A=\tfrac12, B=0$. 초기조건 맞추면 $x_1 = \tfrac12 t\cos t - \tfrac12\sin t$ (동차항 보정).

**물리적 의미:** $\epsilon x'$ 는 *음의 감쇠*(에너지 주입) 항이다. 정확해는 $e^{\epsilon t/2}$ 로 *지수 성장*하는 진동인데, 정규 섭동의 1차항 $\tfrac12\epsilon t\cos t$ 는 그 지수의 1차 Taylor 항 $e^{\epsilon t/2}\approx 1 + \tfrac{\epsilon t}{2}$ 에 불과하다. **영년항은 지수의 선형 근사** — $t\sim1/\epsilon$ 에서 깨진다. 이것이 Ch2-04 의 주제다. $\square$
</details>

### 문제 3 (논문 비평)
어느 논문이 약한 비선형 진동자 $\ddot x + x + \epsilon x^3 = 0$ 를 "정규 섭동으로 $\epsilon^3$ 까지 풀어 장시간 거동을 예측했다" 고 주장한다. 차수만 높이면 정확도가 단조 증가한다는 전제를 비판하라.

<details><summary>해설</summary>

**비판의 핵심:** 이 주장은 두 가지를 혼동한다 — *고정된 $t$ 에서의* $\epsilon$-정확도와 *장시간* 거동.

(1) **영년항.** 1차에서 이미 우변에 공명항 $\cos t$ 가 나타나 $x_1 \supset \tfrac38 t\sin t$ (Ch2-03·04). 차수를 $\epsilon^3$ 까지 올리면 각 차수마다 더 높은 거듭제곱의 영년항 $t^n$ 이 누적된다. 따라서 "차수를 높이면 장시간 예측이 개선된다" 는 *거짓*이다 — 오히려 더 빨리 발산할 수 있다.

(2) **균등 타당성(uniform validity)의 부재.** 정규 섭동은 $t = O(1)$ 에서만 균등하게 타당하다. $t \sim 1/\epsilon$ 에서 $\epsilon x_1 \sim O(1)$ 이 되어 전개가 무너진다. 어떤 유한 차수도 이 경계를 넘지 못한다 — 균등 타당성은 *차수의 문제가 아니라 형식의 문제*다.

(3) **올바른 방법.** 장시간 거동은 다중 스케일 또는 Poincaré–Lindstedt(Ch2-05)로, 진동수를 $\omega = 1 + \tfrac38\epsilon + \cdots$ 로 보정해야 유계해를 얻는다. 논문은 "더 많은 항" 이 아니라 "다른 형식" 이 필요했다.

**결론:** 차수 증가 ≠ 정확도 단조 증가. 정규 섭동의 타당 영역을 *먼저* 진단하지 않은 주장은 무효다. $\square$
</details>

---
<div align="center">

[◀ 이전: 좋은 근사 vs 나쁜 근사](../ch1-why-approximate/04-good-vs-bad-approximation.md) · [📚 README](../README.md) · [다음: 대수방정식 섭동 ▶](02-algebraic-perturbation.md)

</div>

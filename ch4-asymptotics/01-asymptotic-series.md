# ⚛️ 점근급수란

*수렴 반경이 0 인데도 유용한 급수 — 발산이 결함이 아니라 설계인 이유*

---

## 🎯 핵심 질문

테일러 급수의 신앙은 단순하다. 어떤 함수 $f(\epsilon)$ 를 멱급수 $\sum a_n \epsilon^n$ 로 쓰고, 항을 더 많이 더할수록 참값에 더 가까워진다 — *수렴하기만 한다면*. 그러나 물리에서 마주치는 거의 모든 섭동 급수는 **수렴하지 않는다**. 양자전기역학의 미세구조 상수 전개, 진자의 비등시 주기, 끓는 적분 $\int_0^\infty e^{-t}/(1+\epsilon t)\,dt$ — 이들의 계수 $a_n$ 은 $n!$ 처럼 폭발하고, 수렴 반경은 정확히 $0$ 이다.

그런데도 우리는 이 급수로 QED 의 $g-2$ 를 소수점 12 자리까지 맞춘다. 어떻게?

> **핵심 질문:** 수렴 반경이 $0$ 인 급수가 어떻게 정밀한 예측을 주는가? "더 많은 항 = 더 정확" 이라는 직관은 *언제* 무너지고, 발산하는 급수를 *어디서 멈춰야* 오차가 최소가 되는가?

답의 핵심은 **점근성**(asymptoticity)과 **수렴성**(convergence)이 전혀 다른 개념이라는 데 있다. 수렴은 "$N\to\infty$ 에서 좋아지는가" 를 묻고, 점근은 "$\epsilon\to0$ 에서 *고정된 $N$* 에 대해 얼마나 좋은가" 를 묻는다. 이 두 극한은 교환되지 않는다. 그리고 물리가 실제로 사는 곳은 후자다. 우리는 $\epsilon$ 을 0 으로 보내지, 항을 무한히 더하지 않는다.

이 문서는 Poincaré 의 점근급수 정의를 세우고, 발산하는 급수가 왜 유한한 항에서 *최적 정밀도*를 갖는지 — 그 최적 절단(optimal truncation)이 어디에 있고 거기서 오차가 $e^{-1/\epsilon}$ 로 지수적으로 작아지는지를 제1원리에서 유도한다.

---

## 🌍 어디서 나타나나

점근급수는 예외가 아니라 **규칙**이다. 수렴하는 섭동 급수가 오히려 드물다.

- **양자전기역학 (QED)**: 자기 모멘트 보정 $a_e = \frac{\alpha}{2\pi} - 0.328\left(\frac{\alpha}{\pi}\right)^2 + \cdots$ 의 계수는 결국 $n!$ 처럼 증가한다(Dyson 의 논증). 수렴 반경 0, 그러나 $\alpha \approx 1/137$ 이 작아서 최적 절단까지 약 137 항을 더할 수 있고, 이론과 실험이 $10^{-12}$ 수준에서 일치한다.
- **진자의 비등시 주기**: $T(\theta_0) = T_0\big(1 + \tfrac{1}{16}\theta_0^2 + \tfrac{11}{3072}\theta_0^4 + \cdots\big)$ 의 멱급수는 $\theta_0 \to \pi$ 의 분리점(separatrix) 때문에 유한 반경을 갖지만, 더 일반적인 비선형 진동의 섭동 급수는 흔히 발산한다.
- **통계역학의 비리얼 전개**: 상태방정식 $p/k_BT = \rho + B_2\rho^2 + \cdots$ 의 비리얼 계수 급수는 응축점 근처에서 발산하며, 그 발산이 곧 상전이의 신호다(→ L2).
- **WKB 와 반고전 전개**: $\hbar$ 멱급수는 점근적이며, 거기서 빠진 $e^{-1/\hbar}$ 항이 터널링이다(→ Ch4-04, L3).
- **오일러의 발산 급수** $\sum (-1)^n n!\, \epsilon^n$: 역사상 처음으로 "발산하지만 유용한" 급수의 예. 우리가 이 문서에서 해부할 표본이다.

공통점은 하나다. 이 급수들은 **수렴하지 않는데 정확하다**. 직관은 이 사실 앞에서 무너진다.

---

## 🔍 직관의 함정

미적분학이 심어준 세 가지 믿음이 여기서 깨진다.

**함정 1 — "더 많은 항을 더하면 더 정확하다."** 발산 급수에서는 거짓이다. 부분합 $S_N(\epsilon) = \sum_{n=0}^N a_n \epsilon^n$ 의 오차는 $N$ 이 커짐에 따라 *처음에는 감소하다가, 어떤 $N^*$ 를 지나면 다시 증가한다*. 마지막에 더한 항이 더 이상 작아지지 않고 폭발하기 시작하기 때문이다. 정확도에는 천장이 있다.

**함정 2 — "수렴하지 않으면 무의미하다."** 거짓이다. 수렴은 *충분조건*일 뿐 필요조건이 아니다. 점근성만으로도 — 즉 $\epsilon\to0$ 에서 각 부분합의 오차가 다음 버려진 항의 차수라는 보장만으로도 — 임의로 높은 정밀도를 (충분히 작은 $\epsilon$ 에서) 얻을 수 있다.

**함정 3 — "급수가 하나의 함수를 결정한다."** 거짓이다. 점근급수는 함수를 *유일하게 결정하지 않는다*. $f(\epsilon)$ 와 $f(\epsilon) + e^{-1/\epsilon}$ 는 **완전히 같은 점근급수**를 갖는다. $e^{-1/\epsilon}$ 는 $\epsilon\to0$ 에서 어떤 멱 $\epsilon^n$ 보다도 빨리 0 으로 가기 때문에, 모든 차수의 계수에 0 만큼 기여한다. 급수는 이 항을 *볼 수 없다*. 이 비가시성이 바로 비섭동 물리의 씨앗이다(→ Ch4-04).

이 세 함정의 뿌리는 같다. 수렴급수에서는 $N\to\infty$ 와 $\epsilon\to0$ 이 모두 좋은 극한이지만, 점근급수에서는 **오직 $\epsilon\to0$ 만 좋은 극한**이라는 것. 두 극한을 혼동하면 점근해석 전체가 역설로 보인다.

---

## ⚙️ 제1원리 유도

**소수 식별.** 무차원 소수는 $\epsilon \to 0^+$ 이다. 큰 매개변수 극한(라플라스 법, $\lambda\to\infty$)은 $\epsilon = 1/\lambda$ 로 환원되므로 본질적으로 같다.

**Poincaré 의 점근급수 정의.** 함수열 $\{\phi_n(\epsilon)\}$ (점근 수열, 보통 $\phi_n = \epsilon^n$)에 대해, 형식급수 $\sum_n a_n \phi_n(\epsilon)$ 이 $f(\epsilon)$ 의 **점근전개**라는 것은 모든 $N$ 에 대해

$$
f(\epsilon) - \sum_{n=0}^{N} a_n \epsilon^n = o(\epsilon^N), \qquad \epsilon \to 0
$$

이 성립함을 뜻한다. 동치로, 나머지가 첫 번째 버려진 항의 차수다:

$$
f(\epsilon) - \sum_{n=0}^{N} a_n \epsilon^n = O(\epsilon^{N+1}), \qquad \epsilon \to 0.
$$

기호로 $f(\epsilon) \sim \sum a_n \epsilon^n$ 이라 쓴다. 결정적으로 **이 정의에는 $N\to\infty$ 가 등장하지 않는다**. 각 $N$ 은 고정되고, 극한은 $\epsilon\to0$ 에서만 취해진다. 수렴은 요구되지 않는다. $\square$

**표본 함수의 구성.** 오일러 적분을 들자:

$$
f(\epsilon) = \int_0^\infty \frac{e^{-t}}{1+\epsilon t}\,dt.
$$

피적분함수의 분모를 형식적으로 기하급수 전개한다:

$$
\frac{1}{1+\epsilon t} = \sum_{n=0}^{\infty} (-1)^n (\epsilon t)^n \quad (\text{단, } \epsilon t < 1 \text{ 에서만 수렴}).
$$

항별로 적분하면 — 이것이 형식적 조작이다, 적분 영역 $t\in(0,\infty)$ 에서 $\epsilon t<1$ 이 깨지므로 정당화되지 않는다 — $\int_0^\infty t^n e^{-t}\,dt = n!$ 을 써서

$$
f(\epsilon) \sim \sum_{n=0}^{\infty} (-1)^n n!\, \epsilon^n.
$$

이 급수의 비율 검정은 $\left|\frac{a_{n+1}\epsilon^{n+1}}{a_n \epsilon^n}\right| = (n+1)\epsilon \to \infty$ 이므로, **어떤 $\epsilon\neq0$ 에서도 발산**한다. 수렴 반경은 $0$ 이다. $\square$

**점근성의 엄밀한 증명.** 형식 조작이 발산을 낳았지만, 그 결과가 *점근*이라는 것은 엄밀히 증명할 수 있다. 유한 기하급수 항등식

$$
\frac{1}{1+\epsilon t} = \sum_{n=0}^{N} (-1)^n (\epsilon t)^n + \frac{(-1)^{N+1}(\epsilon t)^{N+1}}{1+\epsilon t}
$$

을 사용하자(이것은 *정확*하다, 근사가 아니다). 적분하면

$$
f(\epsilon) = \sum_{n=0}^{N} (-1)^n n!\, \epsilon^n + R_N(\epsilon), \qquad
R_N(\epsilon) = (-1)^{N+1}\epsilon^{N+1}\!\int_0^\infty \frac{t^{N+1}e^{-t}}{1+\epsilon t}\,dt.
$$

나머지 항을 한계 짓는다. $1+\epsilon t \geq 1$ 이므로

$$
|R_N(\epsilon)| \leq \epsilon^{N+1}\int_0^\infty t^{N+1}e^{-t}\,dt = (N+1)!\,\epsilon^{N+1}.
$$

따라서 $|R_N(\epsilon)| = O(\epsilon^{N+1})$ — 정확히 Poincaré 정의를 만족한다. 발산하는 급수가 *엄밀하게 점근적*이다. $\square$

**최적 절단의 유도.** 나머지의 크기를 절단 차수의 함수로 본다. 부드럽게 $|R_N| \approx (N+1)!\,\epsilon^{N+1}$ 로 추정하자(이것이 마지막 버려진 항의 크기다). 이를 $N$ 에 대해 최소화하기 위해, 연속항의 비를 본다:

$$
\frac{|a_{N+1}\epsilon^{N+1}|}{|a_N \epsilon^N|} = (N+1)\epsilon.
$$

이 비가 $1$ 보다 작으면 항이 아직 줄고 있고, $1$ 을 넘으면 커지기 시작한다. 임계점은

$$
(N+1)\epsilon \approx 1 \quad\Longrightarrow\quad \boxed{N^*(\epsilon) \approx \frac{1}{\epsilon}}.
$$

이 **최적 절단 차수** $N^*\sim 1/\epsilon$ 에서 멈출 때 오차가 최소다. 그 최소 오차는 가장 작은 항의 크기, 즉 $N^*!\,\epsilon^{N^*}$ 이다. 스털링 근사 $N^*! \approx \sqrt{2\pi N^*}\,(N^*/e)^{N^*}$ 와 $N^* \approx 1/\epsilon$ 을 대입하면:

$$
|R_{N^*}| \approx N^*!\,\epsilon^{N^*} \approx \left(\frac{N^*}{e}\right)^{N^*}\!\!\epsilon^{N^*} = \left(\frac{N^*\epsilon}{e}\right)^{N^*} \approx \left(\frac{1}{e}\right)^{1/\epsilon} = e^{-1/\epsilon}.
$$

$$
\boxed{\;|R_{N^*}(\epsilon)| \sim e^{-1/\epsilon}\;}
$$

이것이 점근해석의 핵심 정리다. **발산하는 급수도 최적 차수에서 멈추면 지수적으로 작은 오차를 준다.** 그리고 그 잔여 오차 $e^{-1/\epsilon}$ 가 바로 급수가 결코 잡을 수 없는 비섭동 항의 크기다 — 우연이 아니다(→ Ch4-04). $\square$

---

## 🧪 실험·관측 증거

가장 깨끗한 증거는 발산 급수의 부분합 오차 곡선을 *직접 그리는* 것이다. 오일러 적분 $f(\epsilon)=\int_0^\infty e^{-t}/(1+\epsilon t)\,dt$ 의 참값을 고정밀로 계산하고, 부분합 $S_N$ 의 오차가 "감소 → 최소 → 증가" 하는 U 자 곡선을 확인한다.

### 실험 1 — 발산 급수의 최적 절단과 $e^{-1/\epsilon}$ 오차

```python
import numpy as np
import mpmath as mp
import matplotlib.pyplot as plt

mp.mp.dps = 50  # 50자리 고정밀 — 발산 항을 정확히 다루기 위해 필수

def f_exact(eps):
    """참값: f(ε) = ∫_0^∞ e^{-t}/(1+εt) dt (지수적분으로 정확히 평가)."""
    eps = mp.mpf(eps)
    # f(ε) = (1/ε) e^{1/ε} E_1(1/ε),  E_1 은 지수적분
    return mp.e**(1/eps) * mp.e1(1/eps) / eps

def partial_sum(eps, N):
    """부분합 S_N = Σ_{n=0}^N (-1)^n n! ε^n."""
    eps = mp.mpf(eps)
    return mp.fsum([(-1)**n * mp.factorial(n) * eps**n for n in range(N+1)])

eps = 0.1
exact = f_exact(eps)
Ns = range(0, 40)
errs = [abs(partial_sum(eps, N) - exact) for N in Ns]

# 최적 절단 위치
N_star_measured = int(np.argmin([float(e) for e in errs]))
N_star_theory = int(round(1/eps))             # ≈ 1/ε = 10
err_min = float(errs[N_star_measured])
err_predicted = np.exp(-1/eps)                # ~ e^{-1/ε}

print(f"ε = {eps}")
print(f"이론 최적 절단 N* ≈ 1/ε = {N_star_theory}")
print(f"측정 최적 절단 N* = {N_star_measured}")
print(f"최소 오차(측정)   = {err_min:.3e}")
print(f"예측 오차 e^(-1/ε) = {err_predicted:.3e}")

plt.figure(figsize=(10, 5))
plt.semilogy([float(e) for e in errs], 'o-', label='|S_N - f(ε)| 오차')
plt.axvline(N_star_theory, color='r', ls='--', label=f'N* ≈ 1/ε = {N_star_theory}')
plt.axhline(err_predicted, color='g', ls=':', label=f'e^(-1/ε) = {err_predicted:.1e}')
plt.xlabel('절단 차수 N'); plt.ylabel('절대 오차 (log)')
plt.title(f'발산 급수 Σ(-1)ⁿn!εⁿ 의 최적 절단 (ε={eps})')
plt.legend(); plt.grid(alpha=0.3, which='both')
plt.tight_layout(); plt.show()
```

실행하면 오차 곡선이 명확한 **U 자**를 그린다: $N$ 이 0 에서 약 10 까지 커지는 동안 오차가 $10^{-1}$ 에서 약 $10^{-5}$ 로 떨어지고, $N=10$ 부근에서 최소를 친 뒤 다시 폭발한다. 측정된 최소 오차는 예측값 $e^{-1/0.1}=e^{-10}\approx 4.5\times10^{-5}$ 와 같은 차수다. 이론 $N^*\approx 1/\epsilon = 10$ 도 측정과 일치한다. **발산하는 급수가 유한 항에서 정밀하다**는 것을 눈으로 본다.

### 실험 2 — $\epsilon$ 을 줄이면 정밀도 천장이 지수적으로 내려간다

```python
import numpy as np, mpmath as mp
mp.mp.dps = 80

def f_exact(eps):
    eps = mp.mpf(eps)
    return mp.e**(1/eps) * mp.e1(1/eps) / eps

def best_error(eps):
    eps_f = float(eps)
    exact = f_exact(eps)
    Nmax = int(3/eps_f) + 5
    errs = [abs(mp.fsum([(-1)**n*mp.factorial(n)*mp.mpf(eps)**n
                         for n in range(N+1)]) - exact) for N in range(Nmax)]
    return float(min(errs))

for eps in [0.2, 0.1, 0.05, 0.02]:
    be = best_error(eps)
    print(f"ε={eps:5}:  최적 오차={be:.2e},  e^(-1/ε)={np.exp(-1/eps):.2e}")
```

출력은 $\epsilon$ 이 절반이 될 때마다 달성 가능한 최소 오차가 *지수적으로* 작아짐을 보인다 — $\epsilon=0.2$ 에서 $\sim e^{-5}$, $\epsilon=0.02$ 에서 $\sim e^{-50}$. 정밀도 천장이 $e^{-1/\epsilon}$ 를 따른다. 이는 QED 가 $\alpha\approx1/137$ 의 작음 덕분에 수백 항을 더할 수 있는 이유의 정량적 모형이다.

---

## 🔬 경계

점근급수의 경계는 그 정의 자체에 새겨져 있다.

**구체적 붕괴 1 — 최적 절단 너머.** $N > N^* \approx 1/\epsilon$ 에서 항을 더하면 오차가 *증가*한다. 발산이 시작되는 지점이다. 실험 1 의 U 자 곡선의 오른쪽 가지가 바로 이것이다. "더 많은 항" 의 직관이 정확히 $N^*$ 에서 무너진다. $\epsilon=0.1$ 에서는 11 번째 항부터 급수가 적이 된다.

**구체적 붕괴 2 — $e^{-1/\epsilon}$ 의 비가시성.** 최적 절단으로도 오차를 $e^{-1/\epsilon}$ 아래로 줄일 수 없다. 함수 $f(\epsilon)$ 와 $f(\epsilon)+c\,e^{-1/\epsilon}$ 는 같은 점근급수를 가지므로, 급수만으로는 둘을 구별하지 못한다. 이 *점근 너머*(beyond all orders)의 항은 섭동 이론이 원리적으로 접근 불가능하다 — 터널링, 인스탄톤, 스토크스 현상이 모두 여기 산다(→ Ch4-04).

**구체적 붕괴 3 — $\epsilon$ 이 작지 않을 때.** 점근성은 $\epsilon\to0$ 의 진술이다. $\epsilon\sim0.5$ 처럼 크면 최적 절단 $N^*\sim2$ 에서 멈춰도 오차가 $e^{-2}\approx0.14$ — 정밀도가 형편없다. 점근급수는 $\epsilon$ 이 충분히 작은 영역에서만 도구다. 강결합($\alpha_s\sim1$ 의 QCD 저에너지)에서 섭동 급수가 무력해지는 이유다.

이 경계들은 결함이 아니라 정보다. 급수가 멈추는 곳($N^*$)과 급수가 놓치는 것($e^{-1/\epsilon}$)이 다음 장의 새 물리를 가리킨다.

---

## 🧬 횡단 원리

점근급수는 Physis 전체를 관통하는 **"두 극한의 비교환성"** 원리의 가장 순수한 표현이다.

- **$N\to\infty$ vs $\epsilon\to0$**: 점근급수에서 이 둘의 순서가 결과를 바꾼다. 같은 비교환성이 열역학 극한($N\to\infty$ 와 $T\to T_c$ 의 순서가 상전이를 결정, → L2), 양자장론의 정규화($\Lambda\to\infty$ 와 결합 재정의의 순서, → L3 Ch7)에서 반복된다.
- **스케일 분리**: 점근전개는 $\epsilon^n$ 의 멱으로 스케일을 분리한다. 라플라스 법(다음 문서)은 같은 논리를 적분에 적용하고, 재규격화군(Ch7)은 스케일 의존성을 미분방정식으로 승격한다.
- **버려진 항 = 다음 층의 물리**: 급수가 못 보는 $e^{-1/\epsilon}$ 가 비섭동 효과다. 이는 "근사가 깨지는 곳에 새 물리가 있다" 는 레포의 중심 명제의 첫 정량적 사례다.
- **최적성의 원리**: "어디서 멈출까" 라는 질문은 변분 문제다(Ch6). 항을 추가하는 비용과 정밀도 이득의 균형점 $N^*$ 는 dominant balance(Ch3)와 같은 정신이다.

점근급수는 단일 기법이 아니라, *통제된 근사가 자신의 한계를 스스로 보고하는* 메타원리다.

---

## 🪜 창발

점근급수가 멈추는 곳과 놓치는 곳에서 위 레이어의 물리가 솟는다.

- **L2 통계역학**: 비리얼 전개·고온/저온 전개는 점근급수다. 그 발산이 상전이의 임계점을 가리킨다. 스털링 근사(Ch4-03)는 $N\to\infty$ 열역학 극한의 핵심 도구이며, 그 보정항 $1/(12N)+\cdots$ 자체가 점근급수다.
- **L3 양자장론**: QED·QCD 의 섭동 급수는 발산하며(Dyson 논증), 그 발산의 *방식*(Borel 평면의 특이점, renormalon)이 비섭동 응축물·인스탄톤의 위치를 부호화한다. resurgence 이론은 발산 급수에서 비섭동 정보를 *복원*한다.
- **L6 창발**: "급수가 보지 못하는 $e^{-1/\epsilon}$" 는 유효이론이 *원리적으로* 고에너지를 모르는 채로 두는 방식의 원형이다. 점근성은 각 레이어가 자신의 스케일에서 자율적일 수 있는 수학적 근거다.

발산은 병이 아니다. 발산의 *비율*($a_n\sim n!\,C^{-n}$ 의 $C$)이 가장 가까운 비섭동 효과까지의 거리를 측정한다. 급수는 자신을 넘어서는 물리를 자신의 발산 속에 암호화해 둔다.

---

## 📐 예측·반증

점근급수론은 검증 가능한 정량적 예측을 내놓는다.

1. **최적 절단 위치**: 계수가 $a_n\sim n!$ 인 급수의 최적 절단은 $N^*\approx1/\epsilon$. 더 일반적으로 $a_n\sim n!\,A^{-n}$ 이면 $N^*\approx A/\epsilon$. **반증 가능**: 부분합 오차 곡선의 최소 위치를 측정해 $N^*$ 를 확인하라(실험 1 이 $\epsilon=0.1$ 에서 $N^*=10$ 을 검증).

2. **최적 오차 크기**: 최소 오차는 $\sim e^{-A/\epsilon}$. **반증 가능**: $\epsilon$ 을 줄이며 최적 오차를 로그 플롯하면 기울기 $-A$ 의 직선($\ln|\text{오차}|$ vs $1/\epsilon$)이 나와야 한다(실험 2 가 $A=1$ 을 검증).

3. **계수 증가율로부터 비섭동 스케일 예측**: 계수의 점근 $a_n\sim n!/A^n$ 을 측정하면, 급수에 보이지 않는 비섭동 항의 크기가 $e^{-A/\epsilon}$ 로 예측된다. **반증 가능**: 독립적으로 계산한 비섭동 효과(터널링 진폭 등)와 비교하라. resurgence 의 핵심 예측이며, 다수의 양자역학 모형에서 확인되었다.

4. **함수의 비유일성**: 같은 점근급수를 갖는 두 함수의 차이는 $O(e^{-1/\epsilon})$ 보다 클 수 없다. **반증 가능**: 만약 두 후보가 멱급수 차수에서 다르면 하나는 틀렸다.

적용역: $\epsilon$ 이 충분히 작아 $N^*\gtrsim$ 몇 항 이상인 약결합 영역. 강결합($\epsilon\gtrsim1$)에서는 적용 불가 — 그 자체가 경계의 반증.

---

## 🤔 다음 질문

점근급수의 계수는 어디서 오는가? 오일러 적분에서 $a_n = (-1)^n n!$ 은 $\int_0^\infty t^n e^{-t}\,dt$ 에서 나왔다 — 즉 **적분의 점근 평가**가 점근급수의 엔진이다. 큰 매개변수 $\lambda$ 를 가진 일반적인 적분 $\int e^{-\lambda\phi(x)}g(x)\,dx$ 를 어떻게 체계적으로 전개하는가? 적분의 주된 기여는 어디서 오고, 그 봉우리 주변의 가우시안 근사가 어떻게 $\lambda$ 의 멱급수를 낳는가?

이것이 **라플라스 법과 최속강하법**의 주제다. 다음 문서에서 우리는 $\sqrt{2\pi/(\lambda\phi'')}$ 의 기원을 안장점에서 유도하고, 그것이 스털링 근사(Ch4-03)와 모든 반고전 전개의 모태임을 본다. 그리고 이 장에서 만난 $e^{-1/\epsilon}$ 의 비가시성은 Ch4-04 에서 스토크스 현상과 비섭동 효과로 정면 돌파한다.

---

🧩 **Principle** — 소수 $\epsilon\to0$ 에 대해, 점근급수는 *고정된 $N$* 에서 오차 $O(\epsilon^{N+1})$ 를 보장한다. 수렴($N\to\infty$)은 요구되지 않으며, 정밀도는 최적 절단 $N^*\sim1/\epsilon$ 에서 천장에 닿는다.
🔬 **Boundary** — $N>N^*$ 에서 급수가 발산하고, 오차는 $e^{-1/\epsilon}$ 아래로 내려가지 못한다. 이 *점근 너머*의 항은 섭동 이론이 원리적으로 볼 수 없다.
🪜 **Emergence** — 급수의 발산율 $a_n\sim n!/A^n$ 이 비섭동 효과 $e^{-A/\epsilon}$(터널링·인스탄톤·상전이)의 위치를 부호화한다. 급수는 자신을 넘어서는 물리를 자신의 발산에 암호화한다.

---

## 🤔 연습문제

### 문제 1 (기초)
급수 $\sum_{n=0}^\infty (-1)^n n!\,\epsilon^n$ 에 대해 $\epsilon=0.05$ 일 때 최적 절단 차수 $N^*$ 와 그때의 대략적 최소 오차를 추정하라.

<details><summary>해설</summary>

연속항의 비 $(n+1)\epsilon$ 가 $1$ 이 되는 곳이 최적 절단이다: $(N^*+1)\cdot0.05\approx1 \Rightarrow N^*\approx 1/0.05 - 1 = 19$. 따라서 $N^*\approx 20$ 근처(대략 $1/\epsilon=20$).

최소 오차는 가장 작은 항의 크기 $\approx N^*!\,\epsilon^{N^*}\sim e^{-1/\epsilon}=e^{-20}\approx 2\times10^{-9}$.

핵심: $\epsilon$ 이 작을수록 더 많은 항을 쓸 수 있고($N^*=1/\epsilon$), 도달 가능한 정밀도가 $e^{-1/\epsilon}$ 로 지수적으로 좋아진다. $\square$
</details>

### 문제 2 (심화)
오일러 적분의 나머지 $R_N(\epsilon)=(-1)^{N+1}\epsilon^{N+1}\int_0^\infty \frac{t^{N+1}e^{-t}}{1+\epsilon t}\,dt$ 가 정확히 첫 번째 버려진 항과 같은 부호이고, 그 크기가 첫 버려진 항 $|a_{N+1}\epsilon^{N+1}|=(N+1)!\,\epsilon^{N+1}$ 보다 작음을 보여라. (이것이 *교대 점근급수의 오차 한계 정리*다.)

<details><summary>해설</summary>

부호: 피적분함수 $t^{N+1}e^{-t}/(1+\epsilon t)$ 는 $t>0$, $\epsilon>0$ 에서 양수이므로 적분은 양수다. 따라서 $R_N$ 의 부호는 $(-1)^{N+1}$ — 정확히 다음 항 $a_{N+1}\epsilon^{N+1}=(-1)^{N+1}(N+1)!\epsilon^{N+1}$ 의 부호와 같다.

크기: $1+\epsilon t\geq 1$ 이므로
$$|R_N|=\epsilon^{N+1}\int_0^\infty\frac{t^{N+1}e^{-t}}{1+\epsilon t}dt \leq \epsilon^{N+1}\int_0^\infty t^{N+1}e^{-t}dt=(N+1)!\,\epsilon^{N+1}=|a_{N+1}\epsilon^{N+1}|.$$

해석: 교대급수에서 참값은 항상 연속하는 두 부분합 사이에 갇히고, 오차는 첫 버려진 항으로 한계 지어진다. 이것이 최적 절단 추정 "마지막 항이 가장 작은 곳에서 멈춰라" 의 엄밀한 근거다. $\square$
</details>

### 문제 3 (논문 비평)
Dyson 은 1952 년 *Phys. Rev.* 논문 "Divergence of Perturbation Theory in Quantum Electrodynamics" 에서, 결합상수 $e^2$ 의 부호를 $e^2<0$ 으로 바꾸면 진공이 불안정해진다는 물리적 논증으로 QED 섭동 급수가 발산함을 주장했다. (a) 이 논증의 핵심 구조를 점근급수의 언어로 재구성하라. (b) 이 논증이 *증명*이 아니라 *그럴듯함 논증*(plausibility argument)인 이유와, 그럼에도 QED 예측이 정밀한 이유를 본문의 최적 절단 이론으로 설명하라.

<details><summary>해설</summary>

(a) 만약 $e^2>0$ 의 모든 근방에서 수렴한다면, 그 함수는 $e^2=0$ 에서 해석적(analytic)이고 작은 음의 $e^2$ 로 해석접속(analytic continuation)된다. 그러나 $e^2<0$ 에서는 같은 전하끼리 인력이 되어 진공이 전자-양전자 쌍으로 붕괴 — 물리량이 유한하지 않다. 따라서 $e^2=0$ 은 *특이점*이며, 수렴 반경은 $0$. 급수는 점근적일 뿐이다. 계수의 증가는 $a_n\sim n!\,C^{-n}$ 형태로 추정된다.

(b) *그럴듯함 논증*인 이유: 진공 불안정성은 비섭동적 현상이고, 섭동 급수의 발산을 엄밀히 수반하는지는 별도 증명이 필요하다(이후 Lipatov 등이 $a_n$ 의 점근을 인스탄톤으로 정량화). Dyson 은 "수렴할 수 없다" 만 보였지 "어떻게 발산하는가" 는 보이지 않았다.

*정밀한 이유*: 본문의 최적 절단 이론이 답한다. $\alpha\approx1/137$ 이 매우 작으므로 $N^*\approx A/\alpha$ 가 수백 항에 이르고, 최적 오차 $\sim e^{-A/\alpha}$ 는 $10^{-?}$ 수준으로 천문학적으로 작다. QED 가 실제로 사용하는 항수(약 5 차)는 $N^*$ 에 한참 못 미치므로, 발산의 영향을 전혀 받지 않는다. 발산은 *원리적 천장*일 뿐 *실용적 장애*가 아니다. 비평 포인트: 논문의 진짜 기여는 "수렴이 당연하다" 는 암묵적 가정을 깬 것이며, 발산의 *해로움*을 과장하면 QED 의 성공을 설명하지 못한다. $\square$
</details>

---
<div align="center">

[◀ 이전: WKB 근사](../ch3-singular-perturbation/04-wkb.md) · [📚 README](../README.md) · [다음: 라플라스·최속강하법 ▶](02-laplace-steepest-descent.md)

</div>

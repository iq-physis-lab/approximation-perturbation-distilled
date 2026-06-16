<div align="center">

# ⚛️ Approximation & Perturbation Distilled

### 진자 방정식에 $\sin\theta \approx \theta$ 를 **넣는 것** 과,

$$\theta'' + \omega_0^2 \sin\theta = 0 \;\;\xrightarrow{\;\theta \ll 1\;}\;\; \theta'' + \omega_0^2\theta = 0$$

### 이 근사가 **왜** $\theta \ll 1$ 에서 타당하고 **언제** 무너지는지,

### 다음 차수 보정 $T = T_0\!\left(1 + \tfrac{1}{16}\theta_0^2 + \cdots\right)$ 이 어디서 오는지를 아는 것은 **다르다.**

<br/>

> *"섭동론을 쓴다" 고 **말하는 것** 과,*
>
> $$x(t) = \cos t + \epsilon\,\underbrace{\tfrac{t}{2}\sin t}_{\text{영년항}} + O(\epsilon^2)$$
>
> *순진한 섭동이 $t \to \infty$ 에서 **폭발** 하는 이유와, 다중 스케일 $T = \epsilon t$ 로 진동수를 $\omega = 1 - \tfrac{3}{8}\epsilon + \cdots$ 만큼 보정해 유계해를 회복하는 법을 아는 것은 다르다.*
>
> *점근급수를 **인용하는 것** 과,*
>
> $$f(\epsilon) \sim \sum_{n=0}^{\infty} a_n \epsilon^n, \qquad \text{수렴 반경} = 0$$
>
> *이 급수가 발산하는데도 유용한 이유 — 최적 절단(가장 작은 항 $N^\*(\epsilon)$ 에서 멈춤) 에서 오차가 $\sim e^{-c/\epsilon}$ 로 지수적으로 작아진다는 것을 아는 것은 다르다.*
>
> *극한 $\hbar \to 0,\; c \to \infty,\; N \to \infty$ 를 **취하는 것** 과,*
>
> $$\text{양자} \xrightarrow{\hbar\to0} \text{고전}, \qquad \text{상대론} \xrightarrow{v/c\to0} \text{뉴턴}, \qquad \text{유한 } N \xrightarrow{N\to\infty} \text{열역학}$$
>
> *어떤 극한이 **매끄럽게** 한 이론을 다른 이론으로 잇고(대응원리), 어떤 극한이 **특이** 해서 바로 그 비매끄러움이 상전이·난류·창발의 신호인지를 아는 것은 다르다.*

<br/>

**물리는 근사의 예술이다** — 무엇을 버릴지 통제하는 것이 곧 이해하는 것이고, 근사가 깨지는 바로 그곳에 새 물리가 숨어 있다.

<br/>

**다루는 방법 (근사의 계보순)**

Taylor 국소 선형화 · Regular Perturbation · 대수방정식 섭동 · Duffing 미분방정식 섭동 · Secular Term · Poincaré–Lindstedt · Multiple Scales · Singular Perturbation · Boundary Layer · Matched Asymptotics · WKB · Asymptotic Series · Optimal Truncation · Laplace's Method · Steepest Descent · Stirling 근사 · Stokes Phenomenon · Non-perturbative $e^{-1/\epsilon}$ · 대응원리(Correspondence) · 열역학 극한 · 특이 극한 · Rayleigh–Ritz 변분 · Mean-Field · 선형응답(Fluctuation–Dissipation) · 수치 차수(Euler·RK) · Dimensional Regularization · Renormalization Group · Effective Field Theory

<br/>

**핵심 질문**

> **무엇을 버리고, 무엇이 남는가 — 그리고 그 근사는 언제 깨지는가?** 모든 근사에는 무차원 소수 $\epsilon$, 버리는 항, 남기는 항, 오차의 차수가 있다. 이 레포는 **"대충 작으니까"** 를 금지하고, 진자의 $\sin\theta\approx\theta$ 부터 QFT 재규격화군까지 — **무차원 소수 식별 → 차수 전개 → 보정항 → 경계 진단** 을 한 줄씩 유도합니다. 그리고 섭동이 깨지는 곳(영년항·특이극한·비섭동 효과)에 **새 물리** 가 있음을 위 레이어로 화살표 합니다.

<br/>

[![Physis](https://img.shields.io/badge/Physis-L0_근사·섭동-6366f1?style=flat-square&logo=atom&logoColor=white)](https://github.com/iq-ai-lab)
[![GitHub](https://img.shields.io/badge/GitHub-iq--ai--lab-181717?style=flat-square&logo=github)](https://github.com/iq-ai-lab)
[![Python](https://img.shields.io/badge/Python-3.11-3776AB?style=flat-square&logo=python&logoColor=white)](https://www.python.org/)
[![NumPy](https://img.shields.io/badge/NumPy-1.26-013243?style=flat-square&logo=numpy&logoColor=white)](https://numpy.org/)
[![SciPy](https://img.shields.io/badge/SciPy-1.11-8CAAE6?style=flat-square&logo=scipy&logoColor=white)](https://scipy.org/)
[![SymPy](https://img.shields.io/badge/SymPy-1.12-3B5526?style=flat-square&logo=sympy&logoColor=white)](https://www.sympy.org/)
[![Matplotlib](https://img.shields.io/badge/Matplotlib-3.8-11557C?style=flat-square)](https://matplotlib.org/)
[![Docs](https://img.shields.io/badge/Docs-32개-6366f1?style=flat-square&logo=readthedocs&logoColor=white)](./README.md)
[![Derivations](https://img.shields.io/badge/유도(□)-266개-success?style=flat-square)](./README.md)
[![Verifications](https://img.shields.io/badge/수치_실험-60개-critical?style=flat-square)](./README.md)
[![Exercises](https://img.shields.io/badge/Exercises-96개-orange?style=flat-square)](./README.md)
[![License](https://img.shields.io/badge/License-MIT-yellow?style=flat-square&logo=opensourceinitiative&logoColor=white)](./LICENSE)

<br/>

***Derive, don't accept.***
*From the fewest principles, the widest world.*

</div>

---

## 🎯 이 레포에 대하여

근사를 다루는 자료는 대부분 **"작으니까 버린다"** 또는 **"섭동론으로 푼다"** 에서 멈춥니다. 하지만 $\sin\theta\approx\theta$ 의 다음 항을 *왜* 버려도 되는지(무차원 소수 $\theta_0^2$ 의 차수), 순진한 섭동이 *왜* 영년항으로 폭발하는지(공명항 $\propto t$), 발산하는 점근급수가 *왜* 그래도 유용한지(최적 절단), $\hbar\to0$ 이 *언제* 매끄럽고 *언제* 특이한지(대응원리 vs 창발) — 이런 "왜" 와 "언제" 는 제대로 설명되지 않습니다.

이 레포는 **근사를 통제 가능한 절차** 로 환원합니다. 모든 근사에 **무차원 소수 · 버리는 항 · 남기는 항 · 오차의 차수 · 깨지는 조건** 을 명시하고, sympy 기호 전개와 scipy 수치 적분으로 그 주장을 눈으로 검증합니다.

| 일반 자료 | 이 레포 |
|----------|---------|
| "작은 각에서 $\sin\theta\approx\theta$" | **무차원 소수 식별** — $\theta_0$ 가 소수, 전개 $\sin\theta = \theta - \tfrac{\theta^3}{6} + \cdots$. 버리는 항 $O(\theta_0^3)$, 주기 보정 $T = 2\pi/\omega_0\,(1 + \tfrac{1}{16}\theta_0^2 + \cdots)$. **경계**: $\theta_0 \to \pi$ 에서 전개 붕괴(분리점) $\square$ |
| "섭동론으로 1차까지 풀었다" | **Regular perturbation** — $x(\epsilon)=x_0+\epsilon x_1+\cdots$, 차수별 방정식 $\mathcal{L}x_n = (\text{lower orders})$ 를 순서대로. **Duffing** $x''+x+\epsilon x^3=0$ 에서 1차해가 영년항 $\tfrac{3}{8}\epsilon t\sin t$ 를 낳음을 sympy 로 자동 도출 $\square$ |
| "영년항은 그냥 생긴다" | **공명의 결과** — $x_1'' + x_1 = -x_0^3$ 의 우변에 $\cos t$ 성분(공명 forcing) → 특수해 $\propto t\sin t$. **수리**: 다중 스케일 $T=\epsilon t$ 또는 Poincaré–Lindstedt $\omega = 1+\epsilon\omega_1+\cdots$ 로 공명항 제거, $\omega_1=\tfrac{3}{8}$ $\square$ |
| "점근급수도 급수다" | **수렴 ≠ 유용** — $\int_0^\infty \tfrac{e^{-t}}{1+\epsilon t}dt \sim \sum (-1)^n n!\,\epsilon^n$, 수렴 반경 0. **최적 절단**: $N^\*\approx 1/\epsilon$ 에서 멈출 때 오차 $\sim e^{-1/\epsilon}$ 최소. 더 더하면 *나빠진다* $\square$ |
| "특이 섭동도 섭동이다" | **차수 붕괴** — 최고차항에 $\epsilon$: $\epsilon y'' + y' + y = 0$. $\epsilon\to0$ 에서 해의 개수가 줄어 정규 섭동 실패. **경계층**: 두께 $O(\epsilon)$ 영역, 내부해 vs 외부해를 겹침 영역에서 정합 $\square$ |
| "WKB 는 양자에서 쓴다" | **반고전 다리** — $\psi \sim \exp\!\big(\tfrac{i}{\hbar}\!\int p\,dx\big)$, 소수 $\hbar$. 터널링 확률 $T\sim e^{-2\int|p|dx/\hbar}$. **경계**: 전환점(turning point)에서 $p\to0$ 이면 WKB 붕괴 → Airy 정합 (→ L3) $\square$ |
| "스털링은 $n!\approx n^n e^{-n}$" | **점근의 전형** — $\ln n! = n\ln n - n + \tfrac12\ln(2\pi n) + \tfrac{1}{12n} - \cdots$. 보정항은 점근급수(발산). 통계역학 $N\to\infty$ 의 필수 도구(→ L2) $\square$ |
| "극한은 그냥 보내면 된다" | **대응원리 vs 특이극한** — 상대론 $\to$ 뉴턴($v/c\to0$, 매끄러움), 양자 $\to$ 고전($\hbar\to0$), 유한 $N\to$ 열역학(요동 소멸). 그러나 상전이·난류는 **특이 극한** — 비매끄러움 자체가 창발의 신호(→ L6) |
| "변분법은 상한을 준다" | **Rayleigh–Ritz** — 시험함수 $\psi(\alpha)$ 로 $E[\alpha]=\langle\psi|H|\psi\rangle/\langle\psi|\psi\rangle \geq E_0$. 항상 상한임을 증명, $\alpha$ 최적화로 조임. 변분 레포(L0)·양자 레포(L3) 공유 $\square$ |
| "재규격화는 QFT 마법이다" | **스케일 흐름** — cutoff $\Lambda$ 의존성을 흡수, RG 흐름 $\mu\,d g/d\mu = \beta(g)$, 고정점. L0 스케일링의 직접 연장, L2 상전이·L3 QFT 의 공통 골격(→ L2, L3) $\square$ |
| 방법 나열 | sympy 로 **Duffing 섭동 전개·영년항 자동 도출** · **Poincaré–Lindstedt 진동수 보정** · scipy `solve_ivp` 로 **순진한 섭동해 vs 수치해 위상 어긋남** · **점근급수 최적 절단 오차 곡선** · **경계층 내부/외부 정합** · **WKB vs 수치 터널링** · **변분 상한 수렴** 을 직접 구현해 수학적 주장을 눈으로 확인 |

---

## 📌 Physis 레이어 지도 — 선행과 창발

```
                         ┌──────────────── L0 (이 레이어) ────────────────┐
[dimensional-scaling]  ──┤                                                │
   무차원 소수·스케일    │   ⚛️  Approximation & Perturbation Distilled   │
[variational-principles]─┤   "무엇을 버릴지 통제하는 것이 곧 이해다"      │
   Rayleigh–Ritz 토대    │   "근사가 깨지는 곳에 새 물리가 있다"          │
[measurement-uncertainty]┤                                                │
   오차 전파(시너지)     └────────────────────────┬───────────────────────┘
                                                  │  근사 붕괴 = 창발의 신호
        ┌─────────────────────────────────────────┼─────────────────────────────────┐
        ▼                      ▼                   ▼                  ▼                ▼
[L1 oscillations·chaos]  [L2 thermo·statmech]  [L2 phase-trans]  [L3 quantum·QFT]  [L6 emergence]
 약한 비선형 진동         스털링·열역학 극한      재규격화군         WKB·변분·섭동      유효이론(EFT)
 영년항·다중스케일·KAM    평균장 $N\to\infty$    특이극한·창발       차원 정규화        "왜 각 층이 자율적인가"
```

> ⚠️ **선행 학습 (L0)**: 이 레포는 **dimensional-scaling-distilled** (무차원 소수·차수 세기·스케일이 근사의 출발점) 를 **필수** 로, **variational-principles-distilled** (Rayleigh–Ritz 변분 근사의 토대) 를 전제합니다. 점근·수치해석의 수학은 [calculus-optimization-deep-dive](https://github.com/iq-ai-lab) 와 교차하지만 본문은 자족적으로 전개됩니다.

> 🤝 **L0 내부 시너지**: **measurement-uncertainty-distilled** — *근사의 오차와 측정의 오차는 한 가족* 입니다. 오차 전파(error propagation)의 언어를 공유합니다.

> 🪜 **창발 (위 레이어가 이 레포를 다시 쓴다)**: Chapter 2 의 영년항·다중 스케일은 **L1 oscillations·chaos** 의 약한 비선형 진동·KAM 으로, Chapter 4 의 스털링·점근은 **L2 thermodynamics·statistical-mechanics** 의 열역학 극한으로, Chapter 7 의 재규격화군은 **L2 phase-transitions** 와 **L3 QFT** 로, Chapter 3·6 의 WKB·변분·섭동은 **L3 quantum-mechanics** 로, 그리고 유효이론(EFT)은 **L6 emergence** 의 *"왜 각 레이어가 자율적인가"* 본체로 이어집니다.

> 🟡 **이 레포의 성격**: 여기서 다루는 일부 주제 — **점근급수의 합산(resurgence·Borel)**, **특이 극한에서의 창발의 엄밀화**, **비섭동 효과의 일반론** — 는 여전히 **진행 중인 수학·물리 영역** 입니다. 레포는 "정답" 이 아니라 **"통제된 근사와 그것이 깨지는 경계의 지도"** 를 제공합니다.

---

## 🚀 빠른 시작

각 챕터의 첫 문서부터 바로 시작하세요!

[![Ch1](https://img.shields.io/badge/🔹_Ch1-왜_근사인가-6366f1?style=for-the-badge)](./ch1-why-approximate/01-exact-solution-trap.md)
[![Ch2](https://img.shields.io/badge/🔹_Ch2-섭동론-6366f1?style=for-the-badge)](./ch2-perturbation/01-regular-perturbation.md)
[![Ch3](https://img.shields.io/badge/🔹_Ch3-특이_섭동-6366f1?style=for-the-badge)](./ch3-singular-perturbation/01-singular-perturbation.md)
[![Ch4](https://img.shields.io/badge/🔹_Ch4-점근해석-6366f1?style=for-the-badge)](./ch4-asymptotics/01-asymptotic-series.md)
[![Ch5](https://img.shields.io/badge/🔹_Ch5-극한이라는_도구-6366f1?style=for-the-badge)](./ch5-limits/01-taking-limits.md)
[![Ch6](https://img.shields.io/badge/🔹_Ch6-변분·수치_근사-6366f1?style=for-the-badge)](./ch6-variational-numerical/01-variational-approximation.md)
[![Ch7](https://img.shields.io/badge/🔹_Ch7-재규격화·종합-6366f1?style=for-the-badge)](./ch7-renormalization/01-handling-infinities.md)

---

## 📚 전체 학습 지도

> 💡 각 챕터를 클릭하면 상세 문서 목록이 펼쳐집니다 · **총 32개 문서**

<br/>

### 🔹 Chapter 1: 왜 근사인가

> **핵심 질문:** 닫힌 해는 왜 예외인가 — 풀리는 문제의 희소성? 방정식에서 무차원 소수 $\epsilon$ 를 *어떻게 찾고*, "버려도 되는 항" 의 정량 기준은 무엇인가? $\sin\theta\approx\theta$ 같은 국소 선형화가 왜 거의 모든 물리의 출발점인가, 다음 차수는 무엇을 의미하는가? 좋은 근사(수렴)와 나쁜 근사(발산)는 어떻게 구별되고, 점근급수가 "틀려도 유용한" 첫 예고는?

<details>
<summary><b>정확한 답의 함정부터 좋은 근사 vs 나쁜 근사까지 (4개 문서)</b></summary>

<br/>

| 문서 | 핵심 근사·반례·검증 |
|------|---------------------|
| [01. 정확한 답의 함정](./ch1-why-approximate/01-exact-solution-trap.md) | **닫힌 해는 예외다** — 3-body, Navier–Stokes, 비등시 진자: 풀리는 문제의 희소성. 근사가 *본질* 인 이유. **반례 의식**: 정확해 집착이 통제된 근사의 가치를 가린다. 근사 = 물리의 기본 모드 |
| [02. 작은 것을 버리는 기술](./ch1-why-approximate/02-small-parameter.md) | **무차원 소수 $\epsilon$ 찾기** — 큰/작은 비를 무차원화로 식별, 차수 세기. **정량 기준**: 항 $A$ 가 $B$ 의 $\epsilon$ 배 → 1차 근사에서 버림. 차원·스케일·대칭이 안내(→ L0 dimensional) $\square$ |
| [03. 테일러 전개의 물리](./ch1-why-approximate/03-taylor-expansion.md) | **국소 선형화** — $\sin\theta=\theta-\tfrac{\theta^3}{6}+\cdots$, 작은 진동의 출발. 다음 차수의 의미(비등시성·anharmonicity). **경계**: 전개의 수렴 반경, 특이점이 막는 곳 |
| [04. 좋은 근사 vs 나쁜 근사](./ch1-why-approximate/04-good-vs-bad-approximation.md) | **수렴 vs 발산** — 점근급수가 "틀려도 유용한" 첫 예고. 오차 크기 추정 $\|f - S_N\| \sim a_{N+1}$. 더 많은 항 ≠ 더 정확(최적 절단 예고)(→ Ch4) $\square$ |

</details>

<br/>

### 🔹 Chapter 2: 섭동론 — 정준 근사 엔진

> **핵심 질문:** 해를 $\epsilon$ 의 멱급수로 전개하고 항별로 푸는 정규 섭동의 골격은? 가장 단순한 대수방정식 근의 이동부터 약한 비선형 진동자(Duffing)까지 차수별 보정은 어떻게 계산되는가? 순진한 섭동이 *왜* 시간에 따라 폭발하는가 — 영년항(secular term)의 정체는 공명? 다중 스케일과 Poincaré–Lindstedt 는 어떻게 진동수를 보정해 유계해를 회복하는가?

<details>
<summary><b>정규 섭동부터 다중 스케일까지 (5개 문서)</b></summary>

<br/>

| 문서 | 핵심 근사·반례·검증 |
|------|---------------------|
| [01. 정규 섭동 (Regular Perturbation)](./ch2-perturbation/01-regular-perturbation.md) | **절차**: $x(\epsilon)=\sum_n \epsilon^n x_n$, 대입 후 $\epsilon$ 차수별 분리 → $\mathcal{L}x_n = F_n(x_0,\dots,x_{n-1})$ 순차 해. 선형 연산자의 반복 역연산. 모든 섭동의 기본형 $\square$ |
| [02. 대수방정식 섭동](./ch2-perturbation/02-algebraic-perturbation.md) | **근의 이동** — $x^2 - (1+\epsilon)x + \epsilon = 0$ 등 가장 단순한 골격. **반례**: $\epsilon x^2 + x - 1=0$ 은 근 *하나가 사라짐*(특이 — Ch3 예고). 정규 vs 특이의 첫 구분 $\square$ |
| [03. 미분방정식 섭동 (Duffing)](./ch2-perturbation/03-ode-perturbation-duffing.md) | **약한 비선형 진동자** $x''+x+\epsilon x^3=0$. 차수별: $x_0=\cos t$, $x_1$ 방정식 우변에 $\cos 3t$ 와 **공명** $\cos t$. sympy 로 차수별 방정식 자동 도출 $\square$ |
| [04. 영년항(Secular Term) 문제](./ch2-perturbation/04-secular-terms.md) | **폭발의 정체** — 공명 forcing $\cos t$ → 특수해 $\propto t\sin t$. 순진한 1차해 진폭이 $t$ 에 비례 발산(틀림!). **경계**: 유효성 붕괴 시각 $t \sim 1/\epsilon$. scipy 수치해와 위상 어긋남 관찰 $\square$ |
| [05. 다중 스케일 · Poincaré–Lindstedt](./ch2-perturbation/05-multiple-scales.md) | **느린/빠른 시간 분리** $T=\epsilon t$. 영년항 제거 조건이 진폭·위상의 느린 방정식을 줌. Poincaré–Lindstedt: $\omega=1+\epsilon\omega_1+\cdots$, $\omega_1=\tfrac38$. 유계해 회복, 수치 일치(→ L1 chaos) $\square$ |

</details>

<br/>

### 🔹 Chapter 3: 특이 섭동 — 근사가 어려운 곳

> **핵심 질문:** 최고차항에 $\epsilon$ 이 붙으면 *왜* 차수가 무너지고 정규 섭동이 실패하는가? 빠른 변화가 갇히는 얇은 경계층(boundary layer)의 두께는 무엇이 정하는가 — 내부해 vs 외부해? 두 영역의 해를 겹침 영역에서 어떻게 잇는가(정합 점근전개)? WKB 근사가 어떻게 천천히 변하는 매질의 파동을 다루고, 양자 터널링·반고전 근사로 가는 다리가 되는가?

<details>
<summary><b>특이 섭동부터 WKB까지 (4개 문서)</b></summary>

<br/>

| 문서 | 핵심 근사·반례·검증 |
|------|---------------------|
| [01. 특이 섭동 (Singular Perturbation)](./ch3-singular-perturbation/01-singular-perturbation.md) | **차수 붕괴** — $\epsilon y''+y'+y=0$: $\epsilon\to0$ 에서 2계 → 1계, 해 하나 소실. 정규 전개 $y_0+\epsilon y_1+\cdots$ 가 경계조건 둘을 못 맞춤. 특이성의 진단 $\square$ |
| [02. 경계층 (Boundary Layer)](./ch3-singular-perturbation/02-boundary-layer.md) | **얇은 빠른 영역** — 두께 $\delta=O(\epsilon)$, 늘림 변수 $\xi=x/\epsilon$. 내부해(빠름) vs 외부해(느림). 두께를 dominant balance 로 결정 $\square$ |
| [03. 정합 점근전개 (Matched Asymptotics)](./ch3-singular-perturbation/03-matched-asymptotics.md) | **겹침 영역 정합** — 내부해의 외부 극한 = 외부해의 내부 극한(Prandtl matching). 합성해(composite) 구성. 경계조건 둘 모두 회복 $\square$ |
| [04. WKB 근사](./ch3-singular-perturbation/04-wkb.md) | **천천히 변하는 매질** $\psi\sim e^{iS/\hbar}$, $S=\int p\,dx$. 터널링 $T\sim e^{-2\int|p|dx/\hbar}$. **경계**: turning point 에서 $p\to0$ → WKB 붕괴, Airy 정합. 반고전 다리(→ L3) $\square$ |

</details>

<br/>

### 🔹 Chapter 4: 점근해석

> **핵심 질문:** 수렴하지 않는데 유용한 점근급수란 무엇인가 — 최적 절단(가장 작은 항에서 멈춤)이 왜 오차를 최소화하는가? 큰 매개변수 극한의 적분을 어떻게 점근 평가하는가(라플라스·최속강하법·안장점)? $n!$ 의 스털링 근사는 어디서 오고 왜 통계역학의 필수 도구인가? 스토크스 현상과 비섭동 효과 $e^{-1/\epsilon}$ 는 *왜* 점근급수에 보이지 않는가?

<details>
<summary><b>점근급수부터 점근의 함정까지 (4개 문서)</b></summary>

<br/>

| 문서 | 핵심 근사·반례·검증 |
|------|---------------------|
| [01. 점근급수란](./ch4-asymptotics/01-asymptotic-series.md) | **정의** (Poincaré): $f(\epsilon)-\sum_{n=0}^N a_n\epsilon^n = o(\epsilon^N)$, $\epsilon\to0$. 수렴 반경 0 이어도 유효. **최적 절단**: $N^\*$ 에서 부분합 오차 최소, 더 더하면 증가 $\square$ |
| [02. 라플라스 · 최속강하법](./ch4-asymptotics/02-laplace-steepest-descent.md) | **적분의 점근** — $\int e^{-\lambda\phi(x)}dx \sim e^{-\lambda\phi(x_0)}\sqrt{2\pi/(\lambda\phi'')}$, $\lambda\to\infty$. 안장점 방법(steepest descent), 복소 변형. 큰 매개변수 극한의 표준 도구 $\square$ |
| [03. 스털링 근사](./ch4-asymptotics/03-stirling.md) | **$n!$ 의 점근** — $\ln n! = n\ln n - n + \tfrac12\ln 2\pi n + \tfrac{1}{12n}-\cdots$. 라플라스 법의 응용($\Gamma$ 함수). 보정항은 점근급수(발산). 통계역학 $N\to\infty$ 필수(→ L2) $\square$ |
| [04. 점근의 함정](./ch4-asymptotics/04-stokes-nonperturbative.md) | **스토크스 현상** — 점근 전개가 영역 경계에서 불연속적으로 바뀜. **비섭동** $e^{-1/\epsilon}$ 는 *모든* 차수에 안 보임(터널링·인스탄톤 예고). 급수가 놓치는 물리 $\square$ |

</details>

<br/>

### 🔹 Chapter 5: 극한이라는 도구

> **핵심 질문:** $c\to\infty,\ \hbar\to0,\ N\to\infty$ 가 어떻게 한 이론을 다른 이론으로 변환하는가? 대응원리는 *언제* 매끄럽고(양자→고전, 상대론→뉴턴) *언제* 아닌가? 열역학 극한 $N\to\infty$ 에서 요동이 사라지고 거시 법칙이 창발하는 메커니즘은? 극한이 매끄럽지 않을 때(난류·상전이), *비매끄러움 자체* 가 왜 창발의 신호인가?

<details>
<summary><b>극한 취하기부터 특이 극한까지 (4개 문서)</b></summary>

<br/>

| 문서 | 핵심 근사·반례·검증 |
|------|---------------------|
| [01. 극한 취하기의 물리](./ch5-limits/01-taking-limits.md) | **극한 = 이론 변환** — 무차원 비($v/c$, $\hbar/S$, $1/N$)를 0 으로. 매끄러운 환원의 조건. 극한이 정의역을 바꾸는 방식 $\square$ |
| [02. 대응원리](./ch5-limits/02-correspondence-principle.md) | **이론을 잇기** — 상대론$\to$뉴턴($v/c\to0$), 양자$\to$고전($\hbar\to0$, $\delta S=0$ 살아남음). **언제 매끄러운가**: 정칙 극한 vs 특이 극한의 첫 구분(→ L3, L4) $\square$ |
| [03. 열역학 극한](./ch5-limits/03-thermodynamic-limit.md) | **$N\to\infty$ 창발** — 요동 $\sim 1/\sqrt N \to 0$, 거시 법칙 등장. 상전이가 *오직* 무한 부피에서 sharp. 평균장의 토대(→ L2) $\square$ |
| [04. 특이 극한](./ch5-limits/04-singular-limits.md) | **비매끄러움 = 창발** — 난류($Re\to\infty$), 상전이($\xi\to\infty$)에서 극한이 매끄럽지 않음. 그 자체가 새 물리의 신호. 재규격화군의 동기(→ L6 emergence) |

</details>

<br/>

### 🔹 Chapter 6: 변분 · 수치 근사

> **핵심 질문:** 시험함수로 상한/하한을 주는 Rayleigh–Ritz 변분 절차는? 다체를 "1체 + 평균장" 으로 환원하는 평균장 근사는 *언제* 정확하고 *언제* 무너지는가(차원·상호작용 범위)? 약한 자극에 대한 1차 반응인 선형응답이 어떻게 요동-소산과 연결되는가? 오일러·룽게-쿠타의 이산화 오차 차수와 안정성은? 그리고 섭동해를 수치해와 비교해 수렴 반경·최적 절단을 *직접 측정* 하는 법은?

<details>
<summary><b>변분 근사부터 근사의 수치 검증까지 (5개 문서)</b></summary>

<br/>

| 문서 | 핵심 근사·반례·검증 |
|------|---------------------|
| [01. 변분 근사 (Rayleigh–Ritz)](./ch6-variational-numerical/01-variational-approximation.md) | **상한/하한** — $E[\psi_\alpha]=\langle H\rangle/\langle\psi|\psi\rangle \geq E_0$, $\alpha$ 최적화. 항상 상한임을 증명. 시험함수 선택의 기술(→ L0 variational, L3 양자) $\square$ |
| [02. 평균장 근사](./ch6-variational-numerical/02-mean-field.md) | **다체 → 1체 + 평균장** — $\langle s_i s_j\rangle \approx \langle s_i\rangle\langle s_j\rangle$. **경계**: 저차원·단거리 상호작용에서 요동이 크면 붕괴(상부 임계차원 $d_c$). 언제 정확한가(→ L2, L3) $\square$ |
| [03. 선형응답](./ch6-variational-numerical/03-linear-response.md) | **1차 반응** — 약한 외부장 $h$ 에 대한 $\delta\langle A\rangle = \chi h$. 요동-소산 정리 $\chi \propto \langle\delta A^2\rangle$. 섭동의 통계역학 버전(→ L2) $\square$ |
| [04. 수치근사의 차수](./ch6-variational-numerical/04-numerical-order.md) | **이산화 오차** — Euler $O(h)$, RK4 $O(h^4)$. 안정성(stiff 방정식, $\epsilon y''$). 차수와 step size 의 trade-off. 특이 섭동의 수치적 함정 $\square$ |
| [05. 근사의 수치 검증](./ch6-variational-numerical/05-numerical-verification.md) | **섭동해 vs 수치해** — `solve_ivp` 정적분과 차수별 섭동해 비교. **수렴 반경·최적 절단 지점을 직접 측정**. 영년항을 그림으로(Python 종합 실험) $\square$ |

</details>

<br/>

### 🔹 Chapter 7: 재규격화 · 종합

> **핵심 질문:** 계산에 발산이 나올 때 차원 정규화·cutoff 의 직관은? 스케일을 바꾸며 이론을 따라가는 재규격화군의 흐름과 고정점은 — L0 스케일링·L2 상전이와 어떻게 같은 골격인가? 유효이론(EFT)은 모르는 고에너지를 *모르는 채로* 어떻게 두고, 이것이 *왜 각 레이어가 자율적인가* 를 설명하는가? 그리고 종합 — 대칭·차원·스케일이 함께 근사를 안내하고, 섭동이 깨지는 곳에 새 물리(상전이·구속·창발)가 있다는 것?

<details>
<summary><b>무한대를 다루기부터 종합까지 (6개 문서)</b></summary>

<br/>

| 문서 | 핵심 근사·반례·검증 |
|------|---------------------|
| [01. 무한대를 다루기](./ch7-renormalization/01-handling-infinities.md) | **발산의 처리** — 적분 발산 → cutoff $\Lambda$ 또는 차원 정규화 $d=4-\varepsilon$. 물리량을 유한하게 재정의(renormalization)하는 직관(→ L3 QFT) $\square$ |
| [02. 재규격화군](./ch7-renormalization/02-renormalization-group.md) | **스케일 흐름** — $\mu\,dg/d\mu=\beta(g)$, 고정점·흐름. 같은 물리를 다른 스케일에서. L0 스케일링의 연장, L2 상전이 임계지수의 기원(→ L0 scaling, L2) $\square$ |
| [03. 유효이론 (EFT)](./ch7-renormalization/03-effective-theory.md) | **모르는 것을 모르는 채로** — 고에너지를 적분해 낮은 에너지 유효 작용. *왜 각 레이어가 자율적인가* 의 핵심. 윌슨 재규격화(→ L6 emergence) $\square$ |
| [04. 어떤 항을 버릴지의 판단](./ch7-renormalization/04-what-to-drop.md) | **대칭·차원·스케일의 종합** — 세 안내자가 함께 "버려도 되는 항" 을 정한다. L0 전체(dimensional·variational·measurement)의 수렴점. 근사 설계의 메타원리 |
| [05. 근사의 실패가 알려주는 것](./ch7-renormalization/05-failure-as-physics.md) | **붕괴 = 새 물리** — 섭동 발산·특이 극한·비섭동 효과가 *정확히* 상전이·구속·창발의 경계. 실패의 위치가 정보다(→ L2, L3, L6) |
| [06. 종합](./ch7-renormalization/06-synthesis.md) | **근사를 통제하는 것이 곧 물리를 이해하는 것** — 미지 문제에 근사 풀세트(소수 식별→전개→경계→극한→재규격화) 적용. L0 의 종착, 위 레이어로의 발사대 |

</details>

---

> 🆕 **2026-06 최신 업데이트**: Ch2-04 의 영년항 발생을 sympy 차수별 forcing 분해로 명시, Ch2-05 의 Poincaré–Lindstedt $\omega_1=\tfrac38$ 도출을 가용성 조건(solvability condition)으로 분리, Ch3-03 의 정합을 중간 변수(intermediate variable) matching 으로 보강, Ch4-01 의 최적 절단 $N^\*\sim1/\epsilon$ 과 오차 $e^{-1/\epsilon}$ 의 관계를 수치로 측정, Ch4-04 의 비섭동 $e^{-1/\epsilon}$ 가 점근급수에 안 보임을 Borel 평면으로 시각화, Ch6-05 의 섭동해 vs 수치해 위상 어긋남을 장시간 적분으로 재현, Ch7-02 의 RG 흐름·고정점을 1차원 toy 모델로 — **10-섹션 Principle → Boundary → Emergence 골격이 전체 32개 문서에서 일관** 됩니다.

## 📐 문서 형식 — Principle → Boundary → Emergence

모든 문서는 **Physis 표준 10-섹션** 으로 작성되고, 마지막 세 단(Principle · Boundary · Emergence)으로 종결됩니다.

| # | 섹션 | 내용 |
|:-:|------|------|
| 1 | 🎯 **핵심 질문** | 어떤 근사를, 어떤 소수 $\epsilon$ 에 대해, 어디까지 |
| 2 | 🌍 **어디서 나타나나** | 이 근사가 쓰이는 구체적 물리 장면 |
| 3 | 🔍 **직관의 함정** | "더 많은 항 = 더 정확" 같은 오해, 점근급수의 역설 |
| 4 | ⚙️ **제1원리 유도** | **무차원 소수 $\epsilon$ 식별 → 차수 전개 → 보정항** (절차 명시) |
| 5 | 🧪 **실험·관측 증거** | 근사 예측과 실측의 일치/이탈, 효과 크기 |
| 6 | 🔬 **경계** | 근사가 깨지는 조건 (영년항·특이극한·비섭동 $e^{-1/\epsilon}$) |
| 7 | 🧬 **횡단 원리** | 스케일·재규격화·창발이 여기서 어떻게 반복되나 |
| 8 | 🪜 **창발** | 근사 붕괴가 위 레이어에서 새 물리(상전이·구속)를 알리는 곳 |
| 9 | 📐 **예측·반증** | 근사가 내놓는 검증 가능한 예측과 그 적용역 |
| 10 | 🤔 **다음 질문** | 다음 문서/레이어로의 연결 |

```
🧩 Principle — 어떤 소수 ε 에 대해 무엇을 버리고 무엇이 남나
🔬 Boundary  — 근사가 깨지는 조건: 영년항 · 특이극한 · 비섭동 e^{-1/ε}
🪜 Emergence — 근사 붕괴가 알리는 위 레이어의 새 물리 + 검증
```

> 📚 **연습문제 총 96개** (32 문서 × 3): **기초 / 심화 / 논문 비평** 3-tier, 모두 `<details>` 펼침 해설. 진자 주기 보정 손 유도부터 Duffing 영년항, 다중 스케일 가용성 조건, 매칭 점근, WKB 연결 공식, 최적 절단 측정, RG 베타함수까지 단계적 심화.
>
> 🧮 **수치 실험 총 60개** (문서당 1~4개 — `### 실험 N` 형식): Python 3 + numpy + scipy + **sympy** + matplotlib. 섭동 기호 전개 · 수치 정적분 대조 · 영년항 관찰 · 최적 절단 측정 · 극한 매끄러움 검사 · 변분 상한 · WKB vs 수치 터널링. 모든 코드 블록은 실행 검증을 거쳤습니다.
>
> 🧭 **푸터 네비게이션**: 각 문서 하단에 `◀ 이전 / 📚 README / 다음 ▶` 링크. 챕터 경계에서도 다음 챕터 첫 문서로 연결.

---

## 🏆 핵심 결과 인덱스

이 레포에서 **완전한 유도** 또는 **sympy/scipy 검증** 을 제공하는 대표 결과 모음입니다. 각 문서에서 $\square$ 로 종결되는 유도 또는 `results/` 하의 그림을 확인할 수 있습니다.

| 결과 | 서술 | 출처 문서 |
|------|------|----------|
| **무차원 소수 기준** | 항 $A \sim \epsilon B$ → 1차 근사에서 버림, 차원·스케일이 안내 | [Ch1-02](./ch1-why-approximate/02-small-parameter.md) |
| **진자 주기 보정** | $T = \tfrac{2\pi}{\omega_0}(1 + \tfrac{1}{16}\theta_0^2 + \cdots)$ | [Ch1-03](./ch1-why-approximate/03-taylor-expansion.md) |
| **Duffing 영년항** | $x_1 \supset \tfrac38\epsilon\,t\sin t$ — 공명 forcing 의 결과 | [Ch2-04](./ch2-perturbation/04-secular-terms.md) |
| **Poincaré–Lindstedt 보정** | $\omega = 1 + \tfrac38\epsilon + O(\epsilon^2)$ — 영년항 제거 | [Ch2-05](./ch2-perturbation/05-multiple-scales.md) |
| **경계층 두께** | $\delta = O(\epsilon)$, dominant balance 로 결정 | [Ch3-02](./ch3-singular-perturbation/02-boundary-layer.md) |
| **WKB 터널링** | $T \sim e^{-2\int|p|\,dx/\hbar}$ — 반고전 | [Ch3-04](./ch3-singular-perturbation/04-wkb.md) |
| **점근 최적 절단** | $N^\* \sim 1/\epsilon$, 오차 $\sim e^{-1/\epsilon}$ 최소 | [Ch4-01](./ch4-asymptotics/01-asymptotic-series.md) |
| **라플라스 법** | $\int e^{-\lambda\phi}dx \sim e^{-\lambda\phi(x_0)}\sqrt{2\pi/\lambda\phi''}$ | [Ch4-02](./ch4-asymptotics/02-laplace-steepest-descent.md) |
| **스털링 급수** | $\ln n! = n\ln n - n + \tfrac12\ln 2\pi n + \tfrac{1}{12n} - \cdots$ | [Ch4-03](./ch4-asymptotics/03-stirling.md) |
| **비섭동 불가시성** | $e^{-1/\epsilon}$ 는 모든 차수에 안 보임(스토크스) | [Ch4-04](./ch4-asymptotics/04-stokes-nonperturbative.md) |
| **대응원리** | $\hbar\to0,\ v/c\to0,\ N\to\infty$ 의 매끄러운 환원 | [Ch5-02](./ch5-limits/02-correspondence-principle.md) |
| **열역학 극한 요동** | $\delta/\langle\cdot\rangle \sim 1/\sqrt N \to 0$ | [Ch5-03](./ch5-limits/03-thermodynamic-limit.md) |
| **변분 상한** | $E[\psi_\alpha] \geq E_0$ 항상 성립 | [Ch6-01](./ch6-variational-numerical/01-variational-approximation.md) |
| **평균장 임계차원** | 요동이 평균장을 깨는 상부 임계차원 $d_c$ | [Ch6-02](./ch6-variational-numerical/02-mean-field.md) |
| **요동-소산** | $\chi \propto \langle\delta A^2\rangle$ — 선형응답 | [Ch6-03](./ch6-variational-numerical/03-linear-response.md) |
| **RG 흐름·고정점** | $\mu\,dg/d\mu = \beta(g)$, 고정점이 임계지수 결정 | [Ch7-02](./ch7-renormalization/02-renormalization-group.md) |
| **근사 붕괴 = 새 물리** | 섭동 발산 ↔ 상전이·구속·창발의 경계 | [Ch7-05](./ch7-renormalization/05-failure-as-physics.md) |

> 💡 **챕터별 문서·결과 수** (목표):
>
> | 챕터 | 문서 수 | $\square$ 유도 | 수치 실험 | 연습문제 |
> |------|---------|---------------|-----------|----------|
> | Ch1 왜 근사인가 | 4 | 18 | 6 | 12 |
> | Ch2 섭동론 | 5 | 52 | 13 | 15 |
> | Ch3 특이 섭동 | 4 | 49 | 8 | 12 |
> | Ch4 점근해석 | 4 | 27 | 8 | 12 |
> | Ch5 극한이라는 도구 | 4 | 42 | 12 | 12 |
> | Ch6 변분·수치 근사 | 5 | 39 | 7 | 15 |
> | Ch7 재규격화·종합 | 6 | 39 | 6 | 18 |
> | **합계** | **32** | **266** | **60** | **96** |
>
> 연습문제는 문서당 3개 (기초/심화/논문 비평, 모두 `<details>` 해설) 로 총 **96개**, 수치 실험은 문서당 1~4개 (`### 실험 N` 형식) 로 총 **60개** 입니다.

---

## 💻 실험 환경

모든 챕터의 검증은 아래 환경에서 재현 가능합니다 (GPU 불필요 — 순수 sympy/numpy/scipy 기반).

```bash
# requirements.txt
numpy==1.26.0
scipy==1.11.0
sympy==1.12
matplotlib==3.8.0
mpmath==1.3.0      # 고정밀 점근 평가
jupyter==1.0.0
```

```bash
# 환경 설치 (CPU only, 1분 내)
pip install numpy==1.26.0 scipy==1.11.0 sympy==1.12 matplotlib==3.8.0 \
            mpmath==1.3.0 jupyter==1.0.0

jupyter notebook
```

```python
# 대표 실험 ① — Duffing 섭동: 영년항 관찰 → 다중 스케일 회복 (Ch2-04, Ch2-05, Ch6-05)
import numpy as np
import sympy as sp
from scipy.integrate import solve_ivp
import matplotlib.pyplot as plt

# ── (a) sympy 로 차수별 섭동 방정식 자동 도출
t, eps = sp.symbols('t epsilon', positive=True)
x0, x1 = sp.Function('x0')(t), sp.Function('x1')(t)
x = x0 + eps*x1
expr = sp.diff(x, t, 2) + x + eps*x**3            # x'' + x + ε x³ = 0
order1 = sp.expand(expr).coeff(eps, 1)            # ε¹ 차수 방정식
print("ε¹:", order1)                              # 우변에 공명항 cos t 등장 → 영년항

# ── (b) 순진한 1차 섭동해 (영년항 포함)
def naive(t):
    return np.cos(t) + 0.1*(-3/8)*t*np.sin(t)     # ε=0.1, x1 ⊃ (3/8) t sin t

# ── (c) 수치 정적분 (참값)
eps_val = 0.1
def duffing(t, s):
    x, v = s
    return [v, -x - eps_val*x**3]
sol = solve_ivp(duffing, [0, 200], [1, 0], rtol=1e-10, atol=1e-12, max_step=0.05)

# ── (d) 비교: 장시간에서 순진한 해의 위상이 어긋남(영년항 발산)
tt = sol.t
plt.figure(figsize=(11, 5))
plt.plot(tt, sol.y[0],       label='수치해 (참값)', lw=1)
plt.plot(tt, naive(tt), '--', label='순진한 1차 섭동 (영년항 → 발산)', alpha=0.8)
plt.axvline(1/eps_val, color='r', ls=':', label='유효성 붕괴 t ~ 1/ε')
plt.xlabel('t'); plt.ylabel('x(t)'); plt.legend(); plt.grid(alpha=0.3)
plt.title('Duffing: 순진한 섭동의 영년항 발산 vs 수치 참값')
plt.show()

# ─────────────────────────────────────────────
# 대표 실험 ② — 점근급수 최적 절단 (Ch4-01)
#   발산 급수 Σ(-1)ⁿ n! εⁿ 의 부분합 오차가 "감소 → 최소 → 증가"
#   → 가장 작은 항(N* ~ 1/ε)에서 멈출 때 오차 ~ e^{-1/ε}
#
# 대표 실험 ③ — 경계층 정합 (Ch3-03)
#   εy'' + y' + y = 0 의 내부해·외부해·합성해를 수치해와 겹쳐 그림
#
# 대표 실험 ④ — WKB vs 수치 터널링 (Ch3-04)
#   1D 장벽의 투과율을 WKB 공식과 Schrödinger 수치해로 비교
#
# 대표 실험 ⑤ — 변분 상한 수렴 (Ch6-01)
#   시험함수 ψ(α) 로 ⟨H⟩(α) 최소화 → 바닥상태 에너지 상한, 항상 E ≥ E₀ 확인
```

---

## 🗺️ 추천 학습 경로

<details>
<summary><b>🟢 "근사의 직관을 빠르게 잡고 싶다" — 입문 투어 (1주, 약 10~12시간)</b></summary>

<br/>

```
Day 1  Ch1-01  정확한 답의 함정
       Ch1-02  작은 것을 버리는 기술
Day 2  Ch1-03  테일러 전개의 물리
       Ch1-04  좋은 근사 vs 나쁜 근사
Day 3  Ch2-01  정규 섭동
       Ch2-03  미분방정식 섭동 (Duffing)
Day 4  Ch2-04  영년항 문제
       Ch2-05  다중 스케일
Day 5  Ch4-01  점근급수란
       Ch4-03  스털링 근사
Day 6  Ch5-02  대응원리
       Ch5-03  열역학 극한
Day 7  Ch6-01  변분 근사
       Ch7-05  근사의 실패가 알려주는 것
```

</details>

<details>
<summary><b>🟡 "섭동·점근의 증명을 정복한다" — 이론 집중 (2주, 약 22~26시간)</b></summary>

<br/>

```
1주차 — 근사·섭동·특이섭동
  Day 1  Ch1 전체            무차원 소수 + 차수 세기 + 테일러
  Day 2  Ch2-01~03           정규 섭동 + 대수 + Duffing
  Day 3  Ch2-04~05           영년항 + 다중 스케일·Poincaré–Lindstedt
  Day 4  Ch3-01~02           특이 섭동 + 경계층
  Day 5  Ch3-03~04           정합 점근 + WKB
  Day 6  Ch4-01~02           점근급수 + 라플라스·최속강하
  Day 7  Ch4-03~04           스털링 + 스토크스·비섭동

2주차 — 극한·변분·재규격화
  Day 1  Ch5-01~02           극한 취하기 + 대응원리
  Day 2  Ch5-03~04           열역학 극한 + 특이 극한
  Day 3  Ch6-01~02           변분 + 평균장
  Day 4  Ch6-03~05           선형응답 + 수치 차수 + 수치 검증
  Day 5  Ch7-01~02           무한대 다루기 + 재규격화군
  Day 6  Ch7-03~04           EFT + 어떤 항을 버릴지
  Day 7  Ch7-05~06           근사의 실패 + 종합
```

</details>

<details>
<summary><b>🔴 "근사의 수학을 완전 정복한다" — 전체 정복 (7주, 약 35~45시간 + 실험 재현 12~15시간)</b></summary>

<br/>

```
1주차  Chapter 1 — 왜 근사인가
        → 무차원 소수 식별 절차 손 유도
        → 진자 주기 보정 1/16 θ₀² 손 계산
        → 점근급수가 "틀려도 유용"한 첫 예고 이해

2주차  Chapter 2 — 섭동론
        → sympy 로 Duffing 차수별 방정식 자동 도출
        → 영년항 ∝ t sin t 의 공명 기원 손 증명
        → 다중 스케일 가용성 조건 → ω₁ = 3/8 손 유도

3주차  Chapter 3 — 특이 섭동
        → εy''+y'+y=0 의 차수 붕괴 진단
        → 경계층 두께 dominant balance 손 결정
        → 내부/외부해 matching + WKB 연결 공식

4주차  Chapter 4 — 점근해석
        → 최적 절단 N* ~ 1/ε, 오차 e^{-1/ε} 직접 측정
        → 라플라스·안장점 손 유도
        → 스털링 급수 + 스토크스 현상

5주차  Chapter 5 — 극한이라는 도구
        → 대응원리의 정칙 vs 특이 극한 구분
        → 열역학 극한 요동 소멸 손 계산
        → 특이 극한 = 창발의 신호 분석

6주차  Chapter 6 — 변분·수치
        → Rayleigh–Ritz 상한 증명 + 손 최적화
        → 평균장 + 상부 임계차원 d_c
        → 섭동해 vs 수치해 수렴 반경 실측

7주차  Chapter 7 — 재규격화·종합
        → 차원 정규화·cutoff 직관
        → RG 베타함수·고정점 toy 모델 손 계산
        → EFT 자율성 + "근사 붕괴 = 새 물리" 종합
```

</details>

---

## 🔗 연관 레포지토리

| 레포 | 주요 내용 | 연관 챕터 |
|------|----------|-----------|
| [dimensional-scaling-distilled](https://github.com/iq-ai-lab) | 무차원화 · 차수 세기 · 스케일 | **Ch1 전체** (소수 식별), **Ch7-02·04** (RG·종합) — **필수 선행** |
| [variational-principles-distilled](https://github.com/iq-ai-lab) | 최소작용 · Rayleigh–Ritz | **Ch6-01** (변분 근사) — 선행 |
| [measurement-uncertainty-distilled](https://github.com/iq-ai-lab) | 오차 전파 · 불확정도 | **Ch1-04, Ch6-05** (오차의 차수) — 시너지 |
| [oscillations-waves-distilled](https://github.com/iq-ai-lab) | 약한 비선형 진동 · 공명 | **Ch2-04·05** (영년항·다중 스케일) — 창발 (L1) |
| [chaos-distilled](https://github.com/iq-ai-lab) | KAM · 공명 중첩 | **Ch2-05** (느린/빠른 시간) — 창발 (L1) |
| [statistical-mechanics-distilled](https://github.com/iq-ai-lab) | 스털링 · 평균장 | **Ch4-03, Ch6-02·03** (열역학 극한) — 창발 (L2) |
| [phase-transitions-distilled](https://github.com/iq-ai-lab) | 재규격화군 · 임계지수 | **Ch5-04, Ch7-02** (특이극한·RG) — 창발 (L2) |
| [quantum-mechanics-distilled](https://github.com/iq-ai-lab) | WKB · 변분 · 섭동 | **Ch3-04, Ch6-01** (반고전·에너지 보정) — 창발 (L3) |
| [quantum-field-theory-distilled](https://github.com/iq-ai-lab) | 재규격화 · 차원 정규화 | **Ch7-01~03** (무한대·RG·EFT) — 창발 (L3) |
| [emergence-distilled](https://github.com/iq-ai-lab) | 유효이론 · 윌슨 RG | **Ch7-03·05·06** (자율성·종합) — 창발 (L6) |

> 💡 이 레포는 **"무엇을 버릴지 통제하는 것이 곧 이해이고, 근사가 깨지는 곳에 새 물리가 있다"** 에 집중합니다. L0 의 **dimensional-scaling**(소수·스케일)과 **variational-principles**(변분 토대)를 먼저 익히면 Chapter 1(소수 식별)·Chapter 6(변분)이 자연스럽습니다. 그리고 이 레포에서 만난 영년항·재규격화군·창발은 위 레이어(**L1 chaos · L2 phase-transitions · L3 QFT · L6 emergence**)에서 *다시, 더 깊게* 쓰입니다.

---

## 📖 Reference

### 🏛️ 섭동·점근의 고전
- **Advanced Mathematical Methods for Scientists and Engineers** (Bender & Orszag, 1978) — 섭동·점근·경계층의 전설적 교본, *이 레포의 영혼*
- **Perturbation Methods** (Ali Nayfeh, 1973) — 다중 스케일·섭동론의 표준
- **Introduction to Perturbation Techniques** (Ali Nayfeh, 1981)
- **Asymptotic Expansions** (Erdélyi, 1956) — 점근급수의 고전
- **Asymptotic Methods in Analysis** (de Bruijn, 1958)

### 📐 스케일링·재규격화
- **Scaling, Self-similarity, and Intermediate Asymptotics** (Barenblatt, 1996) — 스케일링·재규격화의 다리 (→ L0 scaling 공유)
- **Lectures on Phase Transitions and the Renormalization Group** (Goldenfeld, 1992) — RG 의 직관 (→ L2 심화)
- **The Renormalization Group and Critical Phenomena** (Wilson, 1983 Nobel lecture)

### 🧮 점근·특수함수·수치
- **Applied Asymptotic Analysis** (Peter Miller, 2006)
- **Asymptotic Analysis of Differential Equations** (White, 2010)
- **Numerical Recipes** (Press et al., 2007) — 수치근사의 차수·안정성

### ✏️ 근사·추정의 기술
- **Street-Fighting Mathematics** (Sanjoy Mahajan, 2010) — 근사·추정 사고의 교본
- **The Art of Insight in Science and Engineering** (Mahajan, 2014)
- **Mathematical Methods for Physicists** (Arfken, Weber, Harris, 2012)

### 🔬 물리적 응용
- **Classical Mechanics** (Goldstein, 2002) — 비등시 진자·섭동
- **Modern Quantum Mechanics** (Sakurai, 2017) — WKB·변분·섭동
- **Statistical Mechanics** (Pathria & Beale, 2011) — 스털링·평균장·열역학 극한

---

<div align="center">

**⚛️ The Knowledge Tetrad**

*Physis 의 모든 문서는 지식이 제 자리를 얻는 네 가지 방식으로 검증된다 —*

**🧩 Derive** (제1원리에서 유도되는가) · **🔬 Boundary** (경계에서 살아남는가) · **🪜 Emergence** (위 레이어에서 창발하는가) · **📐 Falsify** (반증 가능한 예측을 내놓는가)

<br/>

**⭐️ 도움이 되셨다면 Star 를 눌러주세요!**

Made with ⚛️ by [IQ AI Lab](https://github.com/iq-ai-lab) · **Physis** Layer 0

<br/>

***Derive, don't accept. From the fewest principles, the widest world.***

<br/>

*"$\sin\theta\approx\theta$ 를 넣는 것과 — 무차원 소수 $\theta_0$ 를 식별해 주기 보정 $\tfrac1{16}\theta_0^2$ 를 손으로 유도하고 · Duffing 의 영년항 $\tfrac38\epsilon t\sin t$ 가 공명의 결과임을 sympy 로 도출하며 · 다중 스케일로 $\omega_1=\tfrac38$ 을 가용성 조건에서 끌어내고 · 발산하는 점근급수의 최적 절단 $N^\*\sim1/\epsilon$ 에서 오차가 $e^{-1/\epsilon}$ 로 최소임을 측정하며 · 특이 극한의 비매끄러움이 상전이·창발의 신호임을 RG 로 환원하는 것 — 이 모든 '왜' 와 '언제' 를 직접 유도할 수 있는 것은 다르다."*

</div>

# ⚛️ 좋은 근사 vs 나쁜 근사

*"수렴이 미덕이라는 믿음을 버려라 — 발산하는 점근급수가 수렴급수보다 더 정확할 수 있고, 더 많은 항을 더하는 것이 근사를 *망칠* 수 있다."*

---

## 🎯 핵심 질문

급수를 더 길게 계산하면 답이 더 정확해진다 — 이것은 미적분학이 가르친 깊은 직관이다. 수렴급수에서는 참이다. 그러나 물리에서 실제로 만나는 급수의 대부분은 **수렴하지 않는다.** 그리고 놀랍게도, 발산하는 그 급수가 종종 *유용하다.* 더 충격적으로, 그런 급수에서는 **항을 더 더하면 어느 순간부터 답이 나빠진다.**

이 문서의 핵심 질문은 이것이다.

> **"좋은 근사(수렴)"와 "나쁜 근사(발산)"는 무엇으로 구별되는가? 발산하는 점근급수가 *왜* 그럼에도 유용한가? 오차는 어떻게 추정하며 — $|f - S_N| \sim |a_{N+1}|$ — 더 많은 항이 *왜* 항상 더 정확하지 않은가?**

핵심 답: 수렴은 **고정된 $\varepsilon$ 에서 $N\to\infty$** 의 성질이고, 점근성은 **고정된 $N$ 에서 $\varepsilon\to0$** 의 성질이다 — 둘은 다른 극한이다. 점근급수는 수렴 반경 0이지만, 작은 $\varepsilon$ 에서 처음 몇 항이 함수를 극히 잘 근사한다. 오차는 보통 **첫 번째 버린 항의 크기** $|a_{N+1}\varepsilon^{N+1}|$ 로 추정되며, 이 항이 $N$ 에 따라 먼저 줄다가 다시 커지므로 **최적 절단 $N^*$** 에서 오차가 최소가 된다. 더 더하면 나빠진다. $\square$

---

## 🌍 어디서 나타나나

점근급수는 물리의 핵심 계산 거의 어디에나 있다 — 그리고 거의 모두 발산한다.

- **양자전기역학(QED).** 미세구조상수 $\alpha \approx 1/137$ 의 멱급수. 인류가 계산한 가장 정밀한 예측(전자 자기 모멘트, 12자리 일치)이 **발산하는** 급수의 처음 몇 항이다. Dyson(1952)은 이 급수가 수렴할 수 없음을 물리적으로 논증했다.
- **스털링 급수.** $\ln n! = n\ln n - n + \tfrac12\ln(2\pi n) + \tfrac{1}{12n} - \tfrac{1}{360n^3} + \cdots$ — 보정항은 발산하지만 처음 몇 항이 극도로 정확하다(Ch4-03).
- **반고전 WKB.** $\hbar$ 의 멱급수. 점근적이며, 터널링 $e^{-1/\hbar}$ 은 모든 차수에 안 보인다.
- **유체의 경계층 전개.** $1/\sqrt{Re}$ 의 점근급수.
- **특수함수의 큰 인수 전개.** 베셀·에어리 함수의 큰 $x$ 점근식 — 모두 발산.
- **열린 양자계의 섭동.** 비조화 진동자 $V = \tfrac12 x^2 + g x^4$ 의 에너지 급수 계수가 $\sim n!$ 으로 발산(Bender–Wu, 1969).

패턴: **"정확히 풀리는 단순 경우 + 소수의 멱급수 보정" 구조의 거의 모든 물리 계산이 점근급수**를 낳는다. 수렴급수는 오히려 예외다 — 앞 문서의 "닫힌 해는 예외"가 급수 차원에서 반복된다.

---

## 🔍 직관의 함정

**함정 1 — "더 많은 항 = 더 정확."**

점근급수에서 거짓이다. $\sum (-1)^n n!\,\varepsilon^n$ 같은 급수에서 $n$ 번째 항 $|n!\,\varepsilon^n|$ 은 $n$ 이 작을 땐 줄어들지만, $n \sim 1/\varepsilon$ 을 넘으면 $n!$ 의 폭발이 $\varepsilon^n$ 의 감소를 이겨 다시 커진다. **가장 작은 항에서 멈춰야 최적**이고, 더 더하면 오차가 *증가*한다. 미적분학의 직관과 정반대다.

**함정 2 — "발산하면 쓸모없다."**

발산급수도 작은 $\varepsilon$ 에서 처음 몇 항이 함수를 극히 잘 근사한다. QED의 12자리 정밀도가 그 증거다 — **인류 역사상 가장 정확한 예측이 발산급수에서 나왔다.** 수렴은 충분조건도 필요조건도 아니다, 유용성에 대해서는.

**함정 3 — "수렴하면 좋은 근사다."**

수렴급수도 *실용적으로* 나쁠 수 있다. 어떤 수렴급수는 한 자리 정확도를 얻는 데 $10^6$ 항이 필요하다(예: $\pi$ 의 Leibniz 급수). 반면 점근급수는 3~4항으로 $10^{-6}$ 정확도를 줄 수 있다. **"수렴 ≠ 실용적, 발산 ≠ 무용."** 좋고 나쁨의 기준은 수렴 여부가 아니라 *주어진 정밀도에 도달하는 효율과 그 경계의 통제 가능성*이다.

---

## ⚙️ 제1원리 유도

수렴급수와 점근급수의 차이를 정확히 정의하고, 최적 절단과 오차 추정을 끝까지 유도하자. 정전(正典) 예제로 **지수적분** $E(\varepsilon)$ 을 쓴다.

**1단계 — 모델 적분과 소수.** 소수 $\varepsilon > 0$ 에 대해
$$
f(\varepsilon) = \int_0^\infty \frac{e^{-t}}{1 + \varepsilon t}\,dt.
$$
소수는 $\varepsilon \ll 1$ 이다.

**2단계 — 형식적 멱급수.** $\tfrac{1}{1+\varepsilon t} = \sum_{n=0}^\infty (-1)^n (\varepsilon t)^n$ 을 대입하고 항별 적분($\int_0^\infty t^n e^{-t}dt = n!$):
$$
f(\varepsilon) \sim \sum_{n=0}^\infty (-1)^n n!\,\varepsilon^n.
$$
**계수가 $n!$ 으로 자란다.** 비율 판정: $\left|\tfrac{a_{n+1}\varepsilon^{n+1}}{a_n\varepsilon^n}\right| = (n+1)\varepsilon \to \infty$. **수렴 반경 0.** 어떤 $\varepsilon\neq0$ 에서도 발산한다 — 1단계의 항별 적분이 적분과 합의 순서를 부당하게 바꾼 결과다.

**3단계 — 그런데 왜 유용한가: 점근성의 정의.** 부분합 $S_N(\varepsilon) = \sum_{n=0}^N (-1)^n n!\,\varepsilon^n$ 의 오차를 정확히 계산하자. 적분 잉여(remainder)는
$$
f(\varepsilon) - S_N(\varepsilon) = (-1)^{N+1}(N+1)!\,\varepsilon^{N+1}\int_0^\infty \frac{t^{N+1}e^{-t}}{1+\varepsilon t}dt \;\Big/\;(N+1)!,
$$
더 간단히 적분 표현으로 잉여를 직접 평가하면 그 크기는
$$
\boxed{\;|f(\varepsilon) - S_N(\varepsilon)| \le (N+1)!\,\varepsilon^{N+1} = |a_{N+1}\varepsilon^{N+1}|.\;}
$$
**오차가 첫 번째 버린 항의 크기로 묶인다** — 이것이 (교대급수에서 특히) 점근급수의 핵심 성질이다. Poincaré의 점근급수 정의가 바로 이것: 고정된 $N$ 에서
$$
f(\varepsilon) - S_N(\varepsilon) = o(\varepsilon^N) \quad (\varepsilon\to0).
$$
즉 **$\varepsilon\to0$ 극한에서 부분합이 함수를 임의로 잘 근사한다 — $N$ 을 고정한 채로.** 수렴($N\to\infty$, $\varepsilon$ 고정)과는 다른 극한이다.

**4단계 — 최적 절단.** 오차 $\approx (N+1)!\,\varepsilon^{N+1}$ 을 $N$ 의 함수로 보면, $N$ 에 대한 미분(또는 인접 항 비교)으로 최소를 찾는다. 항 $|a_N\varepsilon^N| = N!\,\varepsilon^N$ 이 최소가 되는 $N$ 은 인접 항 비 $(N+1)\varepsilon = 1$, 즉
$$
\boxed{\;N^* \approx \frac{1}{\varepsilon}.\;}
$$
이 지점에서 스털링 근사 $N^*! \sim \sqrt{2\pi N^*}(N^*/e)^{N^*}$ 를 쓰면 최소 오차는
$$
|a_{N^*}\varepsilon^{N^*}| \sim \sqrt{2\pi/\varepsilon}\;e^{-1/\varepsilon}.
$$
**최적 절단 오차가 지수적으로 작다 — $e^{-1/\varepsilon}$.** 이것은 우연이 아니다: $e^{-1/\varepsilon}$ 는 앞 문서의 *비섭동 항* — 모든 멱급수 차수에 보이지 않던 바로 그것 — 의 크기다. **점근급수가 도달할 수 있는 최선의 정밀도가, 정확히 급수가 놓치는 비섭동 효과의 크기와 같다.** $\square$

**좋은 vs 나쁜의 정의.** 이제 명확하다. *나쁜* 근사는 (a) 소수가 1에 가깝거나, (b) 최적 절단을 지나 항을 더 더하거나, (c) 적용역을 벗어나 외삽하는 것이다. *좋은* 근사는 소수 $\varepsilon\ll1$ 에서 $N^*\sim1/\varepsilon$ 항까지만 유지해 오차 $\sim e^{-1/\varepsilon}$ 를 얻고, 그 경계를 명시하는 것이다.

---

## 🧪 실험·관측 증거

발산급수의 부분합 오차가 "감소 → 최소($N^*\sim1/\varepsilon$) → 증가"하는 U자 곡선을 그리는지, 그리고 최소 오차가 $\sim e^{-1/\varepsilon}$ 인지 수치로 확인하자.

### 실험 1 — 최적 절단: 오차의 U자 곡선과 $N^*\sim1/\varepsilon$

```python
import numpy as np
from scipy.integrate import quad
from math import factorial
import matplotlib.pyplot as plt

def f_exact(eps):
    # 참값: ∫_0^∞ e^{-t}/(1+ε t) dt  (고정밀 수치적분)
    val, _ = quad(lambda t: np.exp(-t)/(1+eps*t), 0, np.inf, limit=400)
    return val

def partial_sum(eps, N):
    return sum((-1)**n * factorial(n) * eps**n for n in range(N+1))

for eps in [0.1, 0.05, 0.02]:
    fx = f_exact(eps)
    Ns = range(0, int(3/eps)+5)
    errs = [abs(partial_sum(eps, N) - fx) for N in Ns]
    Nstar = int(np.argmin(errs))
    print(f"ε={eps:.2f}:  예측 N*≈1/ε={1/eps:.0f},  측정 N*={Nstar},  "
          f"최소오차={min(errs):.2e},  e^(-1/ε)={np.exp(-1/eps):.2e}")

# 시각화: ε=0.1 의 오차 곡선 (U자형)
eps = 0.1; fx = f_exact(eps)
Ns = np.arange(0, 40)
errs = np.array([abs(partial_sum(eps, N) - fx) for N in Ns])
plt.figure(figsize=(9,5))
plt.semilogy(Ns, errs, 'o-', label='부분합 오차 |f − S_N|')
plt.axvline(1/eps, color='r', ls='--', label=f'N* ≈ 1/ε = {1/eps:.0f}')
plt.axhline(np.exp(-1/eps), color='g', ls=':', label=f'e^(−1/ε) = {np.exp(-1/eps):.1e}')
plt.xlabel('절단 차수 N'); plt.ylabel('절대 오차 (log)')
plt.title('발산 점근급수: 더 많은 항 ≠ 더 정확 (최적 절단 N*~1/ε)')
plt.legend(); plt.grid(alpha=0.3); plt.show()
```

기대 결과: 측정된 $N^*$ 가 $1/\varepsilon$ 과 일치하고, 최소 오차가 $e^{-1/\varepsilon}$ 와 같은 차수다. 오차 곡선은 명확한 **U자형** — 처음엔 항을 더할수록 좋아지다가, $N^*$ 를 지나면 $n!$ 의 발산이 이겨 다시 나빠진다. "더 많은 항 = 더 정확"이라는 직관이 시각적으로 반증된다.

### 실험 2 — 좋은 근사 vs 나쁜 근사: 오차 추정 $|f-S_N|\sim|a_{N+1}|$ 검증

```python
import numpy as np
from scipy.integrate import quad
from math import factorial

def f_exact(eps):
    val, _ = quad(lambda t: np.exp(-t)/(1+eps*t), 0, np.inf, limit=400)
    return val

def partial_sum(eps, N):
    return sum((-1)**n * factorial(n) * eps**n for n in range(N+1))

eps = 0.05
fx = f_exact(eps)
print(f"{'N':>3} {'실제 오차':>14} {'첫 버린 항 |a_(N+1)|':>22} {'비율':>8}")
for N in range(0, 18):
    actual = abs(partial_sum(eps, N) - fx)
    first_dropped = factorial(N+1) * eps**(N+1)
    ratio = actual / first_dropped if first_dropped > 0 else 0
    print(f"{N:>3} {actual:14.3e} {first_dropped:22.3e} {ratio:8.3f}")

print("\n해석: 실제 오차 ≈ 첫 번째 버린 항 (비율 ~1). 교대 점근급수의 핵심—")
print("오차는 첫 버린 항으로 추정된다: |f − S_N| ~ |a_(N+1) ε^(N+1)|.")
```

이 실험은 오차 추정 공식 $|f-S_N| \sim |a_{N+1}\varepsilon^{N+1}|$ 이 교대 점근급수에서 정확히 작동함을 보인다 — 비율이 1 근처에 머문다. 이것이 점근급수를 "통제 가능"하게 만드는 실용적 무기다: 다음 항만 보면 오차를 알 수 있다.

이 현상은 물리 실험에서 확증된다. QED의 전자 비정상 자기능률 $a_e = (g-2)/2$ 는 $\alpha/\pi$ 의 발산 급수의 처음 5항으로 계산되어, 실험과 12자리 일치한다 — 발산급수가 인류 최고 정밀 예측을 낳은 living proof다.

---

## 🔬 경계

점근급수의 **붕괴 모드**는 그 본성에 내장되어 있다.

**붕괴 모드 — 최적 절단을 지나면 발산.** 점근급수에는 도달 불가능한 정밀도의 벽이 있다. $N > N^* \approx 1/\varepsilon$ 에서 항을 더 더하면 부분합 오차가 *증가*하기 시작한다. 최선의 정밀도는 $\sim e^{-1/\varepsilon}$ 에서 멈추며, **어떤 유한 차수로도 그보다 정확해질 수 없다.** 이 벽 너머의 정밀도는 멱급수가 원리적으로 줄 수 없다.

그리고 그 벽의 높이 $e^{-1/\varepsilon}$ 가 곧 **비섭동 효과의 크기**다. 이것이 가장 깊은 경계다:
$$
\underbrace{e^{-1/\varepsilon}}_{\text{점근급수 최소 오차}} \;=\; \underbrace{e^{-1/\varepsilon}}_{\text{급수가 놓치는 비섭동 물리}}.
$$
점근급수가 도달 못 하는 정밀도의 영역에, *정확히* 그 급수가 놓치는 물리(터널링·인스탄톤·스토크스 현상)가 산다. **근사의 정밀도 한계와 새 물리의 등장이 같은 스케일에서 만난다** — 이것이 이 레포 전체의 중심 명제("근사가 깨지는 곳에 새 물리가 있다")의 가장 정량적 형태다.

진단 기준: **계수가 $n!$ 처럼 자라면 발산을 예상하고, 최적 절단 $N^*\sim1/\varepsilon$ 에서 멈추며, $e^{-1/\varepsilon}$ 크기의 비섭동 효과를 별도로 찾아라.**

---

## 🧬 횡단 원리

"수렴 ≠ 유용, 발산 ≠ 무용"은 Physis 전체에서 반복된다.

- **점근해석 전체(L0, Ch4).** 이 문서는 Chapter 4(점근급수·라플라스법·스털링·스토크스)의 예고편이다. 최적 절단·오차 추정·비섭동 항이 거기서 본격 전개된다.
- **섭동 급수의 발산(L3).** QED·QCD의 파인만 급수는 발산하는 점근급수다. Borel 재합(resummation)과 resurgence 이론이 발산급수에서 비섭동 정보를 복원한다 — 현재진행형 수학.
- **재규격화(L2/L3).** 발산을 다루는 또 다른 방식이 재규격화다. 점근급수의 항별 발산과 적분의 자외선 발산은 다른 현상이지만, "발산을 통제 가능한 정보로 바꾼다"는 철학을 공유한다.
- **측정 오차(L0).** measurement-uncertainty-distilled의 오차 추정과 점근급수의 오차 추정 $|a_{N+1}|$ 은 같은 언어 — "다음 무시한 항이 오차를 준다" — 를 쓴다.

관통 원리: **발산은 결함이 아니라 정보다.** 어디서 어떻게 발산하는지(최적 절단의 위치, $e^{-1/\varepsilon}$ 의 크기)가 비섭동 물리의 존재와 크기를 알려준다.

---

## 🪜 창발

점근급수의 발산과 그 정밀도 한계에서 새 물리가 창발한다.

- **인스탄톤과 터널링(L3).** 점근급수의 최소 오차 $e^{-1/\varepsilon}$ 가 곧 양자 터널링 진폭·인스탄톤 기여의 크기다. 급수가 발산하는 *방식*(계수의 $n!$ 성장률)이 비섭동 효과의 작용 $S$ 를 코드화한다(Bender–Wu, large-order behavior).
- **스토크스 현상(L0/L4).** 점근전개가 복소평면의 영역 경계(Stokes line)를 넘으면 지수적으로 작은 항이 불연속적으로 켜진다 — 비섭동 항의 창발. 이는 Ch4-04의 주제이며, 광학·파동의 회절 패턴에서 관측된다.
- **상전이의 본질적 특이성(L2).** 자유에너지를 결합상수로 전개한 급수의 수렴 반경 0은, 상전이점이 본질적 특이점(essential singularity)임을 반영한다 — 매끄러운 섭동으로 도달 불가능한 새로운 상의 신호.

요약: 점근급수가 *놓치는* 것 — $e^{-1/\varepsilon}$ 크기의 비섭동 물리 — 이 터널링·인스탄톤·상전이로 창발한다. 급수의 발산률이 그 창발의 크기를 정량적으로 예언한다.

---

## 📐 예측·반증

**예측 1.** 계수가 $a_n \sim n!$ 인 점근급수의 부분합 오차는 $N^* \approx 1/\varepsilon$ 에서 최소이며, 최소 오차는 $\sim e^{-1/\varepsilon}$. **반증 조건:** 측정된 최적 절단이 $1/\varepsilon$ 에서 유의하게 벗어나거나, 최소 오차가 멱급수적($\varepsilon^k$)이면 이 급수는 $n!$-발산형이 아니다.

**예측 2.** 교대 점근급수의 오차는 첫 번째 버린 항으로 추정된다: $|f - S_N| \le |a_{N+1}\varepsilon^{N+1}|$. **반증 조건:** 실제 오차가 첫 버린 항보다 체계적으로 크면, 급수가 교대가 아니거나(같은 부호 항은 더 약한 추정), 다른 점근 성질을 가진다.

**예측 3.** 점근급수가 도달 가능한 최선 정밀도는 비섭동 효과 $e^{-S/\varepsilon}$ 의 크기로 한정된다. **반증 조건(원리적):** 만약 어떤 계산이 멱급수만으로 $e^{-S/\varepsilon}$ 보다 정밀한 답을 얻는다면, 그 급수는 사실 수렴급수이거나 비섭동 정보가 이미 포함된 것이다.

**적용역.** 이 모든 예측은 $\varepsilon\ll1$ 에서, $N\lesssim N^*$ 차수까지 유지할 때 유효하다. 적용역을 넘은 외삽($N\gg N^*$ 또는 $\varepsilon\gtrsim1$)은 정의상 나쁜 근사다.

---

## 🤔 다음 질문

우리는 좋은 근사와 나쁜 근사의 정량적 기준 — 수렴 vs 점근, 최적 절단, 오차 추정 — 을 세웠고, 점근급수의 최소 오차 $e^{-1/\varepsilon}$ 가 비섭동 물리의 크기와 같음을 보았다. 이것으로 Chapter 1 "왜 근사인가"가 닫힌다. 우리는 이제 안다: 닫힌 해는 예외이고(01), 무차원 소수로 차수를 세며(02), 테일러로 국소 선형화하고(03), 수렴이 아닌 점근성으로 근사를 통제한다(04).

> **그렇다면 이 모든 직관을 *정준 엔진*으로 만들면 어떻게 되는가? 해를 소수 $\varepsilon$ 의 멱급수로 전개하고 항별로 푸는 — 정규 섭동의 골격은?**

다음 챕터의 첫 문서 **[정규 섭동](../ch2-perturbation/01-regular-perturbation.md)** 에서, $x(\varepsilon) = \sum_n \varepsilon^n x_n$ 을 대입하고 차수별로 분리해 $\mathcal{L}x_n = F_n(x_0,\dots,x_{n-1})$ 의 선형 사슬을 푸는 모든 섭동의 기본형을 세운다. 그리고 그 섭동이 *깨지는* 곳 — 영년항·특이극한 — 에서 이 챕터가 예고한 새 물리가 본격적으로 모습을 드러낸다.

---

🧩 **Principle** — 수렴($N\to\infty$, $\varepsilon$ 고정)과 점근성($\varepsilon\to0$, $N$ 고정)은 다른 극한이다. 점근급수는 수렴 반경 0이어도 유용하며, 오차는 첫 버린 항 $|a_{N+1}\varepsilon^{N+1}|$ 로 추정된다. 최적 절단 $N^*\sim1/\varepsilon$ 에서 오차가 최소($\sim e^{-1/\varepsilon}$)이고, 더 더하면 나빠진다.

🔬 **Boundary** — $N>N^*$ 에서 부분합이 발산한다. 멱급수가 도달 가능한 최선 정밀도 $e^{-1/\varepsilon}$ 는 정확히 급수가 놓치는 비섭동 효과의 크기 — 근사의 정밀도 벽과 새 물리의 등장이 같은 스케일에서 만난다.

🪜 **Emergence** — 점근급수의 최소 오차 $e^{-1/\varepsilon}$ 에서 창발한다: 양자 터널링·인스탄톤(large-order behavior가 비섭동 작용을 코드화, L3), 스토크스 현상(L4), 상전이의 본질적 특이성(L2).

---

## 🤔 연습문제

### 문제 1 (기초)

급수 $\sum_{n=0}^\infty (-1)^n n!\,\varepsilon^n$ 이 모든 $\varepsilon\neq0$ 에서 발산함을 비율 판정으로 보이고, 그럼에도 $\varepsilon=0.1$ 에서 부분합 $S_2$ 가 참값을 잘 근사하는 이유를 점근성의 정의로 설명하라.

<details><summary>해설</summary>

**발산 증명.** 인접 항 비:
$$
\left|\frac{a_{n+1}\varepsilon^{n+1}}{a_n\varepsilon^n}\right| = \frac{(n+1)!}{n!}|\varepsilon| = (n+1)|\varepsilon| \xrightarrow{n\to\infty} \infty.
$$
비율이 1을 넘어 무한대로 가므로, 어떤 고정된 $\varepsilon\neq0$ 에서도 항이 결국 커져 급수는 발산한다. 수렴 반경은 0이다.

**그럼에도 좋은 근사인 이유.** 점근성은 $N$ 을 고정하고 $\varepsilon\to0$ 을 보는 다른 극한이다. $\varepsilon=0.1$ 에서:
- $S_0 = 1$, $S_1 = 1 - 0.1 = 0.9$, $S_2 = 1 - 0.1 + 2(0.01) = 0.92$.
- 첫 버린 항 $|a_3\varepsilon^3| = 6\times10^{-3}$ — 오차 추정.
- 참값(수치적분) $\approx 0.9156$. 실제 오차 $|S_2 - f| \approx 0.004$, 첫 버린 항 $6\times10^{-3}$ 으로 잘 묶인다.

**핵심:** 작은 $\varepsilon$ 에서 처음 몇 항이 빠르게 줄어드는 동안($N < N^*\approx1/\varepsilon=10$) 급수는 함수를 훌륭히 근사한다. 발산은 $N$ 이 $N^*$ 를 넘어서야 문제가 된다. 수렴 여부와 처음 몇 항의 유용성은 별개다. $\square$

</details>

### 문제 2 (심화)

점근급수 $\sum a_n\varepsilon^n$ 의 최적 절단이 인접 항 비 $|a_{n+1}\varepsilon^{n+1}/a_n\varepsilon^n| = 1$ 인 곳에서 일어남을 논하고, $a_n = n!$ 인 경우 $N^*\approx1/\varepsilon$ 과 최소 오차 $\sim e^{-1/\varepsilon}$ 를 스털링 근사로 유도하라.

<details><summary>해설</summary>

**최적 절단의 위치.** 부분합 오차는 첫 버린 항 $|a_{N+1}\varepsilon^{N+1}|$ 로 추정된다. 이 추정 오차를 최소화하려면, 급수 항 $|a_n\varepsilon^n|$ 이 가장 작아지는 $n$ 에서 멈춰야 한다. 항이 감소하다 증가로 바뀌는 전환점은 인접 항 비가 1이 되는 곳:
$$
\left|\frac{a_{n+1}\varepsilon^{n+1}}{a_n\varepsilon^n}\right| = 1.
$$

**$a_n = n!$ 의 경우.** 비 $= (n+1)\varepsilon = 1 \Rightarrow N^* = \tfrac{1}{\varepsilon} - 1 \approx \tfrac{1}{\varepsilon}$.

**최소 오차.** 최소항 크기 $|a_{N^*}\varepsilon^{N^*}| = N^*!\,\varepsilon^{N^*}$. 스털링 $N^*! \approx \sqrt{2\pi N^*}\,(N^*/e)^{N^*}$ 와 $N^*=1/\varepsilon$ 대입:
$$
N^*!\,\varepsilon^{N^*} \approx \sqrt{2\pi/\varepsilon}\left(\frac{1/\varepsilon}{e}\right)^{1/\varepsilon}\varepsilon^{1/\varepsilon} = \sqrt{\frac{2\pi}{\varepsilon}}\left(\frac{1}{e}\right)^{1/\varepsilon} = \sqrt{\frac{2\pi}{\varepsilon}}\,e^{-1/\varepsilon}.
$$
지수 인자가 지배하므로 최소 오차 $\sim e^{-1/\varepsilon}$. **이것이 멱급수가 도달 가능한 정밀도의 벽이며, 비섭동 효과의 크기와 같다.** 계수의 성장률($n!$)이 비섭동 작용($S=1$, 즉 $e^{-S/\varepsilon}$)을 결정한다 — large-order behavior가 비섭동 물리를 코드화한다는 Bender–Wu 통찰의 가장 단순한 형태다. $\square$

</details>

### 문제 3 (논문 비평)

Dyson(1952)은 QED 섭동급수가 수렴할 수 없음을 물리적으로 논증했다: $\alpha\to-\alpha$ (같은 전하끼리 인력)면 진공이 불안정해져 이론이 붕괴하므로, $\alpha=0$ 은 본질적 특이점이고 급수는 수렴 반경 0이다. 그럼에도 QED는 인류 최고 정밀 예측을 준다. 이 역설을 "좋은 근사 vs 나쁜 근사"의 틀로 비평하고, 발산급수에서 비섭동 정보를 복원하려는 현대적 시도(Borel 재합·resurgence)의 의의와 한계를 논하라.

<details><summary>해설</summary>

**Dyson 논증의 해부.** $\alpha<0$ 에서 같은 부호 전하가 인력이 되면 진공에서 전자-양전자 쌍이 무한히 생성되어 에너지가 아래로 무한 발산 — 이론이 비물리적이 된다. 따라서 $\alpha=0$ 근방에서 $\alpha<0$ 쪽은 해석적이지 않고, $\alpha=0$ 은 본질적 특이점. 멱급수의 수렴 반경은 가장 가까운 특이점까지의 거리이므로 0이다. **이는 본문의 "계수가 $n!$ 으로 자란다"의 물리적 기원** — QED 계수도 실제로 $\sim n!$ 으로 자란다.

**역설의 해소.** 수렴 반경 0이어도 $\alpha\approx1/137$ 은 매우 작은 소수다. 최적 절단 $N^*\sim137$ 차까지는 점근급수가 함수를 극히 잘 근사하며($e^{-137}$ 의 환상적 정밀도), 실제 계산은 5차 정도에서 멈춘다 — $N^*$ 보다 훨씬 전. 즉 **QED는 "좋은 근사"의 교과서적 사례**: 소수가 작고, 최적 절단 한참 이전에서 멈추며, 적용역이 명확하다.

**Borel 재합·resurgence.** 발산급수 $\sum a_n\varepsilon^n$ 의 Borel 변환 $\sum \tfrac{a_n}{n!}z^n$ 은 수렴 반경이 되살아날 수 있다. 이를 적분 재합하면 원함수를 복원하되, **Borel 평면의 특이점(인스탄톤에 대응)이 비섭동 항 $e^{-S/\varepsilon}$ 를 드러낸다.** Resurgence 이론(Écalle)은 섭동급수의 발산 구조와 비섭동 부문이 서로를 결정함(trans-series)을 보인다.

**의의와 한계.** *의의:* 발산을 결함이 아니라 비섭동 물리의 신호로 재해석 — 본문 🪜 창발의 엄밀화. *한계:* (i) Borel 합산가능성이 모든 이론에서 보장되지 않음(QCD의 renormalon은 실축 특이점을 낳아 모호성 발생), (ii) trans-series의 완전한 수학적 정당화는 여전히 진행 중(README의 "🟡 진행 중인 영역"). 

**비평적 결론:** Dyson 역설은 "발산 = 무용"이라는 함정을 가장 극적으로 반박한다. 좋은 근사의 본질은 수렴이 아니라 *통제* — 소수의 크기, 절단 위치, 적용역, 그리고 급수가 놓치는 비섭동 물리의 크기까지 아는 것이다. Resurgence는 그 마지막 조각(비섭동 부문)을 섭동 부문에서 읽어내려는 시도이며, "근사가 깨지는 곳에 새 물리가 있다"를 가장 정교하게 형식화한다. $\square$

</details>

---
<div align="center">

[◀ 이전: 테일러 전개의 물리](./03-taylor-expansion.md) · [📚 README](../README.md) · [다음: 정규 섭동 ▶](../ch2-perturbation/01-regular-perturbation.md)

</div>

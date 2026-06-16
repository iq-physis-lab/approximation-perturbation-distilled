# ⚛️ 무한대를 다루기

*적분이 발산할 때 — cutoff $\Lambda$ 와 차원 정규화 $d=4-\varepsilon$ 로 무한대를 통제하고, 물리량을 유한하게 재정의한다.*

---

## 🎯 핵심 질문

이론이 **발산하는 답** 을 내놓을 때 우리는 무엇을 해야 하는가? 1차 양자 보정을 계산하면 흔히

$$I = \int^{\infty} \frac{d^4k}{(2\pi)^4}\,\frac{1}{k^2 + m^2} \;\sim\; \int^\Lambda k^3\,dk \cdot \frac{1}{k^2} \;\sim\; \Lambda^2 \to \infty$$

같은 적분을 만난다. 적분이 자외선(UV, $k\to\infty$)에서 발산한다. 순진한 반응은 "이론이 틀렸다" 이지만, 사실은 다르다. **우리가 던진 질문이 틀렸다.** 우리는 측정한 적 없는 무한히 높은 에너지의 물리까지 적분에 포함시켰다.

핵심 질문은 이것이다 — 발산하는 중간 단계로부터 **유한하고 측정 가능한** 예측을 어떻게 끄집어내는가? 그 절차의 무차원 소수는 무엇이고, 답은 우리가 임의로 도입한 cutoff $\Lambda$ 에 의존하면 안 된다는 것을 어떻게 보장하는가? 이것이 재규격화(renormalization)의 출발점이다. **"발산은 답이 아니라 질문의 한계다."**

---

## 🌍 어디서 나타나나

발산은 QFT 만의 병이 아니다. 근사가 자기 적용역을 넘어 외삽될 때마다 나타나는 보편 현상이다.

- **고전 전자기학**: 점전하의 자기 에너지 $W = \tfrac{1}{2}\int \varepsilon_0 E^2\,dV \sim \int_0^\infty \frac{dr}{r^2}\cdot r^2\,dr$ 는 $r\to 0$ 에서 발산한다. 전자의 "고전 반지름" $r_e = e^2/(4\pi\varepsilon_0 m c^2)$ 는 이 발산을 cutoff 로 자른 흔적이다.
- **양자전기역학(QED)**: 전자의 자기 에너지, 진공 편극, 정점 보정이 모두 로그 또는 멱 발산. 그러나 재규격화 후 이상자기모멘트 $g-2$ 를 12자리까지 맞춘다.
- **카시미르 효과**: 두 도체판 사이 영점 에너지 $\sum_n \tfrac{1}{2}\hbar\omega_n$ 은 발산하지만, **차이** (판이 있을 때 − 없을 때)는 유한하고 측정된다.
- **통계역학·임계현상**: 임계점 근처 상관길이 $\xi\to\infty$ 에서 적분이 적외선(IR, $k\to 0$)에서 발산. 같은 재규격화 언어가 임계지수를 준다 (→ L2).
- **유체·난류**: 에너지 스펙트럼을 모든 스케일로 적분하면 발산. 점성 cutoff(Kolmogorov 스케일)이 자른다.

발산이 나타나는 곳은 언제나 **"우리가 모르는 짧은 거리(높은 에너지)의 물리까지 적분이 끌어들이는 곳"** 이다.

---

## 🔍 직관의 함정

**함정 1 — "발산은 이론이 틀렸다는 증거다."** 아니다. 발산은 이론을 *적용역 밖으로* 외삽했다는 신호다. QED 의 발산은 QED 가 무한히 높은 에너지까지 유효하다고 가정했기 때문에 생긴다. 실제로는 어떤 새 물리(예: 다른 입자, 다른 상호작용)가 높은 에너지에서 개입한다. **발산은 "여기까지가 내 적용역이다" 라는 이론의 정직한 고백이다.**

**함정 2 — "cutoff $\Lambda$ 는 진짜 물리다."** $\Lambda$ 를 도입하면 적분이 유한해진다. 그러나 $\Lambda$ 의 구체적 값은 *계산 도구* 일 뿐, 최종 물리 예측에 살아남으면 안 된다. 측정 가능한 양은 $\Lambda$ 에 의존해선 안 된다 — 이것이 재규격화의 핵심 제약이다.

**함정 3 — "무한대를 무한대로 빼면 0 이다."** 재규격화는 $\infty - \infty$ 를 다루지만, 이것은 임의의 마술이 아니다. **두 발산이 같은 차수·같은 구조** 여야 상쇄가 의미를 가진다. 발산을 *분류* (멱 발산 vs 로그 발산)하고 같은 종류끼리만 맞춘다. 무질서한 무한대 조작이 아니라 **정밀한 부기(bookkeeping)** 다.

**함정 4 — "차원 정규화는 차원을 진짜 $3.99$ 로 바꾸는 것이다."** $d=4-\varepsilon$ 은 물리적 차원이 아니라 **해석적 연속(analytic continuation)** 이다. 적분을 $d$ 의 함수로 보고 발산을 $1/\varepsilon$ 의 극점으로 격리하는 기법적 장치다.

---

## ⚙️ 제1원리 유도

**소수·스케일의 식별.** 두 가지 정규화 방법이 있고, 각각 자기 소수를 가진다.

### 방법 A — 운동량 cutoff $\Lambda$

UV 발산 적분에 상한 $\Lambda$ 를 도입한다. 소수는 $\mu/\Lambda$ (물리 스케일 $\mu$ 대 cutoff 의 비, $\mu\ll\Lambda$). 1-loop 로그 발산 적분을 보자:

$$I(\Lambda) = \int_0^\Lambda \frac{k^3\,dk}{(2\pi)^4}\,\frac{1}{(k^2+m^2)^2} = \frac{1}{16\pi^2}\!\int_0^\Lambda \frac{k^3\,dk}{(k^2+m^2)^2}.$$

치환 $u=k^2$, $du=2k\,dk$:

$$I(\Lambda) = \frac{1}{32\pi^2}\!\int_0^{\Lambda^2}\frac{u\,du}{(u+m^2)^2} = \frac{1}{32\pi^2}\!\left[\ln\frac{u+m^2}{m^2} - \frac{u}{u+m^2}\right]_0^{\Lambda^2}.$$

$\Lambda\gg m$ 극한에서

$$\boxed{\,I(\Lambda) = \frac{1}{32\pi^2}\!\left[\ln\frac{\Lambda^2}{m^2} - 1 + O(m^2/\Lambda^2)\right].\,}\quad\square$$

발산은 $\ln\Lambda^2 = 2\ln\Lambda$ 로 격리되었다. 이것이 **로그 발산** 이다.

**재규격화 — 발산의 흡수.** 결합상수 $g$ 가 $I(\Lambda)$ 만큼 보정된다고 하자. 측정되는 결합 $g_R$ (renormalized)을 스케일 $\mu$ 에서 정의:

$$g_R(\mu) = g_0 + g_0^2\,I(\Lambda) - g_0^2\,I_\mu,$$

여기서 $g_0$ 는 맨바닥 결합(bare coupling), $I_\mu$ 는 $\mu$ 에서의 같은 적분이다. 두 $I$ 의 차이에서 $\ln\Lambda^2$ 가 **상쇄** 된다:

$$g_R(\mu) = g_0 + \frac{g_0^2}{32\pi^2}\ln\frac{\mu^2}{m^2} + (\Lambda\text{-독립 유한항}).\quad\square$$

핵심: $g_0$ 를 $\Lambda$ 에 의존하도록 ($g_0 = g_0(\Lambda)$) 잡아 발산을 흡수하면, 측정량 $g_R(\mu)$ 는 유한하고 $\Lambda$ 와 무관해진다. **맨바닥 양은 측정 불가능하고, 재규격화된 양만 물리적이다.**

### 방법 B — 차원 정규화 $d = 4 - \varepsilon$

차원을 $4$ 에서 $\varepsilon$ 만큼 줄여 적분을 수렴시킨다. 소수는 $\varepsilon = 4-d$. 표준 적분 공식:

$$\int \frac{d^d k}{(2\pi)^d}\,\frac{1}{(k^2+\Delta)^2} = \frac{1}{(4\pi)^{d/2}}\,\frac{\Gamma(2-d/2)}{\Gamma(2)}\,\Delta^{d/2-2}.$$

$d=4-\varepsilon$ 대입, $\Gamma(2-d/2)=\Gamma(\varepsilon/2)$ 의 극점 전개 $\Gamma(\varepsilon/2) = \tfrac{2}{\varepsilon} - \gamma_E + O(\varepsilon)$ 사용:

$$\int \frac{d^d k}{(2\pi)^d}\,\frac{1}{(k^2+\Delta)^2} = \frac{1}{16\pi^2}\!\left[\frac{2}{\varepsilon} - \gamma_E + \ln 4\pi - \ln\Delta + O(\varepsilon)\right].\quad\square$$

발산이 이제 $\Lambda^2$ 가 아니라 **$2/\varepsilon$ 극점** 으로 나타난다. $\overline{\text{MS}}$ 방식에서는 $\tfrac{2}{\varepsilon}-\gamma_E+\ln4\pi$ 묶음을 통째로 빼서(반대항, counterterm) 유한한 $-\ln(\Delta/\mu^2)$ 만 남긴다. 두 방법의 대응:

$$\ln\Lambda^2 \;\longleftrightarrow\; \frac{2}{\varepsilon}.$$

**왜 cutoff 가 답에 살아남지 않는가.** 물리 예측은 항상 *두 측정의 비교* 다. 스케일 $\mu_1$ 의 측정과 $\mu_2$ 의 측정을 비교하면 발산이 똑같이 들어 있어 차이에서 소거된다:

$$g_R(\mu_1) - g_R(\mu_2) = \frac{g_0^2}{32\pi^2}\ln\frac{\mu_1^2}{\mu_2^2},$$

$\Lambda$ 도 $\varepsilon$ 도 없다. 남는 것은 **스케일 사이의 로그적 흐름** 뿐 — 이것이 다음 문서(재규격화군)의 씨앗이다. $\square$

---

## 🧪 실험·관측 증거

재규격화는 형이상학이 아니라 **세계에서 가장 정밀하게 검증된 계산 절차** 다.

- **전자 이상자기모멘트 $a_e=(g-2)/2$**: QED 의 재규격화된 섭동 전개로 5-loop 까지 계산. 이론 $a_e^{\text{th}} = 0.001\,159\,652\,181\,64(76)$, 실험 $a_e^{\text{exp}} = 0.001\,159\,652\,180\,59(13)$. **약 12자리** 일치 — 물리학 사상 가장 정밀한 이론-실험 대조. 발산을 통제한 절차가 옳지 않다면 불가능하다.
- **램 이동(Lamb shift)**: 수소 $2S_{1/2}$–$2P_{1/2}$ 분리. 진공 편극과 자기 에너지(둘 다 발산하는 적분)를 재규격화해 약 1057 MHz 예측, 실험과 일치. 발산 처리가 *없으면* 디랙 이론은 이 분리를 0 으로 예측한다.
- **결합상수의 흐름(running)**: 미세구조상수 $\alpha$ 는 저에너지 $1/137.036$ 에서 $Z$ 보손 질량 스케일 $M_Z\approx 91$ GeV 에서 $\approx 1/128$ 로 *증가* 한다. LEP 실험이 이 흐름을 직접 측정. cutoff 가 아니라 스케일 $\mu$ 의존성이 물리적임을 확인.
- **카시미르 힘**: $F/A = -\pi^2\hbar c/(240\,a^4)$. 발산하는 영점 에너지의 **차이** 만 유한하다는 예측이 1997년 이후 sub-% 정밀도로 측정됨.

---

## 🔬 경계

**발산 처리에도 경계가 있다.** 무한대를 통제하는 절차가 무너지는 지점이 곧 새 물리다.

**경계 1 — Landau 극점.** QED 의 결합 흐름을 1-loop 으로 외삽하면

$$\alpha(\mu) = \frac{\alpha(\mu_0)}{1 - \frac{\alpha(\mu_0)}{3\pi}\ln(\mu^2/\mu_0^2)},$$

분모가 0 이 되는 에너지 $\mu_L \sim \mu_0\,\exp(3\pi/2\alpha)$ 에서 결합이 **발산** 한다. 이 Landau 극점에서 섭동 재규격화 자체가 무의미해진다. QED 는 그 전에 더 큰 이론(전약 통일, 그 위로)에 흡수되어야 한다. **재규격화가 깨지는 곳이 곧 "이 이론의 UV 한계" 다.**

**경계 2 — 재규격화 불가능 이론.** 모든 이론이 유한개의 반대항으로 발산을 흡수할 수 있는 것은 아니다. 결합상수의 질량 차원이 음수면(예: 4차원 중력의 $G_N$, 차원 $[G_N]=-2$) 매 loop 마다 새로운 발산 구조가 생겨 **무한히 많은 반대항** 이 필요하다. 양자중력의 섭동적 비재규격화성. 이것은 실패가 아니라 신호다 — 다음 문서의 EFT 가 이를 "낮은 에너지에서는 여전히 유용한 유효이론" 으로 구한다.

**경계 3 — 비섭동 발산(renormalon).** 섭동 급수의 계수가 $n!$ 처럼 커지는 발산은 cutoff/차원 정규화로 잡히지 않는다. 이것은 Chapter 4 의 점근급수·비섭동 $e^{-1/\epsilon}$ 와 같은 구조 — Borel 평면의 특이점이다. 재규격화는 각 차수의 UV 발산은 잡지만, *급수 전체의 발산* 은 못 잡는다.

---

## 🧬 횡단 원리

**스케일이 발산을 조직한다.** 발산의 종류(멱 $\Lambda^2$, 로그 $\ln\Lambda$)는 **차원 분석** 으로 미리 결정된다. 결합상수의 질량 차원이 발산의 차수를 정한다 — 이것은 Chapter 1 의 무차원 소수·차수 세기가 *직접* 연장된 것이다. "어떤 항이 발산을 일으키는가" 는 "어떤 항이 큰가" 와 같은 질문이다.

**오차의 차수와 발산의 차수는 한 가족이다.** measurement-uncertainty 의 오차 전파에서 1차 항이 지배하듯, 재규격화에서도 가장 발산적인 항(leading divergence)이 먼저 흡수된다. 둘 다 *"무엇이 지배하는가" 를 차수로 세는* 같은 기술이다.

**$\infty - \infty$ 는 카시미르의 $E_{\text{판 있음}} - E_{\text{판 없음}}$ 과 같다.** 물리적 양은 언제나 *차이* 다. 절대적 무한대가 아니라 상대적 유한이 측정된다 — 이 통찰은 변분법(Chapter 6)의 *에너지 기준점은 임의* 라는 사실과 같은 뿌리다.

---

## 🪜 창발

발산 처리는 그 자체로 위 레이어의 새 물리를 예고한다.

- **→ L3 QFT**: cutoff 와 차원 정규화는 QED·QCD·표준모형의 모든 정밀 계산의 기반이다. 여기서 익힌 "$\ln\Lambda^2 \leftrightarrow 2/\varepsilon$, 발산을 맨바닥 양에 흡수" 가 그곳의 일상 도구가 된다.
- **→ 재규격화군(다음 문서)**: 발산 상쇄가 남긴 $\ln(\mu_1/\mu_2)$ 가 스케일 흐름 $\mu\,dg/d\mu=\beta(g)$ 로 응결된다. 발산은 사라지지 않고 **스케일 의존성** 으로 변모한다.
- **→ L2 상전이**: 임계점의 IR 발산($\xi\to\infty$)은 UV 발산의 거울상이다. 같은 재규격화가 임계지수를 준다. **발산이 곧 보편성(universality)의 원천** 이다.
- **→ L6 창발**: "측정 가능한 것만 물리적이다, 맨바닥 양은 허구다" 는 유효이론(EFT)의 철학 그 자체다. 발산은 "낮은 에너지 이론이 자기 한계를 정직하게 표시하는 방식" 이다.

---

## 📐 예측·반증

**예측 1 — $\Lambda$-독립성.** 같은 정규화 방식 안에서 cutoff $\Lambda$ 를 바꿔도 (또는 $\varepsilon$ 을 다른 방식으로 빼도) 측정 가능한 양은 변하지 않아야 한다. 위 1-loop 적분에서 $\Lambda$ 를 $2\Lambda$ 로 바꾸면 $g_0$ 가 자동으로 조정되어 $g_R(\mu)$ 가 불변. **반증**: $g_R$ 이 $\Lambda$ 에 의존하면 재규격화가 실패한 것이다 (또는 이론이 비재규격화).

**예측 2 — 발산의 차수는 차원 분석으로 예측 가능.** 4차원 $\phi^4$ 이론의 4점 함수는 로그 발산($\ln\Lambda$), 2점 함수는 2차 발산($\Lambda^2$)과 로그 발산. **반증**: 계산된 발산 차수가 차원 분석 예측과 다르면 계산 오류.

**예측 3 — 결합의 흐름.** $\alpha(\mu)$ 는 에너지가 높아질수록 증가(QED), $\alpha_s(\mu)$ 는 감소(QCD, 점근자유성). LEP·LHC 가 이를 검증. **반증**: 측정된 흐름의 부호·기울기가 $\beta$ 함수 예측과 다르면 이론의 입자 내용이 틀린 것.

아래에서 cutoff 의존성이 측정량에서 상쇄됨을 수치로 확인한다.

### 실험 1 — cutoff $\Lambda$ 의존성의 상쇄

발산 적분 $I(\Lambda)=\int_0^\Lambda \frac{k^3}{(k^2+m^2)^2}dk$ 를 여러 $\Lambda$ 에 대해 계산하면 $\ln\Lambda$ 로 발산하지만, 두 스케일에서의 차이 $I(\Lambda;\mu_1)-I(\Lambda;\mu_2)$ 는 $\Lambda$ 와 무관함을 보인다.

```python
import numpy as np
from scipy.integrate import quad
import matplotlib.pyplot as plt

m = 1.0
# IR 스케일 μ 로 정규화한 적분: ∫_μ^Λ k^3/(k^2+m^2)^2 dk  (μ가 하한 역할)
def I(Lam, mu):
    f = lambda k: k**3/(k**2 + m**2)**2
    val, _ = quad(f, mu, Lam)
    return val/(16*np.pi**2)

# 닫힌 형태: ∫ k^3/(k^2+m^2)^2 dk = (1/2)[ln(k^2+m^2) + m^2/(k^2+m^2)]
def I_closed(Lam, mu):
    F = lambda k: 0.5*(np.log(k**2+m**2) + m**2/(k**2+m**2))
    return (F(Lam) - F(mu))/(16*np.pi**2)

Lams = np.logspace(1, 4, 40)        # Λ = 10 ... 10^4
mu1, mu2 = 1.0, 3.0                  # 두 물리 스케일

I_mu1   = np.array([I(L, mu1) for L in Lams])   # Λ 에 따라 ln Λ 로 발산
I_mu2   = np.array([I(L, mu2) for L in Lams])
g_diff  = I_mu1 - I_mu2                          # 차이: Λ 와 무관해야 함

# 해석적 예측: Λ 항이 상쇄되어 차이는 하한(μ)만으로 결정, Λ-무관
pred = np.full_like(Lams, I_closed(1e6, mu1) - I_closed(1e6, mu2))

fig, ax = plt.subplots(1, 2, figsize=(12, 4.5))
ax[0].semilogx(Lams, I_mu1, 'o-', ms=3, label=r'$I(\Lambda;\mu_1)$')
ax[0].semilogx(Lams, I_mu2, 's-', ms=3, label=r'$I(\Lambda;\mu_2)$')
ax[0].set_xlabel(r'cutoff $\Lambda$'); ax[0].set_ylabel(r'$I$')
ax[0].set_title('각 적분은 $\\ln\\Lambda$ 로 발산'); ax[0].legend(); ax[0].grid(alpha=0.3)

ax[1].semilogx(Lams, g_diff, 'o-', ms=4, color='C2',
               label=r'$I(\Lambda;\mu_1)-I(\Lambda;\mu_2)$ (수치)')
ax[1].semilogx(Lams, pred, 'r--', label='해석적 예측 (Λ-무관)')
ax[1].set_xlabel(r'cutoff $\Lambda$'); ax[1].set_ylabel('차이')
ax[1].set_title('차이는 $\\Lambda$ 와 무관 — 발산 상쇄'); ax[1].legend(); ax[1].grid(alpha=0.3)
plt.tight_layout(); plt.show()

print(f"Λ=10   에서 차이 = {g_diff[0]:.6e}")
print(f"Λ=10^4 에서 차이 = {g_diff[-1]:.6e}")
print(f"해석적 예측        = {pred[0]:.6e}")
```

왼쪽 패널: 각 적분은 $\Lambda$ 가 커질수록 $\ln\Lambda$ 로 발산한다. 오른쪽 패널: 두 스케일의 차이는 $\Lambda$ 가 $10$ 이든 $10^4$ 이든 *평평하다*. 발산이 상쇄되고 물리적 차이만 살아남는다 — 재규격화의 핵심을 한 그림으로.

---

## 🤔 다음 질문

발산을 상쇄하고 나니 측정량 사이에 $\ln(\mu_1/\mu_2)$ 의 **스케일 의존성** 이 남았다. 그렇다면 — 결합상수는 스케일에 따라 *어떻게 흐르는가*? 이 흐름을 미분방정식으로 쓰면 $\mu\,dg/d\mu=\beta(g)$ 가 되고, 흐름이 멈추는 고정점이 있을 것이다. 그 고정점은 무엇을 의미하는가? 그리고 이 스케일 흐름이 Chapter 1 의 스케일링, Chapter 5 의 특이극한, L2 의 상전이 임계지수와 어떻게 *같은 골격* 인가? 다음 문서 **재규격화군** 에서 발산이 흐름으로 응결되는 것을 본다.

---

🧩 **Principle** — 발산은 이론을 적용역 밖으로 외삽한 신호다. 소수 $\mu/\Lambda$ (또는 $\varepsilon=4-d$)로 발산을 격리하고, 맨바닥 양에 흡수해 측정량을 유한·$\Lambda$-독립으로 재정의한다.

🔬 **Boundary** — Landau 극점에서 재규격화 외삽이 깨지고(UV 한계), 음의 질량차원 결합은 무한개 반대항을 요구하며(비재규격화), renormalon 은 cutoff 로 안 잡히는 급수 전체의 발산이다.

🪜 **Emergence** — 상쇄 후 남는 $\ln(\mu_1/\mu_2)$ 가 재규격화군 흐름으로(다음 문서), IR 발산이 L2 임계지수로, "측정 가능한 것만 물리적" 이 L6 EFT 철학으로 창발한다.

## 🤔 연습문제

### 문제 1 (기초)
4차원 시공간에서 $\phi^4$ 이론의 2점 함수 1-loop 보정 $\int \frac{d^4k}{(2\pi)^4}\frac{1}{k^2+m^2}$ 의 자외선 발산 차수를 차원 분석만으로 구하라.

<details><summary>해설</summary>

피적분함수의 큰 $k$ 거동은 $\sim 1/k^2$. $d^4k \sim k^3\,dk$ 이므로 적분은 $\int^\Lambda k^3\cdot k^{-2}\,dk = \int^\Lambda k\,dk \sim \Lambda^2$. 따라서 **2차(quadratic) 발산** $\sim \Lambda^2$. 일반 규칙: 표면 발산 차수 $D = d - (\text{분모의 } k \text{ 거듭제곱}) = 4 - 2 = 2$. $D>0$ 이면 멱 발산, $D=0$ 이면 로그 발산, $D<0$ 이면 수렴. 이 차수 세기는 Chapter 1 의 무차원 소수·차수 세기와 동일한 기술이다. $\square$

</details>

### 문제 2 (심화)
방법 A(cutoff)와 방법 B(차원 정규화)의 로그 발산이 $\ln\Lambda^2 \leftrightarrow 2/\varepsilon$ 로 대응함을 보였다. 이 대응을 이용해, 차원 정규화 결과 $\frac{1}{16\pi^2}[\frac{2}{\varepsilon}-\gamma_E+\ln4\pi-\ln(\Delta/\mu^2)]$ 에서 임의의 유한 상수($-\gamma_E+\ln4\pi$)를 빼는 자유가 cutoff 방법의 무엇에 대응하는지 논하라.

<details><summary>해설</summary>

차원 정규화에서 $-\gamma_E+\ln4\pi$ 를 함께 빼는 것이 $\overline{\text{MS}}$ 방식이다. 이 유한 상수의 선택은 **재규격화 방식(scheme)의 자유** 다. cutoff 방법에서는 $\Lambda$ 의 정확한 정의(날카로운 cutoff vs 부드러운 cutoff)와 어느 스케일 $\mu$ 에서 결합을 정의하는지가 같은 자유에 해당한다. 핵심: 방식을 바꾸면 결합 $g_R(\mu)$ 의 *값* 은 바뀌지만, 두 방식을 일관되게 쓰면 **물리적 관측량은 동일** 하다. 유한 상수의 재배분은 $g_R$ 과 유한항 사이의 부기일 뿐이다. 이것이 방식 독립성(scheme independence)의 핵심 — 물리는 $\mu$ 와 방식의 선택에 무관해야 한다. $\square$

</details>

### 문제 3 (논문 비평)
Wilson(1971)은 재규격화를 "발산을 빼는 기교" 가 아니라 "짧은 거리 자유도를 적분해 내는 물리적 과정" 으로 재해석했다. 전통적 BPHZ 식 재규격화(반대항으로 무한대 제거)와 Wilson 의 관점(유한 cutoff 가 실재일 수 있고, $\Lambda$ 는 미지의 새 물리 스케일)을 비교하고, 어느 쪽이 "발산은 질문의 한계" 라는 본 문서의 입장과 더 잘 맞는지 논하라.

<details><summary>해설</summary>

BPHZ 관점은 $\Lambda\to\infty$ 극한을 취하며 발산을 반대항으로 정확히 상쇄해 **재규격화 가능 이론** 의 자족성을 강조한다. Wilson 관점은 $\Lambda$ 를 *물리적인 미지 스케일* (새 입자·새 상호작용이 등장하는 에너지)로 보고, 저에너지 물리가 $\Lambda$ 의 세부에 둔감(유효이론)함을 강조한다.

본 문서의 "발산 = 질문의 한계" 입장은 **Wilson 쪽** 과 정합한다 — 발산은 이론이 자기 적용역 밖으로 외삽되었다는 정직한 신호이고, $\Lambda$ 는 제거할 흠이 아니라 "여기서 새 물리가 시작된다" 는 표지다. BPHZ 의 $\Lambda\to\infty$ 는 수학적으로 깔끔하지만 Landau 극점·비재규격화 문제에서 한계를 드러내는데, Wilson 관점에서는 이것이 자연스럽다 — 어떤 이론도 모든 스케일에서 유효할 필요가 없다. 비평의 핵심: 두 관점은 *계산상* 동등하지만 *해석상* Wilson 이 "근사가 깨지는 곳에 새 물리" 라는 본 레포의 철학을 체화한다. $\square$

</details>

---
<div align="center">

[◀ 이전: 근사의 수치 검증](../ch6-variational-numerical/05-numerical-verification.md) · [📚 README](../README.md) · [다음: 재규격화군 ▶](02-renormalization-group.md)

</div>

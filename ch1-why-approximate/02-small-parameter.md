# ⚛️ 작은 것을 버리는 기술

*"무엇을 버릴지는 취향이 아니라 차수다 — 무차원 소수 $\varepsilon$ 를 찾는 순간, 버려도 되는 항과 남겨야 할 항이 정량적으로 갈린다."*

---

## 🎯 핵심 질문

"작으니까 버린다"는 물리학에서 가장 흔하면서도 가장 위험하게 모호한 문장이다. **무엇과 비교해 작은가? 얼마나 작아야 버려도 되는가? 버린 뒤 오차는 어느 차수인가?** 이 질문들에 답하지 못하면, 근사는 통제가 아니라 도박이다.

이 문서의 핵심 질문은 이것이다.

> **임의의 방정식이 주어졌을 때, "작은 것"을 어떻게 *무차원 소수* $\varepsilon$ 로 식별하는가? 그리고 항 $A$ 를 버려도 되는지의 *정량적* 기준은 무엇인가?**

핵심 답: "작다"는 진술은 **무차원이어야만** 의미를 가진다. 차원이 있는 양(예: 길이 1 m)은 단위를 바꾸면 1 mm도 $10^6$ μm도 되므로 "작다/크다"가 정의되지 않는다. 따라서 첫 단계는 항상 **무차원화**로 큰 양과 작은 양의 비를 드러내는 것이다. 그 비가 무차원 소수 $\varepsilon \ll 1$ 이다. 그리고 정량 기준은 명료하다:

$$
\boxed{\;\text{항 } A \sim \varepsilon \cdot (\text{항 } B) \;\Rightarrow\; \text{1차 근사에서 } A \text{ 를 버린다, 오차 } O(\varepsilon).\;}
$$

차원·스케일·대칭이 이 식별을 안내한다. $\square$

---

## 🌍 어디서 나타나나

무차원 소수는 물리의 모든 근사 뒤에 숨어 있다. 몇 가지 정전(正典)을 보자.

- **저속 역학:** $\varepsilon = v/c$. 상대론 → 뉴턴 역학($v/c \to 0$). 운동에너지 $\tfrac12 mv^2$ 는 $mc^2$ 의 $\tfrac12(v/c)^2$ 배.
- **준정적 과정:** $\varepsilon = \tau_{\text{system}}/\tau_{\text{external}}$. 외부 변화가 계의 응답보다 느릴 때 단열 근사.
- **점성 유체:** 레이놀즈 수 $Re = UL/\nu$. $Re \ll 1$ (스토크스 흐름)에서 관성항을 버린다; $Re \gg 1$ (관성 지배)에서 점성항을 버린다 — 단, 경계층에서 깨진다(Ch3).
- **반고전 양자:** $\varepsilon = \hbar/S$ ($S$ 는 작용). $\hbar \to 0$ 에서 고전 극한, WKB 근사.
- **약한 비선형:** Duffing $x'' + x + \varepsilon x^3 = 0$ 의 $\varepsilon$. 비선형항이 선형항의 $\varepsilon$ 배.
- **얕은 물결:** $\varepsilon = a/\lambda$ (진폭/파장) 또는 $h/\lambda$ (수심/파장). KdV 방정식의 출발점.
- **희박 기체:** 크누센 수 $Kn = \ell/L$ (평균자유행로/계 크기). $Kn \ll 1$ 에서 연속체 근사.

이 비들의 공통 구조: **항상 두 스케일의 비**다. 큰 스케일과 작은 스케일이 있고, 그 비가 소수다. 소수를 찾는 일은 곧 **계를 지배하는 두 스케일을 찾는 일**이다.

---

## 🔍 직관의 함정

**함정 1 — "값이 작으면 작은 소수다."**

$\hbar = 1.05\times10^{-34}\ \text{J·s}$ 는 "작아 보인다." 하지만 $\hbar$ 는 차원을 가진다. 의미 있는 소수는 $\hbar/S$ — 작용 $S$ 와의 비다. 원자 규모에서 $S \sim \hbar$ 이므로 $\varepsilon \sim 1$, 즉 **양자 효과가 지배적**이다. 같은 $\hbar$ 가 행성 운동에서는 $\hbar/S \sim 10^{-70}$. **소수는 절대값이 아니라 비다.**

**함정 2 — "큰 계수가 큰 항이다."**

$\varepsilon = 10^{-3}$ 인데 그 항에 계수 $10^6$ 이 붙으면? $10^6 \cdot 10^{-3} = 10^3 \gg 1$ — 버리면 안 된다. 차수 세기는 **계수까지 포함한 항 전체의 크기**를 비교해야 한다. "$\varepsilon$ 이 작으니 무조건 버린다"는 함정이다. 특히 **특이 섭동**(Ch3)에서는 작은 $\varepsilon$ 이 최고차 도함수에 붙어, 그 영역에서 도함수가 $1/\varepsilon$ 만큼 커지며 항이 $O(1)$ 로 되살아난다.

**함정 3 — "한 번 작으면 영원히 작다."**

순진한 섭동해 $x \approx \cos t + \varepsilon\,\tfrac{t}{2}\sin t$ 에서, $\varepsilon$ 항은 처음엔 작지만 $t \sim 1/\varepsilon$ 에서 $O(1)$ 로 자란다(영년항, Ch2). **소수의 "작음"은 종종 특정 영역·시간에서만 유효**하다. 차수 세기는 *어디서* 유효한지를 함께 명시해야 한다.

---

## ⚙️ 제1원리 유도

무차원 소수를 식별하고 항을 버리는 절차를, 끝까지 따라가 보자. 예제로 **공기 저항이 있는 낙하**를 쓴다.

**1단계 — 차원 있는 방정식.** 질량 $m$, 중력 $g$, 선형 항력 계수 $b$:
$$
m\ddot{y} = -mg - b\dot{y}.
$$
여기엔 "작은 항"이 보이지 않는다. 차원이 섞여 있기 때문이다.

**2단계 — 특성 스케일 식별.** 두 가지 자연스러운 스케일이 있다:
- 종단속도 $v_t = mg/b$ (항력=중력 균형),
- 자유낙하 시간 $\tau = v_t/g = m/b$.

이로 무차원 변수를 정의한다: $\tilde{v} = \dot{y}/v_t$, $\tilde{t} = t/\tau$. 그러나 더 흥미로운 경우는 **시간 스케일이 두 개**일 때다. 항력 완화 시간 $\tau_{\text{drag}} = m/b$ 와 관측 시간 $\tau_{\text{obs}}$ 의 비:
$$
\boxed{\;\varepsilon \equiv \frac{\tau_{\text{drag}}}{\tau_{\text{obs}}} = \frac{m}{b\,\tau_{\text{obs}}}.\;}
$$
$\varepsilon \ll 1$ 은 "항력이 매우 빨라 거의 즉시 종단속도에 도달"하는 영역, $\varepsilon \gg 1$ 은 "항력이 무시할 만큼 약한 자유낙하" 영역이다. 이렇게 **무차원화가 소수를 드러낸다.**

**3단계 — 무차원 방정식과 차수 세기.** 약한 항력 영역($\varepsilon \ll 1$, 여기서는 $\varepsilon = b\,v_0/(mg)$ 형태로 재정의 — 항력/중력 비)을 보자. $\tilde y = y/(g\tau^2)$, $\tilde t = t/\tau$ 로 두면
$$
\frac{d^2\tilde y}{d\tilde t^2} = -1 - \varepsilon\,\frac{d\tilde y}{d\tilde t}.
$$
이제 두 항의 차수가 명시적이다: 중력항 $\sim O(1)$, 항력항 $\sim O(\varepsilon)$.

**기준 적용:** 항력항이 중력항의 $\varepsilon$ 배이므로, **1차 근사(leading order)에서 항력을 버린다.** 남는 것은 $\ddot{\tilde y} = -1$ — 순수 자유낙하, 풀린다.

**4단계 — 차수별 전개.** 버린 항이 주는 보정을 체계적으로 회복한다:
$$
\tilde y(\tilde t) = \tilde y_0 + \varepsilon\,\tilde y_1 + \varepsilon^2 \tilde y_2 + \cdots .
$$
대입하고 $\varepsilon$ 의 차수별로 분리:
- $O(\varepsilon^0)$: $\ddot{\tilde y}_0 = -1 \Rightarrow \tilde y_0 = -\tfrac12\tilde t^2 + v_0\tilde t$. (자유낙하)
- $O(\varepsilon^1)$: $\ddot{\tilde y}_1 = -\dot{\tilde y}_0 = \tilde t - v_0 \Rightarrow \tilde y_1 = \tfrac16\tilde t^3 - \tfrac12 v_0\tilde t^2$. (항력의 1차 보정)
- $O(\varepsilon^2)$: $\ddot{\tilde y}_2 = -\dot{\tilde y}_1 = -\tfrac12\tilde t^2 + v_0\tilde t$, 순차적으로 풀림.

각 차수에서 **풀어야 할 방정식이 모두 같은 선형 연산자 $d^2/d\tilde t^2$** 의 역연산이다. 비선형/결합 항을 소수의 차수로 쪼개니, 풀리는 문제의 사슬이 되었다. **이것이 "작은 것을 버리는 기술"의 핵심 — 버린 것을 차수별로 정확히 되돌려 받는다.** $\square$

**세 안내자.** 어떤 양을 소수로 잡을지는 세 가지가 안내한다.
1. **차원(dimension):** 무차원 조합만이 "작다"의 의미를 가진다. Buckingham $\Pi$ 정리가 가능한 무차원 수를 센다.
2. **스케일(scale):** 두 특성 스케일의 비가 소수다(시간·길이·에너지).
3. **대칭(symmetry):** 대칭은 어떤 차수의 항이 존재할 수 있는지 강제한다(앞 문서의 짝함수 논증). 대칭이 금지하는 항은 애초에 세지 않아도 된다.

---

## 🧪 실험·관측 증거

차수 세기가 실제로 작동하는지 — 즉 $N$ 차 근사의 오차가 정말 $O(\varepsilon^{N+1})$ 인지 — 를 수치로 확인하자.

### 실험 1 — 차수 세기의 검증: 오차가 $\varepsilon^{N+1}$ 로 떨어지는가

```python
import numpy as np
from scipy.integrate import solve_ivp
import matplotlib.pyplot as plt

# 무차원 낙하: y'' = -1 - ε y'   (y(0)=0, y'(0)=v0)
v0 = 1.0

def free_fall_with_drag(t, s, eps):
    y, v = s
    return [v, -1.0 - eps*v]

# 차수별 섭동해 (앞에서 손으로 유도)
def y0(t):  return -0.5*t**2 + v0*t
def y1(t):  return (1/6)*t**3 - 0.5*v0*t**2          # 1차 보정
def y2(t):  return -(1/24)*t**4 + (1/6)*v0*t**3      # 2차 보정 (적분)

t_eval = np.linspace(0, 1.0, 50)
eps_list = np.array([0.4, 0.2, 0.1, 0.05, 0.025])

err0, err1, err2 = [], [], []
for eps in eps_list:
    sol = solve_ivp(free_fall_with_drag, [0,1], [0,v0], args=(eps,),
                    t_eval=t_eval, rtol=1e-12, atol=1e-14)
    y_num = sol.y[0]
    P0 = y0(t_eval)
    P1 = P0 + eps*y1(t_eval)
    P2 = P1 + eps**2*y2(t_eval)
    # 최대 절대오차 (정량 기준이 맞다면 ∝ ε^{N+1})
    err0.append(np.max(np.abs(y_num - P0)))
    err1.append(np.max(np.abs(y_num - P1)))
    err2.append(np.max(np.abs(y_num - P2)))

err0, err1, err2 = map(np.array, (err0, err1, err2))

# log-log 기울기 = 수렴 차수
for name, err in [("0차", err0), ("1차", err1), ("2차", err2)]:
    slope = np.polyfit(np.log(eps_list), np.log(err), 1)[0]
    print(f"{name} 근사 오차의 log-log 기울기 ≈ {slope:.2f}  (이론: {['1','2','3'][['0차','1차','2차'].index(name)]})")

print("\n해석: N차 근사를 더하면 오차 기울기가 N+1로 가팔라진다 —")
print("'A ~ εB면 버린다, 오차 O(ε)'라는 차수 세기 기준의 직접 확인.")
```

기대 결과: 0차 근사의 오차는 $\varepsilon$ 에 선형($\propto\varepsilon^1$, 기울기 1), 1차는 $\propto\varepsilon^2$(기울기 2), 2차는 $\propto\varepsilon^3$(기울기 3). 즉 **버린 차수가 곧 오차의 차수**임이 정확히 확인된다. 이것이 차수 세기를 "추측"에서 "정량적 통제"로 바꾸는 증거다.

물리적으로도 이는 확증된다. 입자가속기에서 $v/c$ 보정, GPS 위성의 상대론 보정($v/c \sim 10^{-5}$, 보정 무시 시 하루 ~10 km 오차), 광학에서 $a/\lambda$ 비에 따른 회절 차수 — 모두 차수 세기가 예측한 크기로 관측된다.

---

## 🔬 경계

차수 세기에도 명확한 **붕괴 모드**가 있다.

**붕괴 모드 — 소수가 최고차 도함수에 붙을 때(특이 섭동).** 다음 방정식을 보자:
$$
\varepsilon y'' + y' + y = 0, \qquad 0 < \varepsilon \ll 1.
$$
순진한 차수 세기는 "$\varepsilon y''$ 가 작으니 버린다"고 말한다. 그러면 $y' + y = 0$, 즉 1계 방정식이 되어 **해의 개수가 2개에서 1개로 줄어든다.** 두 경계조건을 모두 만족시킬 수 없다 — 근사가 원리적으로 붕괴한다.

무엇이 잘못됐나? **경계층(boundary layer)** 이라 불리는 두께 $\delta = O(\varepsilon)$ 의 얇은 영역에서, 해가 급격히 변해 $y'' \sim 1/\varepsilon^2$, 따라서 $\varepsilon y'' \sim 1/\varepsilon \gg 1$ 이 된다. 버린다고 가정한 항이 그 영역에서 *지배적*이 되어버린 것이다. **"작은 계수 = 작은 항"이라는 등식이 깨지는 지점**이다.

이것이 정규 섭동(regular, 소수가 부드럽게 작은)과 특이 섭동(singular, 소수가 차수를 붕괴시키는)을 가르는 경계다. 진단 기준: **소수가 최고차 도함수의 계수에 있으면 특이 섭동을 의심하라.** Chapter 3 전체가 이 붕괴를 다룬다.

---

## 🧬 횡단 원리

무차원 소수와 차수 세기는 Physis 전체의 공용어다.

- **무차원화(L0).** dimensional-scaling-distilled의 Buckingham $\Pi$ 정리는 "가능한 무차원 수가 몇 개인가"를 세고, 그중 작은 것이 섭동 소수가 된다. 이 문서는 그 직접 응용이다.
- **재규격화군(L2/L3).** "어떤 항을 버릴지"의 가장 깊은 형태가 RG다. 스케일 $\mu$ 에서 무차원 결합상수 $g(\mu)$ 의 차수를 따지며, 무차원성($[g]=0$ 인 marginal 연산자)이 어떤 항이 살아남는지 결정한다.
- **유효장이론(L6).** EFT는 에너지 비 $E/\Lambda$ 를 소수로 삼아, 높은 차원의 연산자를 차수별로 버린다. "차원 세기(power counting)"는 이 문서의 차수 세기를 장이론으로 확장한 것이다.
- **측정 오차(L0).** measurement-uncertainty-distilled의 오차 전파는, 근사 오차와 같은 차수 언어를 공유한다 — $\delta f = f'\,\delta x + O(\delta x^2)$ 도 차수 세기다.

관통 원리: **무차원 비가 작아지는 방향이 곧 한 이론에서 더 단순한 이론으로 가는 방향**이다. 소수를 식별하는 것은 이론 간 위계를 식별하는 것이다.

---

## 🪜 창발

소수가 "작지 않게" 되거나 차수 세기가 깨지는 곳에서 새 물리가 창발한다.

- **경계층과 난류(L2).** $Re \gg 1$ 에서 점성항을 버리면 벽 근처에서 붕괴한다 — Prandtl의 경계층(1904)은 바로 이 차수 세기 실패에서 유체역학의 새 분야를 열었다. 창발의 전형이다.
- **임계 현상(L2).** 상전이점 근처에서 상관거리 $\xi \to \infty$ 가 되면, 어떤 길이 스케일도 "크지" 않다. 모든 스케일이 동등해지며($\varepsilon$ 가 없어짐), 차수 세기 자체가 무력화된다 — 이 스케일 불변성이 임계 현상의 핵심이고 RG가 다루는 영역이다.
- **반고전 전환점(L3).** WKB의 소수 $\hbar/S$ 는 운동량 $p\to0$ 인 전환점에서 발산한다. 차수 세기가 깨지는 그 지점에서 양자 터널링·반사라는 새 물리가 나타난다.

요약: **소수가 1에 접근하거나 사라지는 곳이, 위 레이어에서 창발이 일어나는 곳**이다. 차수 세기의 경계가 물리의 경계다.

---

## 📐 예측·반증

**예측 1.** 항 $A$ 가 항 $B$ 의 $\varepsilon$ 배일 때, $A$ 를 버린 1차 근사의 상대오차는 $O(\varepsilon)$ 이다. 더 정확히, $N$ 차까지 유지하면 오차는 $O(\varepsilon^{N+1})$. **반증 조건:** 차수를 올렸는데 오차가 $\varepsilon^{N+1}$ 보다 느리게 줄거나 *증가*하면, 이 급수는 점근급수(Ch4)이거나 특이 섭동이다.

**예측 2.** 소수가 최고차 도함수에 붙은 방정식($\varepsilon y'' + \cdots$)은, 순진한 차수 세기가 해의 개수를 줄여 실패한다. **반증 조건:** 만약 그런 방정식에서 정규 전개가 모든 경계조건을 만족시킨다면, 그것은 특이 섭동이 아니다(드물지만 가능).

**예측 3(적용역).** 차수 세기의 결론은 소수가 작은 *영역과 시간*에서만 유효하다. 영년항이 있으면 $t \lesssim 1/\varepsilon$, 경계층이 있으면 외부 영역에서만. **적용역 명시가 예측의 일부다.**

이 예측들은 "대충 작으니까"를 금지하고, 모든 근사에 **소수 · 버린 항 · 오차 차수 · 적용역**의 네 정보를 강제한다. 이것이 통제된 근사의 정직함이다.

---

## 🤔 다음 질문

우리는 무차원 소수를 식별하고 차수 세기로 항을 버리는 정량 절차를 세웠다. 그런데 가장 흔한 근사 — $\sin\theta \approx \theta$, $e^x \approx 1+x$ — 는 어디서 오는가?

> **함수를 그 동작점 근처에서 *국소적으로 선형화*하는 것, 즉 테일러 전개는 왜 거의 모든 물리의 출발점인가? 그리고 다음 차수항은 *무엇을 의미*하는가?**

차수 세기는 "어느 항을 버릴지"를 알려주지만, 그 항들이 애초에 어디서 생기는지 — 비선형 함수의 멱급수 구조 — 는 테일러 전개가 답한다. 다음 문서 **[테일러 전개의 물리](./03-taylor-expansion.md)** 에서, 국소 선형화의 기하학과 다음 차수(비등시성·anharmonicity)의 물리적 의미, 그리고 수렴 반경이라는 경계를 다룬다.

---

🧩 **Principle** — "작다"는 무차원일 때만 의미를 가진다. 무차원화로 두 스케일의 비 $\varepsilon$ 를 드러내고, 항 $A \sim \varepsilon B$ 면 1차 근사에서 버린다 — 오차는 정확히 $O(\varepsilon)$, $N$ 차 유지 시 $O(\varepsilon^{N+1})$. 차원·스케일·대칭이 안내한다.

🔬 **Boundary** — 소수가 최고차 도함수에 붙으면($\varepsilon y'' + y' + y = 0$) 차수 세기가 붕괴한다. 두께 $O(\varepsilon)$ 의 경계층에서 $\varepsilon y'' \sim 1/\varepsilon \gg 1$ 이 되어, 버린다고 가정한 항이 지배적으로 되살아난다(특이 섭동, Ch3).

🪜 **Emergence** — 소수가 1로 가거나 사라지는 곳에서 창발한다: 경계층 → 난류(Prandtl, L2), 상관거리 $\xi\to\infty$ → 임계 현상의 스케일 불변성(RG, L2), 전환점 $p\to0$ → 양자 터널링(WKB, L3).

---

## 🤔 연습문제

### 문제 1 (기초)

진자 $\theta'' + \omega_0^2\sin\theta = 0$ 에서, 무차원 소수가 $\theta_0$ 임을 무차원화로 보이고, 비선형항 $-\omega_0^2\theta^3/6$ 이 선형항 $\omega_0^2\theta$ 의 몇 배 차수인지 차수 세기로 답하라.

<details><summary>해설</summary>

무차원 시간 $\tau = \omega_0 t$ 로 두면 $\theta'' + \sin\theta = 0$. 진폭의 척도가 $\theta_0$ 이므로 $\theta = \theta_0\,\phi$ ($\phi \sim O(1)$)로 정규화하면:
$$
\theta_0\phi'' + \sin(\theta_0\phi) = \theta_0\phi'' + \theta_0\phi - \frac{\theta_0^3}{6}\phi^3 + \cdots = 0.
$$
$\theta_0$ 로 나누면
$$
\phi'' + \phi - \frac{\theta_0^2}{6}\phi^3 + \cdots = 0.
$$
이제 모든 양이 무차원이고, 소수는 $\varepsilon = \theta_0^2$ 가 명시적으로 드러났다($\theta_0^2/6$ 형태). 비선형항 $\tfrac{\theta_0^2}{6}\phi^3$ 은 선형항 $\phi$ 의 $\theta_0^2 = \varepsilon$ 배 차수다. **따라서 1차 근사에서 버리며, 그 오차는 $O(\theta_0^2)$** — 앞 문서에서 본 주기 보정 $\theta_0^2/16$ 의 차수와 일치한다. $\square$

</details>

### 문제 2 (심화)

레이놀즈 수 $Re = UL/\nu$ 가 정의되는 Navier–Stokes 방정식 $\rho(\partial_t\mathbf u + \mathbf u\cdot\nabla\mathbf u) = -\nabla p + \mu\nabla^2\mathbf u$ 를 무차원화하여, $Re$ 가 관성항/점성항의 비임을 보여라. $Re \ll 1$ 과 $Re \gg 1$ 에서 각각 어떤 항을 버리는지, 그리고 $Re \gg 1$ 경우의 위험을 논하라.

<details><summary>해설</summary>

특성 속도 $U$, 길이 $L$ 로 무차원화: $\mathbf u = U\tilde{\mathbf u}$, $\nabla = L^{-1}\tilde\nabla$, $t = (L/U)\tilde t$, $p = \rho U^2\tilde p$. 대입하면
$$
\frac{\partial\tilde{\mathbf u}}{\partial\tilde t} + \tilde{\mathbf u}\cdot\tilde\nabla\tilde{\mathbf u} = -\tilde\nabla\tilde p + \frac{\mu}{\rho U L}\tilde\nabla^2\tilde{\mathbf u} = -\tilde\nabla\tilde p + \frac{1}{Re}\tilde\nabla^2\tilde{\mathbf u}.
$$
- **관성항** $\tilde{\mathbf u}\cdot\tilde\nabla\tilde{\mathbf u} \sim O(1)$,
- **점성항** $\tfrac{1}{Re}\tilde\nabla^2\tilde{\mathbf u} \sim O(1/Re)$.

따라서 $Re$ 는 관성항/점성항의 비다.

**$Re \ll 1$ (스토크스 흐름):** 관성항이 $Re$ 배로 작으므로 버린다 → 선형 스토크스 방정식 $\nabla p = \mu\nabla^2\mathbf u$. 미생물 운동, 모래 속 흐름. 정규 섭동으로 안전.

**$Re \gg 1$:** 점성항이 $1/Re$ 배로 작아 버리고 싶다 → 오일러 방정식(비점성). **위험:** 점성항이 *최고차 도함수* $\nabla^2$ 에 붙어 있다. 이를 버리면 미분 차수가 줄어, 벽에서의 무미끄럼(no-slip) 경계조건을 만족시킬 수 없다. 벽 근처 두께 $\delta \sim L/\sqrt{Re}$ 의 **경계층**에서 점성항이 되살아난다(특이 섭동). 이것이 본문 🔬 경계의 NS판 — Prandtl 경계층 이론의 출발점이다. $\square$

</details>

### 문제 3 (논문 비평)

어떤 논문이 "$\varepsilon = 0.3$ 은 충분히 작으므로 1차 섭동으로 충분하다"고 주장한다. 이 주장을 비평하라. (a) 무엇을 추가로 검증해야 하는가? (b) "충분히 작다"의 정당한 기준은 무엇인가? (c) 1차로 충분하다는 결론이 틀릴 수 있는 시나리오 두 가지를 제시하라.

<details><summary>해설</summary>

**(a) 검증해야 할 것.** "$\varepsilon=0.3$ 이 작다"는 *비교 대상* 없이는 무의미하다. 검증 항목:
1. 소수가 무차원인가? (차원 있는 양이면 무효)
2. 버린 항의 *계수*가 $O(1)$ 인가? 만약 2차항 계수가 큰 수(예: $10^2$)면 $\varepsilon^2 \cdot 10^2 \sim 9$ 로 1차보다 클 수 있다.
3. 급수가 수렴급수인가 점근급수인가? 점근급수면 1차가 최적이 아닐 수도, 혹은 $\varepsilon=0.3$ 에서 이미 발산 시작일 수도 있다.

**(b) 정당한 기준.** "충분히 작다"는 **2차항 / 1차항 비가 1보다 충분히 작다**($|a_2\varepsilon^2/a_1\varepsilon| = |a_2/a_1|\varepsilon \ll 1$)는 정량적 진술로 환원되어야 한다. 단순히 $\varepsilon < 1$ 은 불충분하다. 또한 *어디서·언제* 작은지(적용역)를 명시해야 한다.

**(c) 틀릴 수 있는 시나리오.**
- **시나리오 1 (영년항):** 약한 비선형 진동에서 1차 섭동이 영년항 $\propto \varepsilon t$ 를 낳으면, $t \sim 1/\varepsilon \approx 3$ 주기 이후 근사가 붕괴한다. $\varepsilon=0.3$ 이 작아도 장시간에선 무용하다.
- **시나리오 2 (특이 섭동):** $\varepsilon$ 이 최고차 도함수에 붙어 있으면, 경계층에서 1차 외부해가 경계조건을 못 맞춘다. $\varepsilon$ 의 크기와 무관하게 정규 1차 섭동이 구조적으로 실패한다.

**결론:** "$\varepsilon=0.3$ 이면 1차로 충분"은 게으른 차수 세기다. 정직한 근사는 소수·버린 항·계수 크기·급수 성질·적용역을 모두 명시해야 한다 — 이것이 이 레포가 "대충 작으니까"를 금지하는 이유다. $\square$

</details>

---
<div align="center">

[◀ 이전: 정확한 답의 함정](./01-exact-solution-trap.md) · [📚 README](../README.md) · [다음: 테일러 전개의 물리 ▶](./03-taylor-expansion.md)

</div>

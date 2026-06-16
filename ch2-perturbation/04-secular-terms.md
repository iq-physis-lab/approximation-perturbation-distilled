# ⚛️ 영년항 (Secular Term) 문제

*공명 forcing 이 낳은 $t\sin t$ 가 진폭을 가짜로 발산시킨다 — 정규 섭동이 정확히 $t\sim1/\epsilon$ 에서 틀리는 이유.*

---

## 🎯 핵심 질문

Ch2-03 에서 Duffing $\ddot x + x + \epsilon x^3 = 0$ 의 1차 방정식이

$$\ddot x_1 + x_1 = -\tfrac34\cos t - \tfrac14\cos 3t$$

이고, 공명항 $-\tfrac34\cos t$ 가 영년항 $-\tfrac38 t\sin t$ 를 낳음을 보았다. 영년항의 *발생*은 진단했다. 이제 **그 파국**을 정면으로 본다.

**핵심 질문 세 가지.** (1) 영년항 $\propto t\sin t$ 는 순진한 1차 섭동해를 *정확히 어떻게* 망가뜨리는가? — 진폭이 $\epsilon\cdot\tfrac38 t$ 의 포락선으로 부풀어 결국 $O(1)$ 을 넘는다. 하지만 에너지 보존은 진폭이 *유계*여야 한다고 명령한다. 둘은 모순이다. **정규 섭동이 틀렸다.** (2) 그 붕괴는 *언제* 시작되는가? — $\epsilon x_1 \sim x_0$ 가 되는 시각, 곧 $t \sim 1/\epsilon$. 이것이 정규 섭동의 **유효성 지평선**이다. (3) 발산하는 *형식적* 해와 유계인 *진짜* 해의 차이는 어떤 관찰 가능한 신호로 나타나는가? — **위상(phase) 어긋남**. 진짜 해는 진동수가 살짝 이동($\omega = 1 + \tfrac38\epsilon a^2$)했을 뿐인데, 그것을 진동수 $1$ 로 강제로 전개하니 위상 오차가 누적되어 가짜 진폭 발산으로 위장된 것이다.

이 장은 scipy `solve_ivp` 의 수치 참값과 순진한 섭동해를 나란히 놓고, 영년항이 *어떻게·언제* 틀리는지를 정밀 측정한다. 그리고 그 진단이 다음 장(다중 스케일)의 처방으로 정확히 이어짐을 못 박는다. $\square$

> "영년항이 발산한다" 고 말하는 것과, 그것이 *왜* 가짜이고(에너지 보존), *언제* 시작되며($t\sim1/\epsilon$), 진짜 물리(진동수 이동)를 *어떻게* 위장하는지를 수치로 보이는 것은 다르다.

---

## 🌍 어디서 나타나나

영년항은 **공명이 있는 모든 약한 비선형 진동**에서 정규 섭동을 괴롭힌다.

- **천체역학 — 이름의 기원.** 행성 궤도 요소(근일점, 승교점)의 *세속적 변화*(secular variation)는 세기(century) 단위로 천천히 누적된다. 단순 섭동 전개에서 시간에 비례하는 항이 나타나는데, 그중 일부는 실제 세속 운동이고 일부는 형식적 가짜다 — 둘을 가르는 것이 천체역학 섭동론의 핵심 과제였다.
- **자유 진동의 진동수 이동.** 비등시 진자, 비조화 용수철 — 진폭에 따라 주기가 변한다. 고정 진동수 전개는 이 이동을 영년항으로 위장한다.
- **플라스마·가속기 물리.** 입자 빔의 비선형 공명, betatron 진동의 장시간 안정성. 영년 성장이 빔 손실로 이어진다.
- **양자 시간 전개.** 시간 의존 섭동론에서 공명 전이($\omega = \omega_{fi}$)는 전이 확률을 $\propto t^2$ 로 키운다 — 영년 성장의 양자판. Fermi 황금률은 이 영년 성장을 *비율*(rate)로 재해석한 것이다.
- **수치적분의 함정.** 영년항을 모르고 짧은 시간 섭동해를 외삽하면 장시간 예측이 완전히 빗나간다 — 궤도 전파, 기후 모형의 실제 위험.

공통 신호: **진폭/위상이 시간에 선형(또는 거듭제곱)으로 자라는 항**. 그것이 진짜 세속 운동인지 형식적 결함인지 진단하는 것이 이 장이다.

---

## 🔍 직관의 함정

**함정 1 — "발산하니 비선형성이 정말 진폭을 키운다."** 가장 위험한 오독. Duffing $\ddot x + x + \epsilon x^3$ 는 **보존계**다 ($\epsilon>0$ 이면 퍼텐셜 $\tfrac12 x^2 + \tfrac14\epsilon x^4$ 가 우물). 에너지 보존 $\Rightarrow$ 진폭은 *엄격히 유계*. 영년항의 발산은 물리가 아니라 *수학적 형식의 결함*이다. "발산 = 불안정" 으로 읽으면 완전히 틀린다.

**함정 2 — "차수를 높이면 고쳐진다."** 2차 $x_2 \propto t^2$, 3차 $\propto t^3$ — 차수를 높일수록 *더 빨리* 발산한다. 영년항은 차수의 문제가 아니라 *전개 형식*의 문제다. 무한히 더하면 사실 $\cos((1+\tfrac38\epsilon)t)$ 의 Taylor 재구성이지만, 유한 절단에서는 항상 발산한다.

**함정 3 — "$t\sin t$ 는 진폭 변조다."** $t\sin t$ 를 보고 "진폭이 변조된다" 고 해석하면 안 된다. 실제로 그것은 *위상 오차의 1차 Taylor 항*이다: $\cos((1+\delta)t) = \cos t\cos(\delta t) - \sin t\sin(\delta t) \approx \cos t - \delta t\sin t + \cdots$. 영년항 $-\delta t\sin t$ 는 진동수 이동 $\delta = \tfrac38\epsilon a^2$ 의 선형 흔적이다.

**함정 4 — "유효성 경계는 $\epsilon$ 이 작으면 무한히 멀다."** $t\sim1/\epsilon$ 은 $\epsilon\to0$ 에서 멀어지지만 *결코 무한이 아니다*. 어떤 작은 $\epsilon$ 에 대해서도 충분히 긴 시간 후엔 정규 섭동이 깨진다. 균등 타당성(모든 $t$ 에서 일정한 정확도)은 정규 섭동이 *원리적으로* 줄 수 없다.

---

## ⚙️ 제1원리 유도

**소수 식별·순진한 해.** $\epsilon$ 이 무차원 소수(비선형 강도). Ch2-03 에서 얻은 순진한 1차 섭동해($a=1$):

$$x_{\text{naive}}(t) = \cos t + \epsilon\Big[\underbrace{-\tfrac38 t\sin t}_{\text{영년항}} + \tfrac{1}{32}(\cos 3t - \cos t)\Big] + O(\epsilon^2). \tag{1}$$

**영년항의 포락선.** (1)에서 시간에 비례하는 부분만 보면

$$x_{\text{sec}}(t) = -\tfrac38\,\epsilon\, t\sin t.$$

$\sin t$ 의 진폭이 $\tfrac38\epsilon t$ 로 *선형 성장*한다. 진동의 포락선(envelope)이 $\pm(1 + \tfrac38\epsilon t)$ 처럼 부풀어 오른다 — 시간이 갈수록 진폭이 무한히 커진다는 (가짜) 결론.

**유효성 붕괴 시각.** 정규 섭동이 의미를 가지려면 보정 항이 0차보다 작아야 한다: $|\epsilon x_1| \ll |x_0|$. 영년항이 지배하므로

$$\tfrac38\,\epsilon\, t \ll 1 \quad\Longleftrightarrow\quad \boxed{\;t \ll \frac{8}{3\epsilon} \sim \frac{1}{\epsilon}\;}. \tag{2}$$

$t \sim 1/\epsilon$ 에서 $\epsilon x_1 \sim x_0 = O(1)$ — 전개의 위계가 무너진다. **이것이 정규 섭동의 유효성 지평선이다.** $\square$

**진짜 해 — 진동수 이동의 정체.** 에너지 보존이 진폭을 유계로 묶으므로, 진짜 해는 진폭이 거의 일정한 *주기 진동*이어야 한다. 비선형성의 효과는 진폭을 키우는 것이 아니라 **진동수를 이동**시키는 것이다. 정확한 진동수를(Ch2-05 에서 유도)

$$\omega = 1 + \tfrac38\,\epsilon\, a^2 + O(\epsilon^2), \qquad (a=1 \Rightarrow \omega = 1 + \tfrac38\epsilon) \tag{3}$$

라 하면, 진짜 해는 $x_{\text{true}} \approx a\cos(\omega t)$. 이것을 진동수 $1$ 로 Taylor 전개하면:

$$\cos(\omega t) = \cos\big((1 + \tfrac38\epsilon)t\big) = \cos t\cos(\tfrac38\epsilon t) - \sin t\sin(\tfrac38\epsilon t).$$

$\tfrac38\epsilon t$ 가 작은($t \ll 1/\epsilon$) 동안 전개하면:

$$\cos(\omega t) \approx \cos t - \tfrac38\epsilon\, t\sin t + O(\epsilon^2 t^2). \tag{4}$$

**(4)의 둘째 항이 정확히 (1)의 영년항이다!** $\square$

**결정적 통찰.** 영년항 $-\tfrac38\epsilon t\sin t$ 는 *진폭 발산*이 아니라 **진동수 이동 $\tfrac38\epsilon$ 의 선형 Taylor 흔적**이다. 정규 섭동은 진동수를 $1$ 에 고정한 채 전개하므로, 진짜로 일어난 *위상 누적* $(\omega-1)t = \tfrac38\epsilon t$ 를 진폭에 강제로 떠넘긴다. $t\sim1/\epsilon$ 에서 누적 위상 오차가 $O(1)$ 라디안에 도달하면, 진짜 해와 순진한 해의 *위상이 통째로 어긋난다*. 발산은 위장된 위상 오차다. $\square$

**오차의 정량.** $t = c/\epsilon$ ($c = O(1)$) 에서 위상 오차

$$\Delta\phi = (\omega - 1)t = \tfrac38\epsilon \cdot \tfrac{c}{\epsilon} = \tfrac38 c = O(1)\ \text{라디안}.$$

곧 $t\sim1/\epsilon$ 에서 순진한 해와 참값은 *반주기 가까이* 어긋날 수 있다 — 실험 1·2 에서 이 위상 어긋남을 직접 측정한다. $\square$

### 실험 1 — 순진한 섭동해 vs scipy 수치 참값: 영년항 발산과 위상 어긋남

```python
import numpy as np
from scipy.integrate import solve_ivp
import matplotlib.pyplot as plt

eps = 0.1

# 순진한 1차 섭동해 (영년항 포함)
def naive(t):
    return (np.cos(t)
            + eps*(-3/8 * t*np.sin(t) + (np.cos(3*t) - np.cos(t))/32))

# 수치 참값
def duffing(t, s):
    x, v = s
    return [v, -x - eps*x**3]
sol = solve_ivp(duffing, [0, 120], [1, 0],
                rtol=1e-11, atol=1e-13, dense_output=True, max_step=0.02)

tt = np.linspace(0, 120, 6000)
x_num = sol.sol(tt)[0]
x_naive = naive(tt)

fig, ax = plt.subplots(2, 1, figsize=(11, 7), sharex=True)
ax[0].plot(tt, x_num, 'k', lw=1, label='수치 참값 (유계)')
ax[0].plot(tt, x_naive, 'r--', lw=1, label='순진한 섭동 (영년항 발산)')
ax[0].plot(tt,  1 + 3/8*eps*tt, 'b:', alpha=.6)
ax[0].plot(tt, -(1 + 3/8*eps*tt), 'b:', alpha=.6, label='가짜 포락선 ±(1+3ε t/8)')
ax[0].axvline(1/eps, color='g', ls=':', label='t ~ 1/ε')
ax[0].set_ylabel('x(t)'); ax[0].legend(loc='upper left'); ax[0].grid(alpha=.3)
ax[0].set_title(f'Duffing ε={eps}: 영년항이 진폭을 가짜로 발산시킴')

# 오차 (위상 어긋남이 오차를 키움)
ax[1].plot(tt, np.abs(x_naive - x_num), 'm', lw=1)
ax[1].axvline(1/eps, color='g', ls=':')
ax[1].set_xlabel('t'); ax[1].set_ylabel('|순진 - 참값|'); ax[1].grid(alpha=.3)
ax[1].set_title('오차: t ~ 1/ε 부터 급증 (위상 어긋남)')
plt.tight_layout(); plt.show()

print(f"t=10 (~1/ε): 순진={naive(10):.3f}, 참값={sol.sol(10)[0]:.3f}, 오차={abs(naive(10)-sol.sol(10)[0]):.3f}")
print(f"t=40       : 순진={naive(40):.3f}, 참값={sol.sol(40)[0]:.3f}, 오차={abs(naive(40)-sol.sol(40)[0]):.3f}")
```

수치 참값은 진폭 $\lesssim 1$ 로 유계인데(에너지 보존), 순진한 해는 가짜 포락선 $\pm(1+\tfrac38\epsilon t)$ 를 따라 부푼다. 오차는 $t\sim1/\epsilon = 10$ 부터 급증한다 — *위상 어긋남*이 진폭 차이로 증폭되기 때문. $\square$

### 실험 2 — 유효성 경계가 $1/\epsilon$ 으로 스케일함을 측정

```python
import numpy as np
from scipy.integrate import solve_ivp

def naive_factory(eps):
    return lambda t: np.cos(t) + eps*(-3/8*t*np.sin(t) + (np.cos(3*t)-np.cos(t))/32)

def t_break(eps, thresh=0.1):
    """순진한 해와 수치 참값의 오차가 thresh 를 처음 넘는 시각."""
    naive = naive_factory(eps)
    def duff(t, s):
        x, v = s; return [v, -x - eps*x**3]
    T = 30/eps
    sol = solve_ivp(duff, [0, T], [1, 0], rtol=1e-10, atol=1e-12,
                    dense_output=True, max_step=0.05)
    ts = np.linspace(0, T, 20000)
    err = np.abs(naive(ts) - sol.sol(ts)[0])
    idx = np.argmax(err > thresh)
    return ts[idx] if err[idx] > thresh else np.nan

print("ε        t_break     ε·t_break  (≈ 상수 ⇒ t_break ~ 1/ε)")
for eps in [0.2, 0.1, 0.05, 0.025]:
    tb = t_break(eps)
    print(f"{eps:<8} {tb:<10.2f}  {eps*tb:.3f}")
```

$\epsilon$ 을 절반으로 줄일 때마다 붕괴 시각 $t_{\text{break}}$ 이 약 2배로 늘어나고, 곱 $\epsilon\cdot t_{\text{break}}$ 가 거의 *상수*로 유지된다 — 곧 $t_{\text{break}} \sim 1/\epsilon$ 임이 수치로 확정된다. (2)의 예측이 측정으로 검증된다. $\square$

### 실험 3 — 영년항 = 진동수 이동의 Taylor 흔적임을 보이기

```python
import numpy as np
import matplotlib.pyplot as plt

eps = 0.1
t = np.linspace(0, 60, 4000)

omega = 1 + 3/8*eps                       # 보정된 진동수 (Ch2-05)
shifted = np.cos(omega*t)                 # 진짜 해의 핵심 (유계!)
naive_sec = np.cos(t) - 3/8*eps*t*np.sin(t)  # 영년항 포함 순진한 해

plt.figure(figsize=(11, 4.5))
plt.plot(t, shifted, 'k', lw=1.2, label=r'$\cos((1+\frac38\epsilon)t)$ — 진동수 이동 (유계)')
plt.plot(t, naive_sec, 'r--', lw=1, label=r'$\cos t - \frac38\epsilon\, t\sin t$ — 영년항 (발산)')
plt.axvline(1/eps, color='g', ls=':', label='t ~ 1/ε')
plt.xlabel('t'); plt.ylabel('x'); plt.legend(); plt.grid(alpha=.3)
plt.title('영년항은 진동수 이동의 1차 Taylor 항 — t≪1/ε 에서만 일치')
plt.tight_layout(); plt.show()

# 두 곡선의 차이가 O(ε²t²) 인지 확인
for tv in [5, 10, 20, 40]:
    sh = np.cos(omega*tv)
    nv = np.cos(tv) - 3/8*eps*tv*np.sin(tv)
    print(f"t={tv:>3}: |유동수이동 - 영년항| = {abs(sh-nv):.4f}  (~ (3ε t/8)²/2 = {(3/8*eps*tv)**2/2:.4f})")
```

두 곡선은 $t \ll 1/\epsilon$ 에서 겹치고, 그 차이가 $\sim\tfrac12(\tfrac38\epsilon t)^2$ (다음 Taylor 항)로 자란다 — 영년항이 진동수 이동의 *1차 절단*임을 정량 확인. 진짜 해(진동수 이동)는 유계, 그 Taylor 절단(영년항)이 발산. $\square$

---

## 🧪 실험·관측 증거

- **위상 어긋남의 직접 측정.** 실험 1·2 가 보여주듯, 순진한 섭동해와 수치 참값의 오차는 *진폭 차이가 아니라 위상 어긋남*에서 온다. $t\sim1/\epsilon$ 에서 누적 위상 $\tfrac38\epsilon t \sim O(1)$ 라디안 → 두 진동이 어긋나기 시작. 이는 실측 가능한 정량 신호다.
- **진폭 의존 주기 — 진동수 이동의 실측.** 비등시 진자·Duffing 진동자의 주기를 진폭별로 측정하면 $T(a) \approx 2\pi(1 - \tfrac38\epsilon a^2)$ (hardening, $\epsilon>0$). 이 *진짜* 진동수 이동이 영년항이 위장하던 물리다. 영년항 계수 $\tfrac38$ 과 진동수 이동 계수가 같은 값임이 핵심 증거.
- **양자 공명 전이 — 영년 성장의 양자판.** 2준위계에 공명 ($\omega=\omega_{fi}$) 섭동을 걸면 1차 시간 의존 섭동론에서 전이 확률이 $\propto t^2$ 로 자란다(영년 성장). 이는 확률 보존($\leq1$)과 모순 → Rabi 진동으로 *재합산*해야 유계. 영년항 문제의 양자적 평행 사례.
- **천체역학.** 행성 운동의 일부 secular 항(근일점 세차 등)은 *진짜* 세속 운동이고, 일부는 형식적 가짜다. 평균화·정준 변환(다중 스케일의 사촌)으로 둘을 분리한 것이 라그랑주·라플라스의 업적.

공통 교훈: **영년항의 발산은 형식적이지만, 그것이 인코딩한 진동수/위상 이동은 실측 가능한 진짜 물리다.**

---

## 🔬 경계

영년항이 정규 섭동을 깨뜨리는 **구체적 경계**:

**경계 1 — 유효성 지평선 $t \sim 1/\epsilon$.** 영년항 $-\tfrac38\epsilon t\sin t$ 의 크기가 0차 $\cos t$ 와 비등해지는 시각. **구체적 실패:** $\epsilon=0.1$ 에서 $t\approx10$ 부터 순진한 해가 참값과 위상이 어긋나고 오차가 급증(실험 1·2). $\epsilon$ 을 줄여도 *비례해서 미뤄질 뿐* 결코 사라지지 않는다 — 균등 타당성의 원리적 부재.

**경계 2 — 차수가 악화시킴.** $n$ 차 영년항 $\propto t^n$. **구체적 실패:** 2차 섭동해는 $\propto t^2$ 로 더 빨리 발산. "더 많은 항" 이 장시간 예측을 *개선하지 못하고 악화*시키는 명백한 반례 — 직관의 함정 2의 정량적 증거.

**경계 3 — 위상 오차의 $O(1)$ 누적.** **구체적 실패:** 누적 위상 $\Delta\phi = (\omega-1)t = \tfrac38\epsilon t$ 가 $O(1)$ 라디안에 도달하는 $t \sim 1/\epsilon$ 에서 순진한 해와 참값이 *반주기까지* 어긋난다(실험 3). 진폭은 옳아도 위상이 틀리면 시계열 예측은 완전히 무효.

**처방의 위치.** 이 모든 붕괴는 *"진동수 이동을 진동수에 반영하지 않고 진폭에 떠넘긴"* 한 가지 실수에서 온다. 처방: (a) **Poincaré–Lindstedt** — 진동수 자체를 $\omega = 1 + \epsilon\omega_1 + \cdots$ 로 전개하고 $\omega_1 = \tfrac38$ 을 *영년항 제거 조건*으로 결정. (b) **다중 스케일** — 느린 시간 $T=\epsilon t$ 를 도입해 진폭·위상의 느린 방정식을 세우고 영년항을 가용성 조건으로 제거. 둘 다 **근사가 깨지는 곳(영년항)에 있는 새 방법**이다 — Ch2-05.

---

## 🧬 횡단 원리

- **공명 = 영년 성장.** "좌변 연산자의 영공간(kernel)과 겹치는 forcing → 선형(또는 거듭제곱) 성장." 강제 진동 공명, 양자 공명 전이($\propto t^2$ → Fermi 황금률), 천체 세속 운동이 모두 같은 구조. 영년항은 공명의 시간 영역 서명이다.
- **가용성 조건(Fredholm).** 영년항을 제거하는 조건 = 우변이 동차해와 직교 = Fredholm 가용성 조건. 이 조건이 *진폭·위상의 느린 동역학*을 결정한다(Ch2-05). 분기 이론, 비선형 모드 결합, 양자 축퇴 분해에서 반복.
- **재규격화의 원형.** "발산하는 매개변수(진동수)를 차수별로 재정의해 발산을 흡수" 는 재규격화(Ch7)의 본질 — 영년항 흡수가 그 가장 단순한 사례다. $t\sim1/\epsilon$ 의 유효성 경계는 cutoff 의 시간 버전.
- **시간 스케일 분리.** 영년항은 "빠른 진동($t$)" 과 "느린 변조($\epsilon t$)" 가 섞였다는 신호. 명시적 분리($T=\epsilon t$)가 처방 — 평균화 방법(method of averaging)의 토대.

---

## 🪜 창발

- **L1 진동·혼돈.** 영년항 제거가 낳는 느린 진폭·위상 방정식이 약한 비선형 진동의 *느린 동역학*이다. 여러 모드의 공명이 겹치면(Chirikov) KAM 토러스가 부서지고 *혼돈*이 창발한다 — 통제 못 한 영년 성장의 거시적 귀결.
- **L1 자기진동.** van der Pol 진동자($\ddot x - \epsilon(1-x^2)\dot x + x=0$)에서 영년항 제거가 *극한 주기 궤도*(limit cycle)의 진폭을 결정한다 — 영년항이 창발 구조를 *예측*한다.
- **L3 양자.** 공명 전이의 $\propto t^2$ 영년 성장이 Rabi 진동·Fermi 황금률로 재합산된다. 비조화 진동자의 발산 점근급수(Bender–Wu)는 영년항의 양자적 친척 — 그 발산이 비섭동 인스탄톤을 가린다.
- **재규격화군(L2·Ch7).** 영년항(시간) ↔ 로그 발산(에너지) 의 대응. 둘 다 매개변수의 스케일 의존성을 재정의해 흡수 — RG 방정식의 원형.

**영년항은 "정규 섭동의 실패" 이지만, 그 실패를 통제하는 가용성 조건이 위 레이어의 느린 동역학·혼돈·재규격화를 *낳는다*.**

---

## 📐 예측·반증

**예측 1.** 순진한 Duffing 섭동해의 진폭은 $\propto(1 + \tfrac38\epsilon t)$ 로 가짜 발산하나, 수치 참값은 에너지 보존으로 유계($|x|\leq a\sqrt{1+O(\epsilon)}$). → 실험 1 에서 두 거동의 분기를 확인. 수치해가 발산하면 코드 오류(보존계는 발산 불가).

**예측 2.** 유효성 붕괴 시각은 $t_{\text{break}} \sim 1/\epsilon$, 곧 $\epsilon\cdot t_{\text{break}} \approx$ 상수. → 실험 2 에서 $\epsilon$ 을 4배 변화시켜 $t_{\text{break}}$ 가 반비례하는지 측정(반증 가능).

**예측 3.** 영년항은 진동수 이동 $\omega = 1+\tfrac38\epsilon a^2$ 의 1차 Taylor 항이다. → $\cos(\omega t)$ 와 영년항 해의 차이가 $\sim\tfrac12(\tfrac38\epsilon t)^2$ 로 자라는지 확인(실험 3). 일치하지 않으면 진동수 이동 계수 $\tfrac38$ 이 틀린 것.

**반증 가능성.** "정규 섭동은 영년항에도 불구하고 장시간에 유효" 라는 주장은, (a) 보존계에서 진폭 발산은 비물리적이고, (b) $t\sim1/\epsilon$ 에서 위상이 $O(1)$ 라디안 어긋나며, (c) $\epsilon$ 을 줄여도 경계가 비례 이동할 뿐 사라지지 않음으로 반증된다.

---

## 🤔 다음 질문

영년항의 파국을 못 박았다: 공명 forcing → $t\sin t$ → 가짜 진폭 발산 → $t\sim1/\epsilon$ 유효성 붕괴 → 그 정체는 위장된 *위상 오차*이고, 진짜 물리는 *진동수 이동* $\omega = 1+\tfrac38\epsilon a^2$ 다.

진단이 곧 처방을 가리킨다. 진동수가 이동했는데 진동수 $1$ 로 전개했으니 틀린 것이라면, **진동수 자체를 전개하면** 된다. 두 가지 길:

1. **Poincaré–Lindstedt.** $\omega = 1 + \epsilon\omega_1 + \cdots$ 로 두고, 변수를 $\tau = \omega t$ 로 늘려 전개한다. 각 차수에서 *영년항이 생기지 않을 조건*이 $\omega_1$ 을 결정한다 — $\omega_1 = \tfrac38$.
2. **다중 스케일.** 빠른 시간 $t$ 와 느린 시간 $T = \epsilon t$ 를 *독립 변수*로 도입한다. 영년항 제거(가용성 조건)가 진폭·위상의 *느린* 방정식을 준다.

둘 다 유계해를 회복하고 수치 참값과 장시간까지 일치한다. 다음 문서 Ch2-05 가 이 두 방법을 sympy 로 유도하고 scipy 로 검증하며, 영년항이 *없는* 섭동의 모범을 보인다.

> 다음 질문: 진동수를 *어떻게* 차수별로 보정하면 영년항이 사라지고, 그 보정 조건(가용성)은 *왜* $\omega_1 = \tfrac38$ 을 강제하는가?

---

🧩 **Principle** — 무차원 소수 $\epsilon$ 에 대한 순진한 전개에서 공명항은 영년항 $-\tfrac38\epsilon t\sin t$ 를 낳는데, 이는 진동수 이동 $\omega=1+\tfrac38\epsilon a^2$ 의 1차 Taylor 흔적이다; 진폭 발산은 위장된 위상 오차.

🔬 **Boundary** — 유효성은 $t\sim1/\epsilon$ 에서 붕괴(보정이 0차와 비등); 차수를 높이면 $t^n$ 으로 더 빨리 발산; 위상 오차가 $O(1)$ 라디안 누적되면 시계열 예측 무효.

🪜 **Emergence** — 영년항 제거(가용성 조건) → L1 느린 진폭·위상 동역학·극한주기·KAM·혼돈; 양자판 $\propto t^2$ → Rabi·Fermi 황금률; 시간 영년 ↔ 에너지 로그 → RG.

## 🤔 연습문제

### 문제 1 (기초)
순진한 Duffing 섭동해 $x = \cos t - \tfrac38\epsilon t\sin t + \cdots$ 의 포락선을 구하고, $\epsilon=0.05$ 일 때 진폭이 0차 대비 10% 커지는 시각을 추정하라.

<details><summary>해설</summary>

$\cos t - \tfrac38\epsilon t\sin t$ 를 $R(t)\cos(t+\phi)$ 형태로 보면, 두 직교 성분 $\cos t$ (계수 1)와 $\sin t$ (계수 $-\tfrac38\epsilon t$)의 합이므로 포락선

$$R(t) = \sqrt{1 + \big(\tfrac38\epsilon t\big)^2} \approx 1 + \tfrac12\big(\tfrac38\epsilon t\big)^2 \quad(\text{작은 }t).$$

엄밀히는 영년항이 *위상*에 들어가지만, 순진한 해의 형식적 포락선은 위와 같이 자란다. 진폭이 10% 커지려면 $R=1.1$:

$$\big(\tfrac38\epsilon t\big)^2 \approx 0.2 \Rightarrow \tfrac38\epsilon t \approx 0.45 \Rightarrow t \approx \frac{0.45}{0.375\times0.05} = 24.$$

또는 더 거친 추정 $\tfrac38\epsilon t \sim 0.1 \Rightarrow t \sim \frac{0.1}{0.01875}\approx 5.3$ (선형 항 기준). 어느 쪽이든 $t \sim O(1/\epsilon) = O(20)$ 스케일 — 유효성 경계 $t\sim1/\epsilon=20$ 과 일치. 핵심: 진폭 이탈 시각이 $1/\epsilon$ 스케일임을 확인. $\square$
</details>

### 문제 2 (심화)
$\cos(\omega t)$ 를 $\omega = 1+\delta$ 로 Taylor 전개해 영년항이 *진동수 이동의 1차 항*임을 보이고, 2차 영년항($\propto t^2$)이 어떻게 나오는지 밝혀라.

<details><summary>해설</summary>

$\cos((1+\delta)t) = \cos(t + \delta t)$. $\delta t$ 에 대해 전개:

$$\cos(t+\delta t) = \cos t\cos(\delta t) - \sin t\sin(\delta t).$$

$\cos(\delta t) = 1 - \tfrac12(\delta t)^2 + \cdots$, $\sin(\delta t) = \delta t - \tfrac16(\delta t)^3 + \cdots$. 따라서

$$\cos((1+\delta)t) = \cos t - \underbrace{\delta t\sin t}_{\text{1차 영년}} - \underbrace{\tfrac12(\delta t)^2\cos t}_{\text{2차 영년}} + O((\delta t)^3).$$

$\delta = \tfrac38\epsilon$ 이면:
- 1차 영년항 $-\tfrac38\epsilon t\sin t$ — Duffing 1차 섭동해의 영년항과 정확히 일치 ✓.
- 2차 영년항 $-\tfrac12(\tfrac38\epsilon)^2 t^2\cos t \propto \epsilon^2 t^2$ — Duffing 2차 섭동해에서 나오는 $t^2$ 영년항의 기원.

**교훈:** 정규 섭동의 모든 차수 영년항 $\propto(\delta t)^n$ 은 $\cos(\omega t)$ 를 $\delta t$ 로 Taylor 전개한 항들이다. 무한히 더하면 $\cos(\omega t)$ 로 *재합산*되어 유계 — 하지만 유한 절단에서는 발산. 이것이 영년항이 "가짜" 인 정확한 이유다. 진동수를 전개에 *처음부터* 넣으면(Poincaré–Lindstedt) 영년항이 *원천 차단*된다. $\square$
</details>

### 문제 3 (논문 비평)
어느 천체역학 논문이 위성 궤도를 단순 섭동 전개로 계산해 "근지점 인수가 시간에 비례해 증가" 한다고 보고하며 장기 궤도 붕괴를 예측한다. 영년항 관점에서 이 결론을 검증·비판하라.

<details><summary>해설</summary>

**핵심 질문: 그 선형 성장은 진짜 세속 운동인가, 형식적 영년항인가?**

(1) **둘을 구분해야 한다.** 궤도 요소의 secular 변화에는 두 종류가 있다. (a) *진짜 세속 운동* — 평균화 후에도 살아남는 항(예: $J_2$ 에 의한 근지점 세차). 이것은 물리적이고 측정 가능. (b) *형식적 영년항* — 보존량(에너지·각운동량)이 명령하는 유계 거동을 단순 전개가 위장한 가짜 발산. Duffing 의 $t\sin t$ 와 같은 종류.

(2) **검증 절차.** 논문이 *보존량을 점검했는가?* 보존되는 작용 변수(action)나 에너지가 있다면, 그 켤레 요소의 무한 선형 성장은 *비물리적*일 가능성이 높다 — 평균화(다중 스케일/정준 변환)로 제거되어야 할 형식적 항. 반대로 소산이나 외부 토크(대기 항력, $J_2$)가 있으면 진짜 세속 운동.

(3) **방법론 비판.** 단순 섭동 전개는 영년항 때문에 $t\sim1/\epsilon$ 에서 깨진다. "장기 궤도 붕괴" 예측은 *그 유효 시간을 넘어선* 외삽이므로, 단순 전개만으로는 정당화 불가. 올바른 도구는 평균화 방법(method of averaging)·다중 스케일·정준 섭동(Lie 변환)으로, 형식적 영년항을 제거하고 *진짜* 느린 동역학만 남긴다.

(4) **결론.** "근지점 인수가 선형 증가 → 궤도 붕괴" 는, 그 성장이 (a) 보존 법칙과 모순되지 않고 (b) 평균화 후에도 살아남는 진짜 세속 항임을 *증명한 경우에만* 유효하다. 그렇지 않으면 영년항을 물리로 오독한 것 — Duffing 보존계에서 진폭 발산을 불안정으로 오독하는 것과 같은 오류. $\square$
</details>

---
<div align="center">

[◀ 이전: 미분방정식 섭동(Duffing)](03-ode-perturbation-duffing.md) · [📚 README](../README.md) · [다음: 다중 스케일 ▶](05-multiple-scales.md)

</div>

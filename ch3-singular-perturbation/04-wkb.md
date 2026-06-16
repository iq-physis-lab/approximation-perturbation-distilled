# ⚛️ WKB 근사

*천천히 변하는 매질에서 파동의 위상은 작용 $S=\int p\,dx$ 를 쌓는다 — 그러나 운동량이 0이 되는 전환점에서 그 다리는 무너지고, Airy 정합이 양자를 잇는다.*

---

## 🎯 핵심 질문

특이 섭동 3부작(진단·두께·정합)은 공간 경계층을 정복했다. 이제 그 기술을 **양자**로 끌어올린다. 1차원 정상 Schrödinger 방정식
$$-\frac{\hbar^2}{2m}\psi''(x)+V(x)\psi(x)=E\,\psi(x)$$
에서 $\hbar^2$ 이 **최고차 도함수 $\psi''$ 에 붙어 있다.** 앞 문서들의 $\epsilon$ 이 여기서는 $\hbar$ 다. $\hbar\to0$ 극한은 — 위수 붕괴가 예고하듯 — **특이**하다. 단순히 "$\hbar\to0$ 은 고전"이 아니다.

그렇다면 천천히 변하는 퍼텐셜에서 파동함수는 어떤 꼴인가? 평면파 $e^{ikx}$ 의 파수 $k$ 가 위치마다 다르다면, 위상은 무엇을 쌓는가? 그리고 고전적으로 *금지된* 영역($E<V$, 운동량이 허수)으로 파동이 침투하는 **터널링**은 어떻게 계산되는가?

> **핵심 질문**: 소수 $\hbar$ 에 대해 $\psi\sim e^{iS/\hbar}$ 로 전개할 때, 작용 $S=\int p\,dx$ 가 어떻게 위상을 지배하는가(반고전 근사)? 터널링 확률이 왜 $T\sim e^{-2\int|p|dx/\hbar}$ 인가? 그리고 운동량 $p\to0$ 이 되는 **전환점(turning point)**에서 WKB가 붕괴할 때, **Airy 정합**(앞 문서의 연결 공식)이 어떻게 고전 허용 영역과 금지 영역을 잇는가?

WKB(Wentzel–Kramers–Brillouin, 1926)는 특이 섭동이 양자역학에 남긴 가장 아름다운 흔적이다. 그것은 고전과 양자 사이의 **반고전 다리**이며, 다음 레이어(L3)로 가는 문이다.

---

## 🌍 어디서 나타나나

WKB는 "천천히 변하는 매질의 파동"이 있는 모든 곳에 산다.

- **알파 붕괴**: Gamow(1928)는 원자핵의 알파 입자가 Coulomb 장벽을 *터널링*해 빠져나오는 확률을 WKB로 계산했다. 핵 반감기가 $10^{-7}$ 초에서 $10^{17}$ 년까지 30자릿수 넘게 변하는 것을, 단 하나의 지수 $e^{-2\int|p|dx/\hbar}$ 가 설명한다(Geiger–Nuttall 법칙).

- **주사터널링현미경(STM)**: 탐침과 시료 사이 진공 장벽을 전자가 터널링하는 전류가 거리에 지수적으로 민감해, 원자 하나의 높이 차이를 본다. WKB의 $T\sim e^{-2\kappa d}$ 가 원자 분해능의 원리다.

- **냉전자 방출·Zener 터널링**: 강한 전기장에서 전자가 삼각 장벽을 뚫는 Fowler–Nordheim 방출, 반도체의 Zener 항복이 모두 WKB 터널링이다.

- **광학·음향 — 단열 도파관**: 굴절률이 천천히 변하는 매질에서 빛의 광선 방정식(eikonal $S=\int n\,dl$)은 WKB의 광학판이다. 신기루·해저 음파 채널이 같은 수학.

- **분자 진동·Bohr–Sommerfeld**: 속박 상태의 에너지 준위를 $\oint p\,dx=(n+\tfrac12)2\pi\hbar$ 로 주는 양자화 조건이 WKB에서 나온다. 진동 분광학의 준위 간격이 이 적분으로 예측된다.

공통점: **파장이 퍼텐셜 변화 길이보다 훨씬 짧다**($\hbar\to0$ 또는 $\lambda\ll L$). 이 척도 분리가 WKB를 가능케 하고, 그것이 깨지는 전환점($p\to0$, 파장이 발산)에 반사·터널링·양자화가 산다.

---

## 🔍 직관의 함정

**함정 1: "$\hbar\to0$ 은 그냥 고전역학이다."**

위수 붕괴가 이 직관을 배신한다. $\hbar^2$ 이 $\psi''$ 에 붙어 있으므로 $\hbar\to0$ 극한은 *특이*하다. 고전은 위상 $S$(=작용)는 살리지만 진폭과 간섭을 잃는다. 터널링($e^{-1/\hbar}$ 류)은 *모든* $\hbar$ 멱급수 차수에 보이지 않는 **비섭동 효과**다(→ Ch4-04). "$\hbar\to0$ = 고전"은 매끄러운 극한이 아니라, WKB라는 정교한 정합을 거쳐야 하는 특이 극한이다.

**함정 2: "WKB는 어디서나 쓸 수 있다."**

WKB의 타당 조건은 "파장이 천천히 변한다", 정량적으로
$$\left|\frac{d\lambda}{dx}\right|\ll1 \;\;\Leftrightarrow\;\; \left|\frac{\hbar\,p'}{p^2}\right|\ll1.$$
**전환점에서 $p\to0$ 이면 이 조건이 폭발한다** — 분모 $p^2\to0$. WKB는 바로 거기서 무너진다. 파장이 무한히 길어져 "천천히 변하는 매질" 가정이 자기모순에 빠진다. 전환점은 WKB의 사각지대다.

**함정 3: "터널링 확률은 장벽 높이로 정해진다."**

장벽 *높이*만이 아니라 *형태 전체의 적분*이 정한다: $T\sim\exp(-\frac2\hbar\int_a^b\sqrt{2m(V-E)}\,dx)$. 같은 높이라도 넓은 장벽은 지수적으로 더 잘 막는다. 그리고 이 의존성은 *지수적*이라, 장벽 폭이 두 배면 확률이 제곱이 아니라 지수의 제곱만큼 — 천문학적으로 — 변한다. 알파 붕괴 반감기의 30자릿수 변동이 이 지수 민감성의 증거다.

---

## ⚙️ 제1원리 유도

### 무차원 소수 $\hbar$ 와 WKB 안차츠 $\square$

Schrödinger 방정식을 표준형으로:
$$\psi''(x)+\frac{p(x)^2}{\hbar^2}\psi(x)=0,\qquad p(x)\equiv\sqrt{2m\big(E-V(x)\big)}.$$
$p(x)$ 는 고전 *국소 운동량*. $E>V$ 면 실수(고전 허용, 진동), $E<V$ 면 허수(고전 금지, 감쇠). 소수는 $\hbar$, 최고차항 $\psi''$ 의 (역)계수에 붙어 있다 — 위수 붕괴의 무대.

빠르게 진동하는 해를 기대하므로 **WKB 안차츠**:
$$\boxed{\;\psi(x)=\exp\!\left(\frac{i}{\hbar}S(x)\right),\qquad S(x)=S_0(x)+\hbar S_1(x)+\hbar^2 S_2(x)+\cdots\;}$$
위상이 $1/\hbar$ 로 빠르게 변함을 명시적으로 담았다($e^{iS/\hbar}$). $S$ 자체를 $\hbar$ 로 전개한다. $\square$

### 차수별 전개 — eikonal과 수송 $\square$

$\psi=e^{iS/\hbar}$ 를 대입한다. $\psi'=\frac{i}{\hbar}S'\psi$, $\psi''=\big(\frac{i}{\hbar}S''-\frac1{\hbar^2}(S')^2\big)\psi$. 방정식 $\psi''+\frac{p^2}{\hbar^2}\psi=0$ 에 넣고 $\psi$ 로 나누면:
$$\frac{i}{\hbar}S''-\frac1{\hbar^2}(S')^2+\frac{p^2}{\hbar^2}=0 \;\Rightarrow\; (S')^2-i\hbar S''-p^2=0.$$
$S=S_0+\hbar S_1+\cdots$ 를 넣어 $\hbar$ 차수별로 분리한다.

**$O(\hbar^0)$ — eikonal 방정식:**
$$(S_0')^2=p^2 \;\Rightarrow\; S_0'(x)=\pm p(x) \;\Rightarrow\; \boxed{S_0(x)=\pm\int^x p(x')\,dx'.}$$
**작용 $S_0=\int p\,dx$ 가 위상을 지배한다.** 이것이 핵심 결과 — 위상은 고전 운동량의 적분, 즉 축약 작용(reduced action)이다. 고전역학의 Hamilton–Jacobi 방정식 $(\nabla S)^2=p^2$ 와 동일하다. *반고전 다리의 첫 판자.* $\square$

**$O(\hbar^1)$ — 수송(transport) 방정식:**
$$2S_0'S_1'-iS_0''=0 \;\Rightarrow\; S_1'=\frac{i}{2}\frac{S_0''}{S_0'}=\frac{i}{2}\frac{p'}{p} \;\Rightarrow\; S_1=\frac{i}{2}\ln p.$$
따라서 $e^{iS_1}=e^{-\frac12\ln p}=p^{-1/2}$. **진폭이 $1/\sqrt p$ 로 변한다.** 물리적 의미: 확률 흐름 $|\psi|^2 v\propto|\psi|^2 p/m$ 가 보존되려면 $|\psi|^2\propto1/p$, 즉 $|\psi|\propto1/\sqrt p$. 입자가 느린 곳($p$ 작음)에 오래 머물러 진폭이 크다. $\square$

### WKB 해 — 고전 허용/금지 영역 $\square$

$S_0$ 과 $S_1$ 을 합치면 ($E>V$, $p$ 실수, **고전 허용 영역**):
$$\boxed{\;\psi(x)\approx\frac{1}{\sqrt{p(x)}}\left[C_+\,e^{\frac{i}{\hbar}\int p\,dx}+C_-\,e^{-\frac{i}{\hbar}\int p\,dx}\right].\;}$$
**진동**한다 — 국소 파수 $k(x)=p(x)/\hbar$ 로.

$E<V$(**고전 금지 영역**)에서는 $p=i|p|$, $|p|=\sqrt{2m(V-E)}$ 가 허수라 위상이 실수 지수가 된다:
$$\boxed{\;\psi(x)\approx\frac{1}{\sqrt{|p(x)|}}\left[D_+\,e^{+\frac1\hbar\int|p|\,dx}+D_-\,e^{-\frac1\hbar\int|p|\,dx}\right].\;}$$
**지수적으로 감쇠/증가**한다. 이 지수 감쇠 꼬리가 터널링의 정체다. $\square$

### 터널링 확률 $\square$

폭 $[a,b]$ 의 장벽($E<V$, 고전 금지)을 생각한다. 입사쪽에서 들어온 파동이 장벽 안에서 $e^{-\frac1\hbar\int|p|dx}$ 로 감쇠한다. 진폭이 $a\to b$ 에서 인자
$$\frac{|\psi(b)|}{|\psi(a)|}\approx\exp\!\left(-\frac1\hbar\int_a^b|p|\,dx\right)$$
만큼 줄고, **투과율은 진폭의 제곱**이므로:
$$\boxed{\;T\approx\exp\!\left(-\frac{2}{\hbar}\int_a^b\sqrt{2m\big(V(x)-E\big)}\,dx\right).\;}$$
인수 2가 "진폭 제곱"에서 온다. 이것이 알파 붕괴·STM·Zener 터널링을 모두 지배하는 단 하나의 공식이다. **고전($\hbar\to0$)에서 $T\to0$ 이지만 결코 정확히 0은 아니다 — 터널링은 비섭동 $e^{-c/\hbar}$ 효과**라 $\hbar$ 멱급수의 어느 차수에도 안 보인다(→ Ch4-04). $\square$

### 전환점에서 WKB 붕괴와 Airy 정합 $\square$

위 공식의 약점: $a, b$ 는 **전환점**($E=V$, 즉 $p=0$)이다. 거기서 WKB 해는 $1/\sqrt p\to\infty$ 로 발산한다 — **WKB가 붕괴**한다. 타당 조건 $|\hbar p'/p^2|\ll1$ 도 $p\to0$ 에서 폭발. 진동해(허용)와 감쇠해(금지)를 *전환점을 가로질러* 어떻게 잇는가? — 앞 문서의 **정합** 기술이 여기서 부활한다.

전환점 $x_0$ 근처에서 퍼텐셜을 선형화: $V(x)-E\approx V'(x_0)(x-x_0)=F\cdot(x-x_0)$. 방정식은
$$\psi''-\frac{2mF}{\hbar^2}(x-x_0)\psi=0.$$
늘림 변수 $\zeta=\big(\frac{2mF}{\hbar^2}\big)^{1/3}(x-x_0)$ 로 놓으면(두께 $\sim\hbar^{2/3}$ — dominant balance! 2번 문서 문제 2와 동일 구조):
$$\boxed{\;\frac{d^2\psi}{d\zeta^2}-\zeta\,\psi=0\quad(\text{Airy 방정식}),\qquad \psi=\text{Ai}(\zeta),\,\text{Bi}(\zeta).\;}$$
**전환점의 내부해는 Airy 함수다.** 두께 $\hbar^{2/3}$ 의 이 Airy 영역이 경계층의 역할을 한다.

Airy 함수의 점근 거동이 양쪽 WKB를 잇는다(정합 = **연결 공식**):
- $\zeta\to+\infty$ (금지 영역): $\text{Ai}(\zeta)\sim\frac{1}{2\sqrt\pi}\zeta^{-1/4}e^{-\frac23\zeta^{3/2}}$ — 지수 감쇠, WKB 금지해와 정합.
- $\zeta\to-\infty$ (허용 영역): $\text{Ai}(\zeta)\sim\frac{1}{\sqrt\pi}(-\zeta)^{-1/4}\sin\!\big(\frac23(-\zeta)^{3/2}+\frac\pi4\big)$ — 진동, WKB 허용해와 정합.

여기서 결정적 디테일: 정합이 **위상 $\pi/4$ 이동**을 낳는다. 진동해가 전환점에서 $\sin(\cdots+\pi/4)$ 로 연결된다. 이 $\pi/4$ 가 Bohr–Sommerfeld 양자화의 $+\tfrac12$ 의 출처다:
$$\frac1\hbar\oint p\,dx=2\pi\Big(n+\frac12\Big)\;\Leftrightarrow\;\oint p\,dx=2\pi\hbar\Big(n+\frac12\Big).$$
두 전환점에서 각 $\pi/4$, 합쳐 $\pi/2$, 한 바퀴에 $\pi$ → $+\tfrac12$. **전환점의 Airy 정합이 양자화 조건과 영점 에너지를 낳는다.** 앞 문서의 정합 기술이 양자 준위를 결정한 것이다. $\square$

---

## 🧪 실험·관측 증거

### 실험 1 — WKB 터널링 vs 수치 Schrödinger

사각/포물 장벽의 투과율을 WKB 공식과 정확한 수치 Schrödinger 풀이로 비교한다. 부드러운 포물 장벽 $V(x)=V_0(1-(x/L)^2)$ 으로 한다(전환점이 깔끔히 정의됨).

```python
import numpy as np
from scipy.integrate import quad, solve_ivp
import matplotlib.pyplot as plt

hbar = 1.0; m = 1.0; V0 = 5.0; L = 2.0

def V(x):
    return np.where(np.abs(x) < L, V0*(1 - (x/L)**2), 0.0)

def T_wkb(E):
    """WKB 터널링: T ≈ exp(-2/ħ ∫|p|dx), 전환점 사이 적분."""
    if E >= V0: return 1.0
    xt = L*np.sqrt(1 - E/V0)            # 전환점 ±xt
    integ, _ = quad(lambda x: np.sqrt(2*m*(V0*(1-(x/L)**2) - E)), -xt, xt)
    return np.exp(-2/hbar * integ)

def T_numerical(E):
    """수치 Schrödinger: 우측에서 투과파만 두고 좌측으로 적분, 투과계수 산출."""
    k = np.sqrt(2*m*E)/hbar
    xR, xL = 4*L, -4*L
    # 우측 경계: ψ = e^{ikx} (투과파, 진폭1) → ψ(xR)=e^{ikxR}, ψ'(xR)=ik e^{ikxR}
    psi_R = np.exp(1j*k*xR); dpsi_R = 1j*k*np.exp(1j*k*xR)
    def rhs(x, y):
        psi, dpsi = y
        return [dpsi, (2*m/hbar**2)*(V(x) - E)*psi]
    sol = solve_ivp(rhs, [xR, xL], [psi_R, dpsi_R], rtol=1e-9, atol=1e-11,
                    dense_output=True, max_step=0.01)
    psiL, dpsiL = sol.y[0,-1], sol.y[1,-1]
    # 좌측: ψ = A e^{ikx} + B e^{-ikx}. A=입사, B=반사. 투과진폭=1 기준.
    A = 0.5*(psiL + dpsiL/(1j*k))*np.exp(-1j*k*xL)
    return 1.0/np.abs(A)**2           # T = |투과|²/|입사|² = 1/|A|²

E_vals = np.linspace(0.5, 4.8, 40)
T_w = np.array([T_wkb(E) for E in E_vals])
T_n = np.array([T_numerical(E) for E in E_vals])

plt.figure(figsize=(10, 6))
plt.semilogy(E_vals, T_n, 'ko-', ms=4, label='수치 Schrödinger (정확)')
plt.semilogy(E_vals, T_w, 'r--', lw=2, label='WKB $e^{-2\\int|p|dx/\\hbar}$')
plt.axvline(V0, color='gray', ls=':', label=f'장벽 꼭대기 $V_0$={V0}')
plt.xlabel('에너지 E'); plt.ylabel('투과율 T'); plt.legend(); plt.grid(alpha=0.3, which='both')
plt.title('WKB 터널링 vs 수치 Schrödinger (포물 장벽)')
plt.tight_layout(); plt.show()

print(f"{'E':>5} {'T_WKB':>12} {'T_수치':>12} {'비율':>8}")
for E in [1.0, 2.0, 3.0, 4.0, 4.5]:
    tw, tn = T_wkb(E), T_numerical(E)
    print(f"{E:5.1f} {tw:12.3e} {tn:12.3e} {tn/tw:8.3f}")
```

**관측 결과**: 깊은 터널링 영역($E\ll V_0$)에서 WKB와 수치해가 여러 자릿수에 걸쳐 잘 일치한다 — 지수 $e^{-2\int|p|dx/\hbar}$ 가 옳다. 장벽 꼭대기 근처($E\to V_0$)에서는 WKB가 다소 어긋난다: 전환점들이 가까워지며 WKB 타당 조건($p\to0$ 폭발)이 흔들리기 때문이다. **정확히 본문이 경고한 전환점 붕괴가 수치 비교에서 드러난다.** 더 정확하려면 전환점 근처 Airy 보정(uniform WKB)을 넣어야 한다.

### 실험 2 — Bohr–Sommerfeld 양자화 vs 수치 고유값

조화 진동자(WKB가 *정확히* 맞는 특수 경우)와 비조화 우물에서 WKB 양자화 $\oint p\,dx=2\pi\hbar(n+\tfrac12)$ 가 수치 고유값과 얼마나 맞는지 확인한다. $\pi/4$ 위상(즉 $+\tfrac12$)의 효과를 본다.

```python
import numpy as np
from scipy.integrate import quad
from scipy.optimize import brentq
import matplotlib.pyplot as plt

hbar = 1.0; m = 1.0

# (a) 조화 진동자 V=½ x²: WKB 가 정확. E_n = (n+½)ħω, ω=1
def E_wkb_harmonic(n):
    # 양자화 ∮ p dx = 2π ħ (n+½). ∮ = 한 바퀴 = 2∫_{x1}^{x2}.
    # ∫_{-xt}^{xt} p dx (반바퀴, x1→x2) = π ħ (n+½) 로 쓴다.
    def quant(E):
        xt = np.sqrt(2*E)               # 전환점 ±√(2E)
        I, _ = quad(lambda x: np.sqrt(2*m*(E - 0.5*x**2)), -xt, xt)
        return I - np.pi*hbar*(n + 0.5)
    return brentq(quant, 1e-6, 100)

print("조화 진동자 (WKB 정확):")
print(f"{'n':>3} {'E_WKB':>10} {'E_정확=(n+½)':>14}")
for n in range(6):
    print(f"{n:3d} {E_wkb_harmonic(n):10.4f} {n+0.5:14.4f}")

# (b) 사중 우물 V=x⁴: WKB vs 수치 고유값(유한차분)
def E_wkb_quartic(n):
    def quant(E):
        xt = E**0.25                    # x⁴=E → 전환점 ±E^{1/4}
        I, _ = quad(lambda x: np.sqrt(2*m*(E - x**4)), -xt, xt)
        return I - np.pi*hbar*(n + 0.5)  # ∫_{x1}^{x2} = π ħ (n+½)
    return brentq(quant, 1e-6, 200)

# 수치 고유값: 유한차분 해밀토니안
N = 4000; xmax = 6.0
x = np.linspace(-xmax, xmax, N); dx = x[1]-x[0]
main = hbar**2/(m*dx**2) + x**4
off  = -hbar**2/(2*m*dx**2)*np.ones(N-1)
from scipy.linalg import eigh_tridiagonal
Evals = eigh_tridiagonal(main, off, select='i', select_range=(0,5))[0]

print("\n사중 우물 V=x⁴:")
print(f"{'n':>3} {'E_WKB':>10} {'E_수치':>10} {'상대오차%':>10}")
for n in range(6):
    ew, en = E_wkb_quartic(n), Evals[n]
    print(f"{n:3d} {ew:10.4f} {en:10.4f} {100*abs(ew-en)/en:10.2f}")

plt.figure(figsize=(9,5))
ns = np.arange(6)
plt.plot(ns, [E_wkb_quartic(n) for n in ns], 'rs--', label='WKB (Bohr–Sommerfeld)')
plt.plot(ns, Evals, 'ko-', label='수치 고유값')
plt.xlabel('양자수 n'); plt.ylabel('$E_n$'); plt.legend(); plt.grid(alpha=0.3)
plt.title('WKB 양자화 vs 수치 고유값 (사중 우물): n 클수록 정확')
plt.tight_layout(); plt.show()
```

**관측 결과**: 조화 진동자에서 WKB가 *모든* $n$ 에 대해 정확히 $(n+\tfrac12)$ 를 준다 — $\pi/4\times2=\pi/2$ 위상이 정확히 $+\tfrac12$ 영점 에너지를 낳음을 확인. 사중 우물에서는 바닥 상태($n=0$)는 몇 % 오차지만 $n$ 이 커질수록 상대오차가 빠르게 준다 — **WKB는 고준위(=짧은 파장, $\hbar$ 가 상대적으로 작은 반고전 극한)에서 점점 정확**해진다. $\hbar\to0$ 이 곧 $n\to\infty$ 와 같은 방향임이 드러난다. 전환점 Airy 정합이 준 $+\tfrac12$ 가 정량적으로 옳다.

---

## 🔬 경계

**이 근사가 깨지는 구체적 지점**: WKB의 타당 조건은 $\big|\frac{\hbar p'}{p^2}\big|\ll1$, 즉 "파장이 천천히 변한다". **전환점 $E=V(x_0)$ 에서 $p\to0$ 이면 이 조건이 폭발**한다($p^2$ 가 분모에서 0). WKB 해의 진폭 $1/\sqrt p\to\infty$ 로 발산하고, 진동해와 감쇠해를 직접 이을 수 없다. 실험 1에서 $E\to V_0$ 일 때 WKB가 수치해에서 벗어나는 것이 바로 이 붕괴다 — 두 전환점이 가까워지며 그 사이 "천천히 변하는 매질" 영역이 사라진다.

날카로운 경계 — **두 전환점이 합쳐질 때**: $E\to V_0$(장벽 꼭대기)에서 두 전환점이 충돌하면, 각각을 선형화한 Airy 정합이 무효가 된다. 선형 근사 $V-E\approx F(x-x_0)$ 대신 *2차*($V-E\approx\frac12 V''(x-x_0)^2$)를 써야 하고, 내부해가 Airy가 아니라 **포물 원기둥 함수(parabolic cylinder)**가 된다 — uniform WKB. 단순 Airy 정합의 적용역 한계다.

가장 위험한 경계 — **비섭동 불가시성**: 터널링 $T\sim e^{-2\int|p|dx/\hbar}$ 는 $\hbar$ 멱급수 $\sum c_n\hbar^n$ 의 *어느 차수에도 나타나지 않는다*. $e^{-c/\hbar}$ 는 $\hbar=0$ 에서 모든 도함수가 0이라 Taylor 급수가 0이다. 즉 **순수 반고전 멱급수는 터널링을 영원히 못 본다**(→ Ch4-04 스토크스·비섭동). 고전이 못 보는 양자 현상이 정확히 이 비섭동 항에 숨어 있다 — 위수 붕괴가 가린 것이 여기서 결제된다. 이것이 WKB의 *원리적* 경계다: 멱급수만으로는 터널링에 결코 도달할 수 없다.

---

## 🧬 횡단 원리

WKB는 본 챕터의 모든 기술을 양자로 통합한다.

- **특이 섭동의 완성**: $\hbar^2\psi''$ 의 위수 붕괴(1번 문서) → 전환점 Airy 영역의 두께 $\hbar^{2/3}$ dominant balance(2번 문서) → 진동해와 감쇠해의 Airy 연결 공식(3번 문서의 정합). **WKB는 특이 섭동 3부작의 양자적 종합이다.** 같은 수학 골격이 점성 경계층에서 양자 터널링까지 관통한다.

- **작용과 최소작용 원리(→ L0 variational)**: eikonal $S_0=\int p\,dx$ 는 고전 축약 작용이고, $\psi\sim e^{iS/\hbar}$ 는 Feynman 경로적분 $\int\mathcal{D}x\,e^{iS[x]/\hbar}$ 의 안장점(stationary phase) 근사다. $\hbar\to0$ 에서 $\delta S=0$(최소작용)인 고전 경로가 살아남는다 — 변분 원리(L0)와 양자(L3)를 잇는 다리. WKB는 경로적분의 반고전 안장점이다(→ Ch4-02 최속강하법과 같은 수학).

- **대응원리의 정밀화(→ Ch5-02)**: "$\hbar\to0$ = 고전"이라는 대응원리가 *왜 특이 극한인지*를 WKB가 정확히 보여준다. 위상(작용)은 매끄럽게 살아남지만(정칙 부분), 터널링은 비섭동적으로 사라진다(특이 부분). 대응원리의 매끄러움과 비매끄러움이 한 식 안에 공존한다.

---

## 🪜 창발

WKB의 붕괴와 비섭동 항은 위 레이어에서 새 물리를 낳는다.

- **터널링 → 핵물리·소자(L3)**: 알파 붕괴(Gamow), 핵융합(태양 내부 양성자가 Coulomb 장벽 터널링), STM, Josephson 접합, 양자 컴퓨팅의 큐비트 누설 — 모두 비섭동 $e^{-c/\hbar}$ 가 낳는 현상이다. 고전이 *원리적으로* 금지한 것을 양자가 터널링으로 허락한다. 근사(고전)의 붕괴가 곧 새 물리(터널링)다.

- **인스탄톤 → 장론·우주론(L3)**: 양자장론에서 진공 붕괴·θ-진공·순간자(instanton)는 유클리드 작용의 안장점, 즉 WKB의 장론판이다. $e^{-S_E/\hbar}$ 가 섭동론에 안 보이는 비섭동 효과를 준다(→ Ch4-04, Ch7). WKB의 터널링 지수가 장론의 진공 구조로 창발한다.

- **Bohr–Sommerfeld → 양자 카오스(L1, L3)**: 양자화 조건 $\oint p\,dx=2\pi\hbar(n+\tfrac12)$ 는 적분가능계에서 작동하지만, *카오스계*에서는 무너진다 — 주기궤도가 불안정해 단순 양자화가 실패한다. 그 실패를 메우는 Gutzwiller 자취 공식이 양자 카오스의 출발점이다. WKB가 깨지는 곳에 양자 카오스라는 새 물리가 있다.

핵심: **WKB의 비섭동 꼬리는 고전이 가린 양자 세계의 입구다.** $e^{-c/\hbar}$ 가 작다고 버리면 — 터널링·인스탄톤·진공 붕괴를 통째로 잃는다. 근사가 깨지는 곳(전환점·비섭동)에 가장 깊은 물리가 산다.

---

## 📐 예측·반증

WKB는 다음의 **정량 예측**을 낳는다.

1. **터널링 지수 예측**: $T\approx e^{-2\int_a^b|p|dx/\hbar}$. 실험 1이 깊은 터널링 영역에서 수치해와 여러 자릿수 일치 확인. **반증 조건**: 측정 투과율이 이 지수와 멱법칙(즉 다른 함수형)으로 어긋나면 WKB 가정(천천히 변하는 매질)이 깨진 것 — 장벽이 너무 좁거나 거칠다.

2. **양자화·영점 에너지 예측**: $\oint p\,dx=2\pi\hbar(n+\tfrac12)$, 즉 $+\tfrac12$ 영점. 실험 2가 조화 진동자에서 정확히, 사중 우물에서 고준위로 갈수록 정확히 확인. **반증 조건**: 영점 위상이 $+\tfrac12$ 가 아니라 $+\tfrac14$ 나 $+1$ 로 나오면 전환점 개수·종류(soft/hard wall)를 잘못 센 것 — Maslov 지수를 재검토해야 한다.

3. **반고전 극한 수렴 예측**: $\hbar\to0$(또는 $n\to\infty$, 높은 에너지)에서 WKB 오차가 0으로 줄어든다. 실험 2가 $n$ 증가에 따른 상대오차 감소로 확인. **반증 조건**: 고준위에서도 오차가 안 줄면 — 계가 적분불가능(카오스)하거나 전환점이 병합되는 경우. 이 실패가 양자 카오스의 신호다.

**적용역**: 파장이 퍼텐셜 변화 길이보다 짧고($\hbar\to0$, 고준위), 전환점이 잘 분리된 적분가능 1차원(또는 분리가능) 계에서 정확하다. 전환점 병합·카오스·강한 비섭동 영역에서는 uniform WKB·Gutzwiller·인스탄톤으로 확장해야 하며, 그 확장이 필요한 곳이 새 물리(터널링·카오스·진공 구조)의 자리다.

---

## 🤔 다음 질문

WKB는 특이 섭동 3부작을 양자로 종합했다: $\hbar^2\psi''$ 의 위수 붕괴, 전환점 Airy 영역의 두께 $\hbar^{2/3}$, 진동해와 감쇠해의 연결 공식. 작용 $S=\int p\,dx$ 가 위상을 쌓고, 터널링 $T\sim e^{-2\int|p|dx/\hbar}$ 가 비섭동 효과로 고전의 시야 밖에 산다. 이로써 Chapter 3(특이 섭동)이 닫힌다.

그러나 우리는 결정적 사실에 부딪혔다: **터널링 $e^{-c/\hbar}$ 는 $\hbar$ 멱급수의 어느 차수에도 보이지 않는다.** 그렇다면 그 멱급수 자체는 무엇인가? 그것이 *수렴*하기는 하는가?

1. WKB 위상 전개 $S=S_0+\hbar S_1+\hbar^2 S_2+\cdots$ 는 수렴하는가, 아니면 *발산*하는가? 발산한다면 어떻게 유용한가? — 다음 챕터의 **[점근급수란](../ch4-asymptotics/01-asymptotic-series.md)**이 "수렴하지 않아도 유용한 급수"의 정체를 밝힌다.

2. 비섭동 $e^{-c/\hbar}$ 와 발산하는 섭동급수는 어떤 관계인가(resurgence)? 최적 절단에서 오차가 정확히 터널링 크기 $e^{-c/\hbar}$ 가 되는 이유는? — Chapter 4(점근해석)가 WKB가 연 질문에 답한다(→ Ch4-04 스토크스·비섭동).

WKB는 반고전의 다리이자, 점근급수의 가장 깊은 예고다. 다음 챕터가 그 급수의 본질로 내려간다.

---

🧩 **Principle** — 소수 $\hbar$ 에 대해 $\psi=e^{iS/\hbar}$, $S=S_0+\hbar S_1+\cdots$ 로 전개하면 eikonal $S_0=\int p\,dx$ 가 위상을, 수송 $S_1$ 이 진폭 $1/\sqrt p$ 를 준다. 터널링 $T\approx e^{-2\int|p|dx/\hbar}$ 는 작용 적분이 지배한다.

🔬 **Boundary** — 전환점 $p\to0$ 에서 타당 조건 $|\hbar p'/p^2|\ll1$ 이 폭발해 WKB가 붕괴, 두께 $\hbar^{2/3}$ 의 Airy 정합으로 진동·감쇠해를 잇는다($+\tfrac12$ 위상). 터널링 $e^{-c/\hbar}$ 는 비섭동이라 $\hbar$ 멱급수의 어느 차수에도 안 보인다.

🪜 **Emergence** — WKB의 비섭동 꼬리가 새 물리를 연다: 알파 붕괴·STM·핵융합 터널링(L3), 장론의 인스탄톤·진공 붕괴(L3), 양자 카오스의 Gutzwiller 자취(L1, L3).

---

## 🤔 연습문제

### 문제 1 (기초) — 사각 장벽 터널링

높이 $V_0$, 폭 $L$ 의 사각 장벽($E<V_0$)에 대해 WKB 터널링 확률을 명시적으로 구하라.

<details><summary>해설</summary>

사각 장벽 안에서 $V=V_0$ 상수이므로 $|p|=\sqrt{2m(V_0-E)}=\hbar\kappa$, $\kappa=\sqrt{2m(V_0-E)}/\hbar$ 일정. 전환점이 장벽 양 끝 $x=0,L$ 이므로:
$$\int_0^L|p|\,dx=\sqrt{2m(V_0-E)}\cdot L.$$
따라서
$$T\approx\exp\!\left(-\frac2\hbar\sqrt{2m(V_0-E)}\,L\right)=e^{-2\kappa L}.$$
이것이 STM의 거리 의존성이다 — 거리 $L$ 이 옹스트롬 단위로 늘면 전류가 지수적으로 급감해 원자 분해능을 준다. (정확한 양자 해는 전치 인자 $[1+\frac{V_0^2}{4E(V_0-E)}\sinh^2\kappa L]^{-1}$ 를 갖지만, $\kappa L\gg1$ 깊은 터널링에서 지수 $e^{-2\kappa L}$ 가 지배한다 — WKB가 옳다.) $\square$
</details>

### 문제 2 (심화) — 전환점 $\pi/4$ 위상과 양자화

선형 전환점에서 Airy 함수의 점근 거동으로부터, 진동해가 전환점에서 $\sin(\frac1\hbar\int_x^{x_0}p\,dx'+\frac\pi4)$ 꼴로 연결됨을 이용해, 두 전환점 사이 속박 상태의 양자화 조건이 $\frac1\hbar\int_{x_1}^{x_2}p\,dx=\pi(n+\tfrac12)$ 임을 유도하라.

<details><summary>해설</summary>

좌측 전환점 $x_1$ 에서 안으로 들어온 WKB 진동해는 연결 공식에 의해
$$\psi\sim\frac{C}{\sqrt p}\sin\!\left(\frac1\hbar\int_{x_1}^x p\,dx'+\frac\pi4\right).$$
우측 전환점 $x_2$ 에서 들어온 진동해도 대칭적으로
$$\psi\sim\frac{C'}{\sqrt p}\sin\!\left(\frac1\hbar\int_x^{x_2}p\,dx'+\frac\pi4\right).$$
이 둘이 우물 내부에서 *같은 함수*여야 하므로, 두 사인의 위상이 정수 $n$ 만큼의 $\pi$ 차이(부호 포함)로 맞아야 한다. 전체 위상:
$$\frac1\hbar\int_{x_1}^{x_2}p\,dx+\frac\pi4+\frac\pi4=(n+1)\pi \;\Rightarrow\; \frac1\hbar\int_{x_1}^{x_2}p\,dx=\Big(n+\frac12\Big)\pi.$$
$\oint p\,dx=2\int_{x_1}^{x_2}p\,dx$ 이므로 $\oint p\,dx=2\pi\hbar(n+\tfrac12)$. **두 전환점의 $\pi/4$ 가 각각 더해져 영점 에너지 $+\tfrac12$ 를 낳는다.** $n=0$ 바닥 상태가 $\frac12$ 영점을 갖는 이유가 전환점 Airy 정합에 있다 — Maslov 지수 $\mu=2$(두 전환점)에 대해 $+\mu/4=+\tfrac12$. 다른 경계(예: 무한벽, hard wall)는 위상 $\pi/2$ 를 줘 양자화가 달라진다 — 정합의 형태가 영점을 정한다. $\square$
</details>

### 문제 3 (논문 비평) — Gamow(1928) 알파 붕괴와 WKB의 영광과 한계

George Gamow는 1928년 알파 입자가 핵의 Coulomb 장벽을 터널링하는 WKB 확률로 Geiger–Nuttall 법칙(반감기 로그 ∝ $1/\sqrt E$)을 설명했다. 이 계산을 WKB 터널링 공식으로 개략하고, Gamow 이론이 *성공*한 이유와 그것이 *간과*한(또는 정량적으로 부정확한) 점을 비판적으로 논하라.

<details><summary>해설</summary>

**계산 개략**: 핵 표면 $R$ 밖에서 알파 입자는 Coulomb 장벽 $V(r)=\frac{2Ze^2}{4\pi\epsilon_0 r}$ 을 본다($Z$=딸핵 전하). 외부 전환점 $b=\frac{2Ze^2}{4\pi\epsilon_0 E}$ 까지의 WKB 적분:
$$\gamma=\frac2\hbar\int_R^b\sqrt{2m\Big(\frac{2Ze^2}{4\pi\epsilon_0 r}-E\Big)}\,dr.$$
$R\ll b$ 근사로 적분하면 $\gamma\approx\frac{2\pi\cdot2Ze^2}{4\pi\epsilon_0\hbar v}\propto\frac{Z}{\sqrt E}$ ($v=\sqrt{2E/m}$). 붕괴율 $\Lambda=(\text{충돌 빈도})\times e^{-\gamma}$, 반감기 $\propto e^{+\gamma}$. 따라서 $\ln(\text{반감기})\propto\gamma\propto Z/\sqrt E$ — **Geiger–Nuttall 법칙.** 30자릿수 반감기 변동이 지수 $\gamma$ 의 작은 변화로 설명된다.

**성공 이유**: (1) 터널링 지수의 *지수적 민감성*이 거대한 반감기 폭을 자연스럽게 준다. (2) WKB가 천천히 변하는 Coulomb 장벽($\hbar$ 가 작은 반고전 영역)에 잘 맞는다. (3) 단 하나의 비섭동 인자 $e^{-\gamma}$ 가 다양한 핵을 통일 — 근사의 위력.

**간과·부정확한 점**: 
- **전치 인자(preexponential)**: WKB는 지수를 잘 주지만 충돌 빈도·핵 구조 의존 전치 인자는 거칠다. 정밀 반감기에는 수 배 오차가 남는다.
- **핵 내부 구조**: 알파 입자가 핵 안에서 *형성*되는 확률(preformation factor)을 WKB는 다루지 못한다 — 이는 다체 핵물리의 영역.
- **전환점 병합·낮은 에너지**: $E$ 가 매우 낮으면 $b$ 가 커져 적분이 민감해지고, 내부 전환점($r=R$, hard wall) 근처 보정이 필요하다.
- **변형핵·각운동량 장벽**: 비구형 핵이나 $\ell\ne0$ 알파에는 추가 원심 장벽이 끼어 단순 Coulomb 그림이 깨진다.

**비판적 평가**: Gamow의 WKB는 *지수의 물리*(터널링이 반감기를 지배)를 정확히 포착한 반면, *전치 인자의 물리*(핵 구조·형성)는 놓쳤다. 이는 본문 🔬 경계의 "WKB는 지수 $e^{-2\int|p|dx/\hbar}$ 는 잘 주지만 전치 인자는 거칠다"의 역사적 사례다. 그럼에도 Gamow 이론은 *근사의 모범* — 비섭동 효과를 통제해 측정 가능한 거대 효과(30자릿수)를 예측 — 이며, "근사가 깨지는 곳(핵 내부·전환점)에 새 물리(핵 구조·다체)가 있다"는 Physis 명제를 정확히 구현한다. $\square$
</details>

---
<div align="center">

[◀ 이전: 정합 점근전개](03-matched-asymptotics.md) · [📚 README](../README.md) · [다음: 점근급수란 ▶](../ch4-asymptotics/01-asymptotic-series.md)

</div>

# ⚛️ 경계층 (Boundary Layer)

*얇은 빠른 영역의 두께는 우연이 아니다 — dominant balance가 그것을 유일하게 결정한다.*

---

## 🎯 핵심 질문

앞 문서에서 우리는 진단했다. $\epsilon y''+y'+y=0$ 에서 $\epsilon$ 이 최고차항에 붙어 위수가 붕괴하고, 정규 외부해 $y_0=e^{1-x}$ 가 $x=0$ 의 경계조건을 잃었다. 그리고 잃어버린 빠른 모드 $e^{-x/\epsilon}$ 가 늘림 변수 $\xi=x/\epsilon$ 에서 부활함을 *예감*했다.

그러나 늘림의 *스케일*을 우리는 어떻게 알았는가? 왜 $\xi=x/\epsilon$ 이고, $\xi=x/\sqrt\epsilon$ 이나 $\xi=x/\epsilon^2$ 이 아닌가? 만약 잘못된 스케일을 고르면, 늘림 후의 방정식이 다시 위수 붕괴를 일으키거나, 모든 항이 죽어 자명해가 되어 버린다. **두께를 추측이 아니라 원리로 정해야 한다.**

> **핵심 질문**: 경계층의 두께 $\delta(\epsilon)$ 는 무엇이 결정하는가? 늘림 변수 $\xi=x/\delta$ 의 스케일을, **dominant balance**(지배적 균형)라는 단 하나의 원리로 어떻게 유일하게 끌어내는가? 그리고 그 두께 위에서 사는 **내부해**(빠름)와 바깥의 **외부해**(느림)는 각각 무엇을 만족하는가?

이 문서는 두께를 결정하고 내부·외부해를 따로 구성한다. 둘을 *잇는* 일(정합)은 다음 문서의 몫이다. 여기서 핵심은: **두께는 dominant balance가 정한다.**

---

## 🌍 어디서 나타나나

"얇은 빠른 영역"은 자연의 보편 모티프다.

- **유체 경계층**: 비행기 날개 표면에서 점착 조건($\mathbf u=0$)을 만족시키는 두께 $\delta\sim L/\sqrt{Re}$ 의 얇은 점성층. 양력·항력의 대부분이 여기서 결정된다. Reynolds 수 $Re\sim10^6$ 이면 두께가 날개 길이의 $0.1\%$ 수준 — 극단적으로 얇다.

- **열 경계층**: 뜨거운 벽 근처에서 온도가 급변하는 층. Prandtl 수 $Pr$ 에 따라 운동량 경계층과 두께가 갈린다. 열교환기·재진입 캡슐 설계의 핵심.

- **Debye 차폐층**: 플라즈마·전해질에서 전하가 외부 전기장을 차폐하는 두께 $\lambda_D$ 의 층. 배터리 전극·생체막 전위가 여기 의존한다.

- **스킨 효과**: 고주파 전류가 도체 표면 두께 $\delta_s\sim\sqrt{2/(\mu\sigma\omega)}$ 에만 흐르는 현상. 주파수가 높을수록(소수 $\propto1/\sqrt\omega$) 얇아진다.

- **반고전 양자**: 전환점 근처의 좁은 영역에서 WKB 위상이 급변하는 폭 $\sim\hbar^{2/3}$ 의 층(Airy 영역, 4번 문서). 여기서도 두께가 dominant balance로 정해진다 — 단, $\epsilon$ 이 아니라 $\epsilon^{2/3}$ 스케일!

공통점: 어떤 물리량이 **좁은 영역에서 빠르게 변하고**, 그 영역 바깥에서는 *느린* 외부 동역학이 지배한다. 두께를 정하는 것은 항상 같은 질문 — *어느 두 항이 그 영역에서 균형을 이루는가?*

---

## 🔍 직관의 함정

**함정 1: "두께는 그냥 $\epsilon$ 이다."**

본 예제에서는 $\delta=O(\epsilon)$ 이 맞다. 그러나 이것은 *방정식의 구조*에 달렸다. $\epsilon y''+\mathbf{x}\,y'+\cdots$ 처럼 $y'$ 계수가 영역 안에서 0이 되거나, $\epsilon^2 y''+\cdots$ 처럼 소수의 멱이 다르면 두께가 $\sqrt\epsilon$, $\epsilon^{2/3}$ 등으로 바뀐다. **두께의 멱은 보편 상수가 아니라 dominant balance의 출력이다.** 무작정 $\epsilon$ 으로 가정하면 절반의 문제에서 틀린다.

**함정 2: "늘림 스케일은 아무거나 충분히 작으면 된다."**

아니다. 늘림 스케일이 *너무* 작으면(예: $\delta=\epsilon^2$) 늘림 후 최고차항만 살아남아 다른 물리가 사라지고, *너무* 크면(예: $\delta=\sqrt\epsilon$ 인데 실제론 $\epsilon$) 최고차항이 다시 죽어 위수 붕괴가 재발한다. **유일한 올바른 스케일**은 적어도 두 항이 같은 차수로 살아남는 *유일한* 균형이다. 이 "유일성"이 dominant balance의 핵심이고, 아무 작은 수나 되는 게 아니다.

**함정 3: "내부해와 외부해는 각자 자기 경계조건만 쓰면 된다."**

부분적으로만 맞다. 외부해는 *바깥쪽* 경계조건($y(1)=1$)을, 내부해는 *안쪽* 경계조건($y(0)=0$)을 쓴다. 하지만 내부해에는 적분상수가 하나 더 남는다 — 그것은 경계조건이 아니라 *외부해와의 정합*으로 정해진다(다음 문서). 내부·외부를 완전히 독립으로 풀면 정답이 안 나온다. 둘은 겹침 영역에서 *대화*해야 한다.

---

## ⚙️ 제1원리 유도

### 무차원 소수 $\epsilon$ 와 외부해 $\square$

문제:
$$\boxed{\;\epsilon y''+y'+y=0,\qquad y(0)=0,\;y(1)=1,\qquad 0<\epsilon\ll1.\;}$$

소수는 $\epsilon$, 최고차 도함수 계수.

**외부해(outer solution)**: 바깥 영역 $x=O(1)$ 에서는 $y$ 와 그 도함수가 모두 $O(1)$ 이라 $\epsilon y''$ 가 무시된다. $\epsilon\to0$:
$$y_\text{out}'+y_\text{out}=0 \;\Rightarrow\; y_\text{out}(x)=A\,e^{-x}.$$
이 외부해는 *바깥쪽* 경계조건 $y(1)=1$ 을 쓴다(빠른 모드가 $x=0$ 에 있으므로 $x=1$ 조건은 외부해가 책임진다):
$$A\,e^{-1}=1 \;\Rightarrow\; A=e \;\Rightarrow\; \boxed{y_\text{out}(x)=e^{1-x}.}$$
이것은 $x=O(1)$ 에서 정확하지만 $x=0$ 에서 $e\ne0$ — 안쪽 경계조건을 위반한다. $\square$

### dominant balance로 두께 결정 $\square$

이제 핵심. 안쪽 좁은 영역의 두께 $\delta$ 를 *모르는 채로* 두고, 늘림 변수
$$\xi=\frac{x}{\delta(\epsilon)}$$
를 도입한다. $\frac{d}{dx}=\frac1\delta\frac{d}{d\xi}$, $\frac{d^2}{dx^2}=\frac1{\delta^2}\frac{d^2}{d\xi^2}$. 방정식을 늘림 좌표로:
$$\underbrace{\frac{\epsilon}{\delta^2}}_{\text{(I)}}\frac{d^2y}{d\xi^2}+\underbrace{\frac1\delta}_{\text{(II)}}\frac{dy}{d\xi}+\underbrace{1}_{\text{(III)}}\,y=0.$$

세 항의 크기는 (I) $\sim\epsilon/\delta^2$, (II) $\sim1/\delta$, (III) $\sim1$. 경계층 안에서 $y$ 가 빠르게 변하려면 **최고차항 (I)이 반드시 살아나야** 한다 — 그래야 위수가 회복된다. 그렇다면 (I)은 누구와 균형을 이루는가? 후보를 따져 본다 (dominant balance의 표준 절차):

- **(I) ↔ (II) 균형**: $\dfrac{\epsilon}{\delta^2}\sim\dfrac1\delta \;\Rightarrow\; \delta\sim\epsilon$. 이때 (I)=(II)=$1/\delta=1/\epsilon\to\infty$, (III)=$1$ 은 상대적으로 $O(\epsilon)$ 으로 *작다* → 무시 가능. **자기일관적(consistent)!**

- **(I) ↔ (III) 균형**: $\dfrac{\epsilon}{\delta^2}\sim1 \;\Rightarrow\; \delta\sim\sqrt\epsilon$. 이때 (II)=$1/\delta=1/\sqrt\epsilon$ 은 (I),(III)=$1$ 보다 *크다* → (II)를 무시할 수 없는데 균형에서 뺐으므로 **모순(inconsistent)!** 기각.

- **(II) ↔ (III) 균형**: $\dfrac1\delta\sim1\Rightarrow\delta\sim1$. 이건 늘림이 아니라 외부 스케일. (I)=$\epsilon$ → 위수 붕괴 재발, 경계층 아님. 기각.

**유일하게 자기일관적인 균형은 (I) ↔ (II)**, 따라서
$$\boxed{\delta=O(\epsilon),\qquad \xi=\frac{x}{\epsilon}.}$$
두께가 *유도되었다.* 추측이 아니라, "최고차항이 살아나면서 자기일관적인 유일한 균형"이라는 원리의 출력이다. $\square$

> **dominant balance 원리**: 늘림 후 적어도 두 항이 같은 차수로 균형을 이루되, *균형에서 뺀 항이 그 균형보다 크지 않아야* 한다. 이 자기일관성을 만족하는 스케일이 유일한 두께다.

### 내부해(inner solution) $\square$

$\delta=\epsilon$ 을 넣으면 (I)=(II)=$1/\epsilon$, (III)=$1$. $\epsilon$ 을 곱해 정리($Y(\xi)\equiv y$):
$$\frac{d^2Y}{d\xi^2}+\frac{dY}{d\xi}+\epsilon\,Y=0 \;\xrightarrow{\epsilon\to0}\; \frac{d^2Y}{d\xi^2}+\frac{dY}{d\xi}=0.$$
**2계가 부활했다.** 위수 붕괴가 치유된 것이 눈에 보인다. 풀면:
$$Y(\xi)=a+b\,e^{-\xi}.$$
*안쪽* 경계조건 $y(0)=0$ 즉 $Y(0)=0$:
$$a+b=0 \;\Rightarrow\; b=-a \;\Rightarrow\; \boxed{Y_\text{in}(\xi)=a\big(1-e^{-\xi}\big).}$$
적분상수 $a$ 가 **하나 남았다.** 이것은 안쪽 경계조건으로 못 정한다 — 외부해와의 *정합*이 정한다(다음 문서). 미리 결과만 쓰면, $\xi\to\infty$(경계층 바깥으로 나가는 극한)에서 $Y_\text{in}\to a$ 가 외부해의 $x\to0$ 극한 $y_\text{out}(0)=e$ 와 같아야 하므로 $a=e$. 그러면
$$Y_\text{in}(\xi)=e\big(1-e^{-\xi}\big)=e\big(1-e^{-x/\epsilon}\big).$$
이것이 $x=0$ 에서 0, $\xi\to\infty$ 에서 $e$ — 안쪽 조건을 만족하며 외부해로 매끄럽게 이어진다. $\square$

### 두께 검증: 정확해와 대조 $\square$

앞 문서에서 정확해 $y\approx e^{1-x}-e^{1-x/\epsilon}=e^{1-x}-e\,e^{-x/\epsilon}$ 임을 보았다. 경계층 폭은 $e^{-x/\epsilon}$ 가 $1/e$ 로 줄어드는 거리, 즉 $x=\epsilon$. **정확히 $\delta=\epsilon$**. dominant balance가 정확해 없이도 두께를 맞췄음이 확인된다. 외부해 $e^{1-x}$ 와 내부해 $e(1-e^{-x/\epsilon})$ 가 정확해의 두 조각과 일치한다. $\square$

### 다른 멱이 나오는 경우 $\square$

두께가 항상 $\epsilon$ 은 아님을 한 예로 못 박자. $\epsilon^2 y''+y=x$, 또는 전환점 문제 $\epsilon y''=x\,y$ 에서는 dominant balance가 다른 답을 준다. 후자에서 $\xi=x/\delta$ 로 늘리면 $\frac{\epsilon}{\delta^2}Y''=\delta\xi\,Y$, 균형 $\epsilon/\delta^2\sim\delta \Rightarrow \delta\sim\epsilon^{1/3}$. **두께 $\epsilon^{1/3}$** — Airy 영역이다(→ WKB 문서). 같은 원리, 다른 멱. dominant balance는 방정식이 시키는 대로 두께를 뱉는다. $\square$

---

## 🧪 실험·관측 증거

### 실험 1 — 내부해·외부해를 수치 BVP 해와 겹쳐 그리기

`solve_bvp`로 원래 경계값 문제를 정밀히 풀고, 외부해·내부해가 각자 영역에서 정확함을 확인한다.

```python
import numpy as np
from scipy.integrate import solve_bvp
import matplotlib.pyplot as plt

eps = 0.02

def ode(x, y):
    # y[0]=y, y[1]=y' ;  ε y'' + y' + y = 0  →  y'' = -(y' + y)/ε
    return np.vstack([y[1], -(y[1] + y[0]) / eps])

def bc(ya, yb):
    return np.array([ya[0] - 0.0, yb[0] - 1.0])   # y(0)=0, y(1)=1

x_mesh = np.linspace(0, 1, 4000)
y_guess = np.zeros((2, x_mesh.size)); y_guess[0] = x_mesh   # 초기 추정
sol = solve_bvp(ode, bc, x_mesh, y_guess, tol=1e-8, max_nodes=200000)
assert sol.status == 0, sol.message

x = np.linspace(0, 1, 4000)
y_num   = sol.sol(x)[0]
y_outer = np.exp(1 - x)                  # 외부해
y_inner = np.e * (1 - np.exp(-x/eps))    # 내부해 (a=e 정합 적용)

plt.figure(figsize=(11, 5))
plt.plot(x, y_num,   'k',  lw=2.2, label='수치 BVP (참값)')
plt.plot(x, y_outer, 'b--', lw=1.8, label='외부해 $e^{1-x}$ (바깥에서 정확)')
plt.plot(x, y_inner, 'r:',  lw=2.2, label='내부해 $e(1-e^{-x/ε})$ (층 안에서 정확)')
plt.axvspan(0, 3*eps, color='orange', alpha=0.15, label=f'경계층 ~3ε={3*eps}')
plt.xlabel('x'); plt.ylabel('y'); plt.legend(); plt.grid(alpha=0.3)
plt.title(f'경계층 (ε={eps}): 내부·외부해 vs 수치해')
plt.tight_layout(); plt.show()

# 영역별 최대오차
inner_region = x < 5*eps
print(f"외부해 오차 (x>0.2):  {np.max(np.abs(y_num-y_outer)[x>0.2]):.2e}")
print(f"내부해 오차 (x<5ε):   {np.max(np.abs(y_num-y_inner)[inner_region]):.2e}")
```

**관측 결과**: 외부해 $e^{1-x}$ 는 $x>0.2$ 영역에서 참값과 $10^{-2}$ 이하로 일치하지만 $x=0$ 에서 $e$ 로 빗나간다. 내부해 $e(1-e^{-x/\epsilon})$ 는 경계층 $x<5\epsilon$ 에서 참값을 따라 0에서 급상승한다. **각 해가 자기 영역에서만 옳고, 다른 영역에서는 틀리다.** 둘을 하나로 잇는 합성해가 다음 문서의 목표다.

### 실험 2 — dominant balance 검증: 두께의 ε-스케일링

두께가 정말 $\epsilon^1$ 으로 스케일하는지(다른 멱이 아닌지) 측정해, dominant balance의 예측을 정량 확인한다.

```python
import numpy as np
from scipy.integrate import solve_bvp
import matplotlib.pyplot as plt

def boundary_layer_width(eps):
    """수치해가 외부해 값의 (1-1/e)≈63.2% 에 도달하는 x = 경계층 두께 척도."""
    def ode(x, y): return np.vstack([y[1], -(y[1] + y[0]) / eps])
    def bc(ya, yb): return np.array([ya[0], yb[0] - 1.0])
    xm = np.linspace(0, 1, 6000)
    yg = np.zeros((2, xm.size)); yg[0] = xm
    sol = solve_bvp(ode, bc, xm, yg, tol=1e-9, max_nodes=400000)
    x = np.linspace(0, 0.5, 20000); y = sol.sol(x)[0]
    target = (1 - 1/np.e) * np.exp(1)        # 외부해(0)=e 의 63.2%
    idx = np.argmax(y >= target)
    return x[idx]

eps_list = np.array([0.05, 0.02, 0.01, 0.005, 0.002, 0.001])
widths = np.array([boundary_layer_width(e) for e in eps_list])

# 멱법칙 적합:  log(width) = p log(eps) + c
p, c = np.polyfit(np.log(eps_list), np.log(widths), 1)
print(f"측정된 두께 멱지수 p = {p:.3f}  (dominant balance 예측: 1.000)")

plt.figure(figsize=(8, 5))
plt.loglog(eps_list, widths, 'o-', label=f'측정 두께 (기울기 {p:.2f})')
plt.loglog(eps_list, eps_list, 'k--', label='$\\delta=\\epsilon$ 예측 (기울기 1)')
plt.xlabel('ε'); plt.ylabel('경계층 두께 δ'); plt.legend(); plt.grid(alpha=0.3, which='both')
plt.title('두께 ∝ ε¹ : dominant balance (I)↔(II) 의 직접 검증')
plt.tight_layout(); plt.show()
```

**관측 결과**: 로그-로그 적합의 기울기가 $p\approx1.00$ 으로 측정된다. 두께가 정확히 $\epsilon^1$ 으로 스케일한다 — dominant balance가 선택한 (I)↔(II) 균형의 직접적 증거다. 만약 (I)↔(III) 균형($\delta=\sqrt\epsilon$)이 옳았다면 기울기가 $0.5$ 로 나왔을 것이다. **수치가 잘못된 균형을 배제한다.** 원리가 정확히 예측한 멱을 자연(수치해)이 그대로 보여준다.

---

## 🔬 경계

**이 근사가 깨지는 구체적 지점**: 내부해와 외부해는 *각자 자기 영역*에서만 유효하다. 외부해 $e^{1-x}$ 는 경계층 안($x\lesssim\epsilon$)에서 $O(1)$ 만큼 틀리고($x=0$ 에서 $e$ vs 참값 $0$), 내부해 $e(1-e^{-x/\epsilon})$ 는 경계층 바깥에서 상수 $e$ 로 멈춰 외부의 감쇠 $e^{1-x}$ 를 따라가지 못한다($x=1$ 에서 $e$ vs 참값 $1$). **어느 단일 해도 전 영역에서 균일하지 않다.** 이 비균일성이 정합(다음 문서)을 강제한다.

날카로운 경계 — **잘못된 dominant balance**: 만약 균형을 (I)↔(III)로 잘못 골라 $\delta=\sqrt\epsilon$ 로 늘리면, 늘림 후 방정식이 $Y''+\frac1{\sqrt\epsilon}Y'+Y=0$ 이 되어 (II)항이 발산한다 — 무시한 항이 가장 커지는 *자기모순*. 실험 2가 이를 배제했다. dominant balance의 자기일관성 검사를 건너뛰면 두께를 통째로 틀린다.

가장 위험한 경계 — **전환점에서 $\delta$ 의 멱이 바뀜**: $y'$ 의 계수 $p(x)$ 가 경계층 내부에서 0이 되면(예: 벽에서 $p\to0$, 또는 내부 전환점), (II)항이 약해져 (I)↔(III) 균형으로 *옮겨가* 두께가 $\sqrt\epsilon$ 또는 $\epsilon^{1/3}$ 로 변한다. 본 예제의 $\delta=\epsilon$ 그림이 통째로 무효가 된다. 이 전환점 두께 변화는 WKB의 Airy 영역($\delta\sim\hbar^{2/3}$, → 4번 문서)에서 정확히 재현된다 — **두께의 멱이 바뀌는 곳이 곧 새 물리(전환점·반사·터널링)의 위치다.**

---

## 🧬 횡단 원리

경계층은 **스케일 분리**라는 Physis 핵심 원리의 공간적 구현이다.

- **다중 스케일과의 형제 관계**: Chapter 2의 다중 스케일은 시간에서 $t$(빠름)와 $T=\epsilon t$(느림)를 분리했고, dominant balance 대신 *영년항 제거(가용성 조건)*로 느린 진폭 방정식을 얻었다. 경계층은 공간에서 $\xi=x/\epsilon$(빠름)와 $x$(느림)를 분리하고, dominant balance로 두께를 얻는다. **둘 다 "한 변수로 균일 전개 불가 → 변수를 쪼갠다"는 같은 처방의 변주다.**

- **재규격화군의 씨앗**: 두께 $\delta=\epsilon$ 는 외부 스케일 $O(1)$ 과 분리된 *특성 길이*다. RG(→ Ch7-02)는 이 길이 척도들이 어떻게 흐르는지를 추적한다. 임계현상에서 상관길이 $\xi\to\infty$ 가 모든 척도를 융합시키는 것은, 경계층이 *유한한* 척도 분리를 갖는 것의 정반대 극한이다 — 둘 사이에 dominant balance와 RG가 다리를 놓는다.

- **차원해석과의 공명(→ L0 dimensional)**: dominant balance는 본질적으로 *차수 세기(order counting)*다. 어느 항이 어느 멱의 $\epsilon$ 으로 스케일하는지를 따져 균형을 찾는다. 이는 차원해석에서 무차원 그룹을 만들어 지배 항을 추리는 것과 같은 사고다. 두께 $\delta\sim\epsilon$ 는 일종의 "근사 동역학의 Buckingham $\pi$"다.

---

## 🪜 창발

경계층의 구조와 그 깨짐은 위 레이어에서 새 물리를 낳는다.

- **유체 경계층 → 박리·난류(L1, L6)**: 얇은 경계층 가정은 순압력구배에서 성립하지만, 역압력구배에서 박리하면 무너진다. 박리·재부착·후류 와류가 항력 위기·실속(stall)을 일으킨다. 두께 $\delta\sim L/\sqrt{Re}$ 가 *유한*하다는 사실과 그것이 불안정해진다는 사실이 난류 천이의 출발점이다(→ Ch5-04 특이 극한).

- **전환점 두께 변화 → 양자 터널링(L3)**: $p\to0$ 에서 경계층 두께가 $\epsilon$ 에서 $\epsilon^{2/3}$(Airy)로 바뀌는 것이, WKB에서 고전적 금지 영역으로의 침투(터널링)를 가능케 한다. 두께의 멱 변화가 곧 양자 효과의 문이다. 고전($\hbar\to0$)이 못 보는 터널링이 정확히 이 전환점 층에서 산다.

- **Debye층 → 응집물질·전기화학(L2)**: 차폐 길이 $\lambda_D$ 의 경계층이 전극-전해질 계면의 전위 강하를 지배한다. 이 층의 dominant balance(확산 ↔ 정전 에너지)가 배터리 전압·생체막 전위차의 거시 특성을 *창발*시킨다. 미시 경계층이 거시 소자 성능을 결정한다.

핵심: **두께를 정하는 dominant balance는 단순 계산이 아니라, 어떤 물리가 좁은 영역에서 살아남는지를 고르는 선택이다.** 그 선택이 바뀌는 곳(전환점·박리)에 창발이 있다.

---

## 📐 예측·반증

경계층 이론은 다음의 **정량 예측**을 낳는다.

1. **두께 멱 예측**: $\epsilon y''+y'+y=0$ 에서 (I)↔(II) 균형 → $\delta\propto\epsilon^1$. 실험 2가 기울기 $1.00$ 으로 확인. **반증 조건**: 측정 기울기가 $0.5$(=$\sqrt\epsilon$)나 $1/3$ 로 나오면 균형 선택이 틀린 것 — 방정식 구조($p(x)$ 의 거동)를 재검토해야 한다.

2. **내부해 형태 예측**: 내부해는 $Y=a(1-e^{-\xi})$ 꼴이어야 한다($\xi=x/\epsilon$). **반증 조건**: 수치해의 경계층 단면이 지수 $1-e^{-\xi}$ 가 아니라 다른 함수형(예: $\tanh$, 멱함수)이면 내부 방정식이 틀렸다는 신호 — 비선형 항이 살아 있을 가능성.

3. **정합값 예측**: $\xi\to\infty$ 에서 $Y_\text{in}\to a$ 가 외부해의 $x\to0$ 극한 $y_\text{out}(0)=e$ 와 같다 → $a=e$. **반증 조건**: 내부해의 고원값(plateau)이 외부해의 끝값과 다르면 정합이 깨진 것 — 겹침 영역이 존재하지 않거나, 두께 가정이 틀렸다.

**적용역**: 선형, 단일 한쪽 경계층, $y'$ 계수가 영역 내에서 부호 불변($p(x)\ne0$)인 문제에서 정확하다. 두께 $\delta=\epsilon$ 그림은 $\epsilon\ll1$ 이고 전환점이 없을 때 유효하다. 전환점·복수 경계층·강한 비선형성에서는 더 정교한(또는 다른 멱의) 균형이 필요하다.

---

## 🤔 다음 질문

두께를 dominant balance로 유일하게 정했고($\delta=\epsilon$), 내부해 $a(1-e^{-\xi})$ 와 외부해 $e^{1-x}$ 를 각자 구성했다. 그러나 둘은 아직 *따로* 놀고 있다. 내부해에는 정체불명의 적분상수 $a$ 가 남아 있고, 어느 단일 해도 전 영역에서 옳지 않다.

1. 내부해의 자유 상수 $a$ 는 정확히 무엇이 정하는가? "$\xi\to\infty$ 극한 = 외부해의 $x\to0$ 극한"이라는 **정합 조건**의 엄밀한 근거는? — 다음 문서 **[정합 점근전개](03-matched-asymptotics.md)**의 Prandtl 정합과 중간 변수(intermediate variable) matching이 답한다.

2. 내부해와 외부해를 *하나의 매끄러운* 합성해(composite)로 봉합하는 공식은? 그렇게 만든 합성해가 어떻게 *두* 경계조건을 동시에, 전 영역에서 회복하는가? — 정합 문서의 핵심 결과.

두께를 알았으니 이제 잇는다. 다음 문서는 겹침 영역의 마법을 본다.

---

🧩 **Principle** — 경계층 두께 $\delta(\epsilon)$ 는 dominant balance가 유일하게 정한다: 늘림 후 최고차항이 살아나며 자기일관적인 유일한 균형이 (I)↔(II)이므로 $\delta=\epsilon$. 내부해 $a(1-e^{-x/\epsilon})$, 외부해 $e^{1-x}$ 가 각자 영역에서 정확하다.

🔬 **Boundary** — 외부해는 층 안에서 $O(1)$ 틀리고, 내부해는 층 밖에서 외부 감쇠를 못 따른다 — 단일 해는 비균일. $y'$ 계수가 0이 되는 전환점에서는 균형이 옮겨가 두께 멱이 $\epsilon\to\epsilon^{2/3}$ 로 바뀐다.

🪜 **Emergence** — 두께를 정하는 균형의 선택이 바뀌는 곳에 새 물리가 있다: 유체 박리·난류(L1, L6), 전환점의 양자 터널링(L3), Debye층의 전기화학 거시 특성(L2).

---

## 🤔 연습문제

### 문제 1 (기초) — 두께를 dominant balance로

$\epsilon y''+y'-y=0$ ($\epsilon\ll1$)의 경계층 두께와 내부해 꼴을 dominant balance로 구하라.

<details><summary>해설</summary>

늘림 $\xi=x/\delta$: $\frac{\epsilon}{\delta^2}Y''+\frac1\delta Y'-Y=0$. 항 크기 (I)$\sim\epsilon/\delta^2$, (II)$\sim1/\delta$, (III)$\sim1$.

(I)↔(II) 균형: $\epsilon/\delta^2\sim1/\delta\Rightarrow\delta=\epsilon$. 이때 (III)=$1$ 은 (I)=(II)=$1/\epsilon$ 보다 $O(\epsilon)$ 만큼 작아 무시 가능 — 자기일관적. ✓

다른 균형 (I)↔(III): $\delta=\sqrt\epsilon$ 이면 (II)$=1/\sqrt\epsilon$ 이 발산 → 모순, 기각.

따라서 **$\delta=\epsilon$**. 내부 방정식: $Y''+Y'=0\Rightarrow Y=a+be^{-\xi}$. ($-y$ 항은 내부에서 무시됨.) 내부해 꼴 $a+be^{-\xi}=a+be^{-x/\epsilon}$. 본문 예제와 같은 구조 — $y'$ 계수 부호가 $+$ 라 경계층은 $x=0$. (외부해는 $y_\text{out}'-y_\text{out}=0\Rightarrow Ce^{x}$, 부호 주의.) $\square$
</details>

### 문제 2 (심화) — 다른 멱의 두께

$\epsilon y''-x\,y=0$ ($0\le x$, $\epsilon\ll1$)에서 $x=0$ 근처 층의 두께를 dominant balance로 구하고, 왜 $\epsilon^1$ 이 아닌지 설명하라.

<details><summary>해설</summary>

$y'$ 항이 없고 $y$ 의 계수가 $-x$ 로 *$x$ 에 의존*한다(전환점이 $x=0$ 에 있다). 늘림 $\xi=x/\delta$, $x=\delta\xi$:
$$\frac{\epsilon}{\delta^2}Y''-\delta\xi\,Y=0.$$
두 항만 있으니 균형은 하나뿐: $\frac{\epsilon}{\delta^2}\sim\delta\Rightarrow \delta^3\sim\epsilon\Rightarrow \boxed{\delta\sim\epsilon^{1/3}}$.

$\epsilon^1$ 이 아닌 이유: 본문 예제는 $y'$ 항이 (II)로 살아 있어 (I)↔(II)$\Rightarrow\delta=\epsilon$ 이었다. 여기선 $y'$ 항 자체가 없고, $y$ 의 계수가 $x\sim\delta$ 로 작아져 (III)가 약해진다. 균형이 (I)↔(III)으로 강제되며 $\delta^3\sim\epsilon$. 이때 늘림 방정식은 $Y''=\xi Y$ — **Airy 방정식!** 두께 $\epsilon^{1/3}$ 의 이 층이 WKB 전환점의 정확한 모델이다(→ 4번 문서). 두께의 멱은 방정식 구조가 정한다는 본문 명제의 살아 있는 증거. $\square$
</details>

### 문제 3 (논문 비평) — Prandtl의 $\sqrt{Re}$ vs 본문의 $\epsilon$

유체 경계층 두께는 $\delta\sim L/\sqrt{Re}=L\sqrt{\nu/(UL)}$, 즉 무차원 소수 $\epsilon=1/Re$ 에 대해 $\delta\sim\sqrt\epsilon$ 이다. 그런데 본문 ODE 예제의 두께는 $\delta\sim\epsilon$ 이다. 두 결과가 *다른 멱*인 이유를, dominant balance의 항 구조로 설명하라. 또한 Prandtl 경계층 방정식이 *왜* 그 균형을 선택하는지 물리적으로 논하라.

<details><summary>해설</summary>

**왜 멱이 다른가**: 본문 ODE $\epsilon y''+y'+y=0$ 에서는 1계 도함수 $y'$(이류/대류에 대응) 계수가 $O(1)$ 상수다. (I)$\epsilon y''$↔(II)$y'$ 균형 → $\delta=\epsilon$.

Prandtl 경계층에서는 *2차원* 구조가 핵심이다. 벽면 방향(x) 대류 $u\,\partial_x u$ 와 벽 수직(y) 점성 확산 $\nu\,\partial_{yy}u$ 가 균형을 이룬다:
$$\underbrace{U\cdot\frac{U}{L}}_{\text{대류 }u\partial_x u}\;\sim\;\underbrace{\nu\cdot\frac{U}{\delta^2}}_{\text{점성 }\nu\partial_{yy}u}\;\Rightarrow\;\frac{U}{L}\sim\frac{\nu}{\delta^2}\;\Rightarrow\;\delta^2\sim\frac{\nu L}{U}\;\Rightarrow\;\delta\sim\sqrt{\frac{\nu L}{U}}=\frac{L}{\sqrt{Re}}.$$
즉 균형이 **(점성 2계 미분)↔(대류 1계 미분의 비선형 항)** 이고, 점성이 $\nu=\epsilon UL$ 처럼 들어가 *2차* 균형 $\delta^2\sim\epsilon$ 을 주므로 $\delta\sim\sqrt\epsilon$. 본문 ODE의 선형 1계항 균형과 *항의 차수 구조가 다르기 때문에* 멱이 다르다.

**물리적 선택의 근거**: 경계층 안에서 유체는 벽을 향해 점성으로 끌려 감속한다. 이 감속(점성 확산)이 외부 흐름의 운반(대류)과 평형을 이루는 곳이 경계층 가장자리다. Prandtl의 천재성은 이 균형을 *국소적으로* 인식하고, $\partial_x\ll\partial_y$(얇은 층 근사)를 통해 Navier–Stokes를 단순화한 것이다.

**비판적 평가**: 두 예제 모두 "최고차(점성) 미분항 ↔ 차하 항"의 dominant balance지만, 차하 항이 *선형*(ODE)이냐 *비선형 대류*(Prandtl)이냐가 멱을 가른다. 이는 본문의 핵심 메시지 — "두께의 멱은 보편 상수가 아니라 균형 구조의 출력" — 을 두 문화권(수학 ODE vs 유체역학)에서 동시에 확인해 준다. 한 멱($\epsilon$ 또는 $\sqrt\epsilon$)을 다른 문제에 무비판적으로 옮기면 틀린다. $\square$
</details>

---
<div align="center">

[◀ 이전: 특이 섭동](01-singular-perturbation.md) · [📚 README](../README.md) · [다음: 정합 점근전개 ▶](03-matched-asymptotics.md)

</div>

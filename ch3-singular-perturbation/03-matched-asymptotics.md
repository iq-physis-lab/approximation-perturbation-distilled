# ⚛️ 정합 점근전개 (Matched Asymptotics)

*내부해의 외부 극한과 외부해의 내부 극한이 같아야 한다 — 이 한 줄이 잃어버린 경계조건을 모두 되찾는다.*

---

## 🎯 핵심 질문

지금 우리 손에는 두 조각이 있다.

- **외부해** $y_\text{out}(x)=e^{1-x}$ — 바깥 영역 $x=O(1)$ 에서 정확, 바깥쪽 경계조건 $y(1)=1$ 만족. 그러나 $x=0$ 에서 $e\ne0$ 으로 안쪽 조건 위반.
- **내부해** $Y_\text{in}(\xi)=a(1-e^{-\xi})$, $\xi=x/\epsilon$ — 경계층 $x=O(\epsilon)$ 안에서 정확, 안쪽 조건 $y(0)=0$ 만족. 그러나 자유 상수 $a$ 가 미정.

각 조각은 자기 영역에서만 옳다. 어느 단일 표현도 $[0,1]$ 전체에서 유효하지 않다. 그리고 내부해의 $a$ 는 *아직 정해지지 않았다.* 우리는 두 개의 반쪽 진실을 가지고 있을 뿐이다.

> **핵심 질문**: 따로 구한 내부해와 외부해를 어떻게 **하나의 일관된 해**로 봉합하는가? 둘이 만나는 **겹침 영역(overlap region)**에서 무엇이 같아야 하는가(Prandtl matching)? 그 정합 조건이 어떻게 내부해의 미정 상수 $a$ 를 고정하고, 나아가 *전 영역에서 균일하게 유효한* **합성해(composite solution)**를 만들어 잃어버린 두 경계조건을 모두 회복하는가?

이것이 정합 점근전개(Method of Matched Asymptotic Expansions, MMAE)의 심장이다. 답은 놀랍도록 간결하다: **내부해의 외부 극한 = 외부해의 내부 극한.**

---

## 🌍 어디서 나타나나

정합 점근전개는 "두 스케일이 만나는 모든 곳"의 보편 도구다.

- **유체역학 전반**: Prandtl 경계층(외부 비점성 흐름 + 내부 점성층)의 정합이 양력·항력 계산의 표준이다. 익형 이론, 끝단 와류, 충격파-경계층 상호작용 모두 MMAE로 봉합된다.

- **항공우주 — 재진입**: 극초음속 캡슐 주변의 충격층(얇은 내부)과 외부 유동의 정합으로 열유속을 예측한다. 정합이 틀리면 열차폐 설계가 무너진다.

- **준정상 상태 화학(QSSA)**: 빠른 초기 천이(내부 시간층)와 느린 반응 진행(외부)의 정합으로 효소 반응 속도식(Michaelis–Menten)을 유도한다.

- **반고전 양자 — 연결 공식**: WKB 해(고전 허용/금지 영역, 외부)와 전환점 근처 Airy 해(내부)의 정합이 곧 WKB **연결 공식(connection formula)**이다(→ 4번 문서). MMAE가 Bohr–Sommerfeld 양자화의 골격을 제공한다.

- **천체역학 — 중력 어시스트**: 행성 근접 통과(내부, 빠른 굴절)와 행성간 궤도(외부, 느린 케플러 운동)를 정합해 스윙바이 궤도를 계산한다. 이른바 patched conics가 MMAE의 천체판이다.

공통점: **하나의 균일 전개로는 표현 불가능한 문제를, 영역별 전개 + 겹침 정합으로 정복한다.** 정합이라는 다리가 없으면 두 영역은 영원히 분리된 채 남는다.

---

## 🔍 직관의 함정

**함정 1: "내부해와 외부해를 그냥 더하면 된다."**

순진하게 $y_\text{in}+y_\text{out}$ 을 하면 겹침 영역에서 *공통 부분이 두 번 세어져* 틀린다. 경계층 안에서 외부해는 자기 값($\approx e$)을 더하고, 경계층 밖에서 내부해는 자기 고원값($a=e$)을 더한다. 두 영역 모두에서 공통값 $e$ 가 *중복 계상*된다. 합성해 공식은 반드시 **이 중복(겹침값)을 빼야** 한다: $y_\text{comp}=y_\text{in}+y_\text{out}-y_\text{overlap}$.

**함정 2: "정합은 두 해를 한 점에서 이으면 된다."**

특정 점 $x=x_0$ 에서 $y_\text{in}=y_\text{out}$ 으로 이으려는 시도는 *임의적*이고 틀린다. 어느 점을 고르느냐에 따라 답이 바뀐다. 올바른 정합은 *점*이 아니라 *극한*의 일치다 — 내부해를 바깥으로($\xi\to\infty$), 외부해를 안으로($x\to0$) 보낸 *점근 극한*이 같아야 한다. 겹침 영역은 한 점이 아니라 $\epsilon\ll x\ll1$ 의 넓은 띠다.

**함정 3: "겹침 영역이 항상 존재한다."**

존재가 *보장*되지는 않는다. 내부 스케일($\epsilon$)과 외부 스케일($1$) 사이에 "중간 영역"이 열려 있어야 정합이 가능하다 — 즉 $\epsilon\to0$ 에서 $\epsilon\ll x\ll1$ 띠가 비어 있지 않아야 한다. 두 스케일이 너무 가깝거나(예: $\epsilon$ 과 $\sqrt\epsilon$ 만 있고 그 사이가 비면) 추가 중간층이 끼면, 단순 2층 정합이 실패하고 *다층 정합*이 필요하다. 정합 가능성은 스케일 구조의 선물이지 공짜가 아니다.

---

## ⚙️ 제1원리 유도

### 무차원 소수 $\epsilon$ 와 두 조각 (요약) $\square$

문제 $\epsilon y''+y'+y=0$, $y(0)=0$, $y(1)=1$. 앞 문서들에서:
$$y_\text{out}(x)=e^{1-x}\quad(x=O(1)),\qquad Y_\text{in}(\xi)=a(1-e^{-\xi})\quad\Big(\xi=\frac x\epsilon=O(1)\Big).$$
$a$ 는 미정. 소수는 $\epsilon$. $\square$

### Prandtl 정합 — 두 극한의 일치 $\square$

**겹침 영역**은 두 스케일 사이의 띠다: $\epsilon\ll x\ll1$, 즉 $x\to0$ *이면서* $\xi=x/\epsilon\to\infty$. 이 영역을 양쪽에서 바라본다.

**(a) 내부해를 바깥에서 본다 — 내부해의 외부 극한.** 겹침 영역에서 $\xi\to\infty$ 이므로:
$$\lim_{\xi\to\infty}Y_\text{in}(\xi)=\lim_{\xi\to\infty}a(1-e^{-\xi})=a.$$
내부해는 경계층 밖으로 나가면 상수 $a$ 로 평평해진다.

**(b) 외부해를 안에서 본다 — 외부해의 내부 극한.** 겹침 영역에서 $x\to0$ 이므로:
$$\lim_{x\to0}y_\text{out}(x)=\lim_{x\to0}e^{1-x}=e^{1}=e.$$
외부해는 경계층 쪽으로 다가가면 값 $e$ 로 수렴한다.

**Prandtl 정합 조건**: 두 표현이 같은 겹침 영역을 묘사하므로, 거기서 값이 같아야 한다:
$$\boxed{\;\underbrace{\lim_{\xi\to\infty}Y_\text{in}}_{a}\;=\;\underbrace{\lim_{x\to0}y_\text{out}}_{e}\;}\;\Rightarrow\; a=e.$$
**미정 상수가 정해졌다.** 내부해는 이제 완전히 결정된다:
$$Y_\text{in}(\xi)=e\,(1-e^{-\xi})=e\,(1-e^{-x/\epsilon}).$$
정합이라는 한 줄이 잃어버린 자유도를 메웠다. $\square$

### 중간 변수 matching — 더 엄밀한 근거 $\square$

"$\xi\to\infty$"와 "$x\to0$"이 *같은* 겹침 영역을 가리킨다는 주장을 엄밀히 하려면 **중간 변수(intermediate variable)**를 쓴다. $\epsilon\ll\eta(\epsilon)\ll1$ 인 중간 스케일 $\eta$ 를 잡고
$$x_\eta=\frac{x}{\eta},\qquad \eta=\epsilon^\alpha,\;\;0<\alpha<1$$
로 놓으면, 겹침 영역은 $x_\eta=O(1)$ 에 대응한다(즉 $x=\eta\,x_\eta\to0$ 이고 $\xi=x/\epsilon=\eta x_\eta/\epsilon=\epsilon^{\alpha-1}x_\eta\to\infty$).

- 외부해를 중간 변수로: $y_\text{out}=e^{1-\eta x_\eta}\to e$ (since $\eta\to0$).
- 내부해를 중간 변수로: $Y_\text{in}=e(1-e^{-\epsilon^{\alpha-1}x_\eta})\to e$ (since $\epsilon^{\alpha-1}\to\infty$, 지수항 $\to0$).

**두 극한이 중간 변수에서 만난다: 둘 다 $e$.** $\alpha\in(0,1)$ 전 구간에서 일치하므로(특정 점이 아니라 띠 전체), 정합이 *임의 점 선택 없이* 성립한다. 이것이 함정 2를 피하는 엄밀한 장치다. **겹침은 점이 아니라 띠에서 일어난다.** $\square$

### 합성해 — 전 영역 균일해 $\square$

이제 내부·외부를 하나로 봉합한다. 핵심은 겹침에서 *중복 계상되는 공통값*(겹침값 $y_\text{overlap}$)을 빼는 것이다:
$$\boxed{\;y_\text{comp}(x)=y_\text{in}+y_\text{out}-y_\text{overlap}\;}$$
여기서 $y_\text{overlap}=a=e$ (정합값, 즉 두 극한의 공통값). 대입:
$$y_\text{comp}(x)=\underbrace{e(1-e^{-x/\epsilon})}_{y_\text{in}}+\underbrace{e^{1-x}}_{y_\text{out}}-\underbrace{e}_{y_\text{overlap}}=e^{1-x}-e\,e^{-x/\epsilon}.$$
$$\boxed{\;y_\text{comp}(x)=e^{1-x}-e^{1-x/\epsilon}.\;}$$

이 합성해를 검증하자:
- **경계층 안($x\to0$)**: $y_\text{comp}(0)=e^{1}-e^{1}=0$. ✓ **안쪽 조건 $y(0)=0$ 회복!**
- **바깥 끝($x=1$)**: $y_\text{comp}(1)=e^{0}-e^{1-1/\epsilon}=1-e^{1-1/\epsilon}\approx1$ (지수항 $\to0$). ✓ **바깥쪽 조건 $y(1)=1$ 회복!**
- **경계층 밖($\epsilon\ll x$)**: $e^{-x/\epsilon}\to0$ → $y_\text{comp}\to e^{1-x}=y_\text{out}$. ✓ 외부해 회복.
- **경계층 안($x\sim\epsilon$)**: $e^{1-x}\approx e$ → $y_\text{comp}\approx e-e\,e^{-x/\epsilon}=e(1-e^{-x/\epsilon})=Y_\text{in}$. ✓ 내부해 회복.

**합성해는 두 영역과 두 경계조건을 동시에, 전 영역에서 균일하게 만족한다.** 위수 붕괴로 잃었던 경계조건이 완전히 돌아왔다. 그리고 이 합성해는 앞 문서에서 본 *정확해*와 정확히 일치한다($e^{1-x}-e^{1-x/\epsilon}$). MMAE가 정확해를 — 정확해를 풀지 않고도 — 재구성했다. $\square$

> **합성해 레시피**: $y_\text{comp}=(\text{내부해})+(\text{외부해})-(\text{공통 극한})$. 공통 극한을 빼는 것이 중복 제거의 전부다. 더 높은 차수에서는 각 항을 차수별로 전개해 같은 레시피를 반복한다(van Dyke matching rule).

---

## 🧪 실험·관측 증거

### 실험 1 — 내부·외부·합성해를 수치 BVP와 정밀 대조

`solve_bvp`로 참값을 구하고, 외부해·내부해·합성해를 겹쳐 그려 **합성해만이 전 영역에서 참값과 일치**함을 본다.

```python
import numpy as np
from scipy.integrate import solve_bvp
import matplotlib.pyplot as plt

eps = 0.02
a = np.e   # Prandtl 정합으로 정해진 내부해 상수

def ode(x, y):
    return np.vstack([y[1], -(y[1] + y[0]) / eps])
def bc(ya, yb):
    return np.array([ya[0] - 0.0, yb[0] - 1.0])

xm = np.linspace(0, 1, 5000)
yg = np.zeros((2, xm.size)); yg[0] = xm
sol = solve_bvp(ode, bc, xm, yg, tol=1e-9, max_nodes=400000)
assert sol.status == 0, sol.message

x = np.linspace(0, 1, 5000)
y_num   = sol.sol(x)[0]
y_outer = np.exp(1 - x)
y_inner = a * (1 - np.exp(-x/eps))
y_comp  = y_outer + y_inner - a                 # 합성해 = 내부+외부-겹침(a)

fig, ax = plt.subplots(1, 2, figsize=(13, 5))
ax[0].plot(x, y_num,   'k',  lw=2.4, label='수치 BVP (참값)')
ax[0].plot(x, y_outer, 'b--', label='외부해')
ax[0].plot(x, y_inner, 'g:',  label='내부해 (a=e)')
ax[0].plot(x, y_comp,  'r-.', lw=1.8, label='합성해 = in+out−overlap')
ax[0].set_xlabel('x'); ax[0].set_ylabel('y'); ax[0].legend(); ax[0].grid(alpha=0.3)
ax[0].set_title(f'정합 점근 (ε={eps})')

# 합성해의 오차가 전 영역에서 작음을 로그로
ax[1].semilogy(x, np.abs(y_num - y_comp) + 1e-16, 'r', label='|참값 − 합성해|')
ax[1].semilogy(x, np.abs(y_num - y_outer) + 1e-16, 'b--', label='|참값 − 외부해|')
ax[1].semilogy(x, np.abs(y_num - y_inner) + 1e-16, 'g:', label='|참값 − 내부해|')
ax[1].set_xlabel('x'); ax[1].set_ylabel('절대오차'); ax[1].legend(); ax[1].grid(alpha=0.3, which='both')
ax[1].set_title('합성해만 전 영역에서 균일하게 작은 오차')
plt.tight_layout(); plt.show()

print(f"합성해 최대오차 (전 영역): {np.max(np.abs(y_num-y_comp)):.2e}")
print(f"외부해 최대오차:          {np.max(np.abs(y_num-y_outer)):.2e}")
print(f"내부해 최대오차:          {np.max(np.abs(y_num-y_inner)):.2e}")
print(f"합성해 경계조건: y(0)={y_comp[0]:.3e}, y(1)={y_comp[-1]:.4f}")
```

**관측 결과**: 외부해는 경계층 안에서, 내부해는 경계층 밖에서 각각 $O(1)$ 오차를 낸다. 그러나 **합성해의 최대오차는 $O(\epsilon)$** 수준으로 전 영역에서 균일하게 작다(출력에서 외부·내부해보다 약 100배 작음). 합성해의 경계값은 $y(0)\approx0$, $y(1)\approx1$ — 두 경계조건 모두 회복. 정합이 잃어버린 자유도를 정확히 메웠다는 직접 증거다.

### 실험 2 — 정합값 $a=e$ 의 검증과 합성해 수렴률

정합으로 정한 $a=e$ 가 옳은지, 그리고 합성해 오차가 $\epsilon\to0$ 에서 $O(\epsilon)$ 으로 줄어드는지(MMAE의 1차 정확도) 측정한다.

```python
import numpy as np
from scipy.integrate import solve_bvp

def solve_num(eps):
    def ode(x, y): return np.vstack([y[1], -(y[1] + y[0]) / eps])
    def bc(ya, yb): return np.array([ya[0], yb[0] - 1.0])
    xm = np.linspace(0, 1, 6000); yg = np.zeros((2, xm.size)); yg[0] = xm
    sol = solve_bvp(ode, bc, xm, yg, tol=1e-10, max_nodes=600000)
    return sol

print("정합값 검증: 경계층 고원값 vs 외부해 내부극한(e)")
print(f"{'ε':>8} {'층 고원값':>12} {'e=2.71828':>12} {'합성해 최대오차':>16}")
for eps in [0.05, 0.02, 0.01, 0.005, 0.002]:
    sol = solve_num(eps)
    x = np.linspace(0, 1, 8000); y = sol.sol(x)[0]
    # 경계층 밖이지만 외부 감쇠 전인 지점(예: x=0.05~0.1)의 평균 ≈ 외부해 ≈ a 부근
    plateau = np.mean(y[(x > 8*eps) & (x < 8*eps + 0.02)])  # 층 직후
    y_comp = np.exp(1-x) - np.exp(1 - x/eps)
    err = np.max(np.abs(y - y_comp))
    # 외부해 내부극한 e 와 비교(층 직후 값을 e^{1-x}로 외삽하면 e 에 수렴)
    print(f"{eps:8.3f} {plateau*np.exp(8*eps):12.5f} {np.e:12.5f} {err:16.2e}")

# 합성해 오차의 ε-스케일링
import numpy as np
eps_list = np.array([0.05, 0.02, 0.01, 0.005, 0.002])
errs = []
for eps in eps_list:
    sol = solve_num(eps); x = np.linspace(0,1,8000); y = sol.sol(x)[0]
    errs.append(np.max(np.abs(y - (np.exp(1-x)-np.exp(1-x/eps)))))
errs = np.array(errs)
p = np.polyfit(np.log(eps_list), np.log(errs), 1)[0]
print(f"\n합성해 오차 멱지수 p = {p:.2f}  (MMAE 1차이론 예측: 1.0, 즉 O(ε))")
```

**관측 결과**: 경계층 직후 값을 외부해로 외삽하면 $e=2.71828$ 에 수렴 — **정합값 $a=e$ 가 수치로 확인된다.** 합성해 오차의 로그-로그 기울기 $p\approx1$ 로, 1차 MMAE가 $O(\epsilon)$ 정확도를 줌이 측정된다. 더 정밀하게 하려면 각 해를 $\epsilon$ 의 다음 차수까지 전개해 다시 정합하면 된다(van Dyke). **정합은 임의의 봉합이 아니라, 정확한 정량적 예측을 내놓는 절차다.**

---

## 🔬 경계

**이 근사가 깨지는 구체적 지점**: MMAE는 **겹침 영역이 존재할 때만** 작동한다. 정합 조건 "$\lim_{\xi\to\infty}Y_\text{in}=\lim_{x\to0}y_\text{out}$"이 성립하려면 두 극한이 *유한하고 같아야* 한다. 만약 내부해가 $\xi\to\infty$ 에서 발산하거나($Y_\text{in}\sim\xi$ 처럼 늘면), 또는 외부해의 내부 극한이 내부해의 외부 극한과 *다르면*, 단순 2층 정합이 깨진다. 이는 보통 **중간층(intermediate layer)**이 빠졌다는 신호다 — 두 스케일 사이에 제3의 스케일이 숨어 있다.

날카로운 경계 — **다층 구조(triple-deck)**: 고 Reynolds 수 유동의 박리 근처에서는 경계층이 *세 겹*(상층·중층·하층, triple-deck)으로 쪼개진다. 단일 내부/외부 정합으로는 표현 불가능하고, 세 영역을 순차 정합해야 한다. 본 예제의 깔끔한 2층 그림은 박리·천이가 없을 때만의 사치다.

가장 위험한 경계 — **전환점에서 정합의 형태 변화**: $y'$ 계수가 영역 내에서 0이 되는 전환점($p(x_*)=0$)에서는 내부해가 단순 지수 $a(1-e^{-\xi})$ 가 아니라 **Airy 함수**가 된다(두께 $\epsilon^{1/3}$, → 2번 문서 문제 2). 이때 정합은 "상수 = 상수"가 아니라 Airy 함수의 점근 거동(진동 ↔ 지수 감쇠)과 양쪽 WKB 해를 잇는 **연결 공식**이 된다. WKB(4번 문서)의 핵심 난점이 바로 이 전환점 정합이다 — **정합의 형태 자체가 바뀌는 곳에 양자 터널링이라는 새 물리가 산다.**

---

## 🧬 횡단 원리

정합 점근전개는 Physis의 **"스케일을 잇는 다리"** 원리의 정수다.

- **다중 스케일과의 통일**: Chapter 2의 다중 스케일은 빠른/느린 *시간*을 한 전개 안에 공존시켜(균일 전개) 영년항을 제거했다. MMAE는 빠른/느린 *공간*을 따로 전개한 뒤 *정합*으로 잇는다(영역 분할 전개). 둘은 비균일성을 다루는 두 전략 — *공존* vs *분할-정합* — 이며, 문제 구조에 따라 한쪽이 자연스럽다. 경계층처럼 영역이 *공간적으로* 분리되면 MMAE가, 진동처럼 *모든 시점에서* 두 척도가 섞이면 다중 스케일이 맞다.

- **재규격화군과의 깊은 유사(→ Ch7-02)**: 정합 조건 "내부해의 외부 극한 = 외부해의 내부 극한"은 RG의 **정합 조건(matching condition)** — 고에너지 이론과 저에너지 유효이론이 어떤 스케일에서 같은 물리를 줘야 한다 — 와 구조가 동일하다. 실제로 *RG-개선 섭동론*은 MMAE를 RG 언어로 재서술한 것이며(Chen–Goldenfeld–Oono, 1996), 겹침 영역의 임의성을 RG 흐름으로 흡수한다. 정합은 RG의 원시적 형태다.

- **유효이론과의 연결(→ Ch7-03)**: 외부해는 "느린 자유도만 남긴 유효 동역학", 내부해는 "빠른 자유도를 해소하는 미시 이론"으로 읽을 수 있다. 정합은 두 기술(description)을 봉합하는 *매칭*이며, 이는 EFT에서 고에너지를 적분해 내리며 저에너지 결합상수를 *맞추는* 절차와 정확히 같다. 합성해 = 전 스케일 유효 기술.

---

## 🪜 창발

정합과 그 깨짐은 위 레이어에서 새 물리를 낳는다.

- **연결 공식 → 양자 터널링·양자화(L3)**: 전환점에서 WKB 해(외부)와 Airy 해(내부)의 정합이 곧 연결 공식이고, 이것이 터널링 확률·Bohr–Sommerfeld 양자화 $\oint p\,dx=(n+\tfrac12)2\pi\hbar$ 를 낳는다(→ 4번 문서). 정합이 *형태를 바꾸는* 전환점에 고전이 못 보는 양자 현상이 창발한다.

- **Triple-deck → 박리·천이(L1, L6)**: 단순 2층 정합이 깨지고 세 겹 구조가 필요해지는 곳이 정확히 유동 박리·후류 형성의 자리다. 정합 구조의 복잡화가 난류 천이라는 창발의 전조다(→ Ch5-04).

- **QSSA 정합 → 거시 속도론(L2)**: 빠른 초기층과 느린 반응의 정합이 효소 반응의 Michaelis–Menten 속도식을 *창발*시킨다. 미시 화학 동역학의 정합이 측정 가능한 거시 속도 상수($k_\text{cat}$, $K_M$)를 정의한다. 정합값이 곧 거시 관측량이다.

핵심: **정합값은 단순한 봉합 상수가 아니라, 두 스케일이 만나는 곳에서 측정 가능한 물리량(터널링 확률·반응 상수·항력 계수)으로 응결한다.** 그 봉합이 깨지는 곳(전환점·박리)에 더 깊은 물리가 있다.

---

## 📐 예측·반증

정합 점근전개는 다음의 **검증 가능한 예측**을 낳는다.

1. **정합값 예측**: 내부해 상수 $a=\lim_{x\to0}y_\text{out}=e$. 실험 2가 경계층 고원의 외삽으로 $e$ 를 확인. **반증 조건**: 측정된 고원값이 외부해의 내부 극한과 다르면 — 정합이 깨졌거나 중간층이 누락된 것. 이는 단순 2층 그림의 실패 신호다.

2. **합성해 정확도 예측**: 1차 MMAE 합성해 오차는 $O(\epsilon)$. 실험 2가 멱지수 $\approx1$ 로 확인. **반증 조건**: 오차가 $O(1)$ 로 머물거나 $\epsilon\to0$ 에서 줄지 않으면 정합 구조가 틀렸다 — 잘못된 두께나 빠진 영역.

3. **경계조건 회복 예측**: 합성해는 $y(0)=0$, $y(1)=1$ 을 모두 만족해야 한다(정확히는 $\epsilon\to0$ 에서 지수적으로 정확히). 실험 1이 $y(0)\approx0$, $y(1)\approx1$ 확인. **반증 조건**: 합성해가 한 경계조건만 만족하면 — overlap 빼기(중복 제거)를 빠뜨렸거나 정합이 부정확하다.

**적용역**: 겹침 영역이 존재하는(스케일이 충분히 분리된) 선형/약비선형 2층 경계층 문제에서 정확하다. 전환점·박리·다층 구조에서는 연결 공식이나 다층 정합으로 확장해야 하며, 그 확장이 필요한 곳 자체가 새 물리의 위치다.

---

## 🤔 다음 질문

정합이라는 한 줄("내부해의 외부 극한 = 외부해의 내부 극한")이 미정 상수 $a=e$ 를 고정했고, 합성해 $e^{1-x}-e^{1-x/\epsilon}$ 가 두 경계조건을 모두 회복하며 정확해와 일치함을 보았다. 특이 섭동의 3부작 — 진단(1), 두께(2), 정합(3) — 이 완성되었다.

이제 가장 어려운 경우가 남았다. **전환점.** 본문이 반복해 경고했듯, $y'$ 계수(혹은 양자의 운동량 $p$)가 영역 내에서 0이 되면 내부해가 단순 지수가 아니라 **Airy 함수**가 되고, 정합은 "상수=상수"가 아니라 진동해와 감쇠해를 잇는 **연결 공식**이 된다.

1. 천천히 변하는 매질($\hbar\to0$)에서 파동 $\psi\sim e^{iS/\hbar}$ 는 어떻게 전개되며, 위상 $S=\int p\,dx$ 는 무엇을 뜻하는가? — 다음 문서 **[WKB 근사](04-wkb.md)**.

2. 전환점 $p\to0$ 에서 WKB가 붕괴할 때, Airy 정합이 어떻게 고전 허용 영역의 진동과 금지 영역의 지수 감쇠를 잇고, 그것이 터널링 확률 $T\sim e^{-2\int|p|dx/\hbar}$ 를 주는가? — WKB 문서가 본 챕터의 정합 기술을 양자로 끌어올린다(→ L3).

정합은 공간에서 시작해 양자로 간다. 다음 문서가 그 다리를 건넌다.

---

🧩 **Principle** — 정합 조건 "내부해의 외부 극한 = 외부해의 내부 극한"($a=\lim_{x\to0}y_\text{out}=e$)이 미정 상수를 고정한다. 합성해 $y_\text{comp}=y_\text{in}+y_\text{out}-y_\text{overlap}=e^{1-x}-e^{1-x/\epsilon}$ 는 중복을 빼 전 영역 균일해가 되고, 잃었던 두 경계조건을 모두 회복한다.

🔬 **Boundary** — MMAE는 겹침 영역이 존재할 때만 작동한다. 중간층이 빠지면 정합이 깨지고(triple-deck), 전환점 $p\to0$ 에서는 내부해가 Airy 함수가 되어 정합이 연결 공식으로 형태를 바꾼다.

🪜 **Emergence** — 정합값은 측정 가능한 물리량으로 응결한다: 전환점 연결 공식 → 터널링·양자화(L3), triple-deck → 박리·천이(L1, L6), QSSA 정합 → 효소 반응 상수(L2).

---

## 🤔 연습문제

### 문제 1 (기초) — 합성해 직접 구성

$\epsilon y''+y'=1$, $y(0)=0$, $y(1)=2$ ($\epsilon\ll1$)의 외부해, 내부해(경계층 $x=0$), 정합값, 합성해를 구하라.

<details><summary>해설</summary>

**외부해**: $\epsilon\to0$ → $y_\text{out}'=1\Rightarrow y_\text{out}=x+C$. 바깥쪽 조건 $y(1)=2\Rightarrow1+C=2\Rightarrow C=1$. **$y_\text{out}=x+1$.** ($x=0$ 에서 $1\ne0$, 안쪽 위반.)

**내부해**: $\xi=x/\epsilon$, 늘림 → $Y''+Y'=\epsilon\to0$, 즉 $Y''+Y'=0\Rightarrow Y=a+be^{-\xi}$. 안쪽 조건 $Y(0)=0\Rightarrow a+b=0\Rightarrow Y_\text{in}=a(1-e^{-\xi})$.

**정합**: $\lim_{\xi\to\infty}Y_\text{in}=a$, $\lim_{x\to0}y_\text{out}=1$. 따라서 $\boxed{a=1}$. $Y_\text{in}=1-e^{-x/\epsilon}$.

**합성해**: $y_\text{comp}=y_\text{in}+y_\text{out}-y_\text{overlap}=(1-e^{-x/\epsilon})+(x+1)-1=\boxed{x+1-e^{-x/\epsilon}}$.

검증: $y_\text{comp}(0)=0+1-1=0$ ✓, $y_\text{comp}(1)=1+1-e^{-1/\epsilon}\approx2$ ✓. 두 조건 회복. $\square$
</details>

### 문제 2 (심화) — 중간 변수로 정합 엄밀화

문제 1의 결과를 중간 변수 $x_\eta=x/\eta$, $\eta=\epsilon^{1/2}$ 로 다시 정합하라. 외부해와 내부해를 $x_\eta$ 로 표현해 둘의 극한이 겹침 영역에서 같음을 보여라.

<details><summary>해설</summary>

$\eta=\sqrt\epsilon$, $x=\eta x_\eta=\sqrt\epsilon\,x_\eta$. 겹침은 $x_\eta=O(1)$, 즉 $x=\sqrt\epsilon\,x_\eta\to0$ 이고 $\xi=x/\epsilon=x_\eta/\sqrt\epsilon\to\infty$.

**외부해를 중간 변수로**: $y_\text{out}=x+1=\sqrt\epsilon\,x_\eta+1\xrightarrow{\epsilon\to0}1$.

**내부해를 중간 변수로**: $Y_\text{in}=1-e^{-\xi}=1-e^{-x_\eta/\sqrt\epsilon}\xrightarrow{\epsilon\to0}1-0=1$ (since $x_\eta/\sqrt\epsilon\to\infty$).

**두 극한이 모두 $1$** — 중간 변수의 모든 $x_\eta=O(1)$ 에서 일치한다. 이것이 정합값 $a=1$ 이 *특정 점이 아니라 겹침 띠 전체에서* 성립함을 보인다.

더 나아가, $\eta=\epsilon^\alpha$ ($0<\alpha<1$) 어느 것을 잡아도: 외부해 $\to1$ (since $\epsilon^\alpha\to0$), 내부해 $\to1$ (since $\xi=x_\eta\epsilon^{\alpha-1}\to\infty$, $\alpha<1$). $\alpha$ 무관하게 정합값이 $1$ 로 robust — 중간 변수 matching의 본질이다: **정합은 겹침 영역의 폭 전체에 걸쳐 성립해야 하며, 특정 척도 선택에 의존하지 않는다.** $\square$
</details>

### 문제 3 (논문 비평) — Van Dyke matching rule의 한계

Milton Van Dyke의 *Perturbation Methods in Fluid Mechanics*(1964)는 "$m$차 내부해의 $n$차 외부 전개 = $n$차 외부해의 $m$차 내부 전개"라는 **van Dyke matching rule**을 정식화했다. 이 규칙이 본문의 Prandtl 정합을 고차로 일반화함을 설명하고, 이 규칙이 *실패*하는 알려진 경우(중간층·로그 항)를 비판적으로 논하라.

<details><summary>해설</summary>

**일반화의 내용**: 본문 1차 정합은 "내부해 외부극한($a$) = 외부해 내부극한($e$)"의 상수 일치였다. Van Dyke 규칙은 이를 *전개 차수*로 끌어올린다 — 내부해를 외부 변수로 다시 전개해 $n$차까지 자른 것과, 외부해를 내부 변수로 전개해 $m$차까지 자른 것이 겹침 영역에서 항별로 같아야 한다. 이로써 각 차수의 미정 상수가 순차 결정되어, $O(\epsilon^2), O(\epsilon^3),\dots$ 합성해를 체계적으로 쌓을 수 있다. Prandtl 정합은 $m=n=0$ 의 특수 경우.

**실패 경우 1 — 로그 항(switchback)**: 어떤 문제(예: 저 Reynolds 수 원통 주위 흐름, Stokes 역설)에서는 전개에 $\epsilon^n(\ln\epsilon)^m$ 항이 끼어든다. Van Dyke 규칙을 순진하게 적용하면 항의 짝이 맞지 않아 *switchback*(낮은 차수 항이 높은 차수 정합에서 되살아남)이 일어나고, 단순 차수 매칭이 모호해진다. 로그 게이지를 명시적으로 다뤄야 한다.

**실패 경우 2 — 중간층**: 본문이 경고한 대로, 내부·외부 사이에 제3의 스케일(중간층)이 있으면 van Dyke 규칙의 "두 영역" 전제가 깨진다. Triple-deck처럼 세 영역을 순차 정합해야 하고, 두 영역만 가정한 매칭은 모순된 상수를 준다.

**비판적 평가**: Van Dyke 규칙은 실용적으로 강력하지만 *알고리즘적 처방*이지 *정리*가 아니다 — Fraenkel(1969) 등이 규칙이 형식적으로 실패하는 반례를 제시했다. 더 엄밀한 기반은 본문의 중간 변수(intermediate variable) matching이며(Kaplun, Lagerstrom), 이는 겹침 영역의 존재를 *명시적 가정*으로 드러낸다. 교훈: **정합 규칙은 겹침 영역이 단순할 때의 지름길이고, 그 단순성이 깨지는 곳(로그·중간층·전환점)이 바로 더 깊은 구조의 신호다** — 정확히 Physis의 "근사가 깨지는 곳에 새 물리" 명제의 수학적 사례. $\square$
</details>

---
<div align="center">

[◀ 이전: 경계층](02-boundary-layer.md) · [📚 README](../README.md) · [다음: WKB 근사 ▶](04-wkb.md)

</div>

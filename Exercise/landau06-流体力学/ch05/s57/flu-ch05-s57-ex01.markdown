## 题面

> [中文第 6 卷 · §57 · 第 1 题 · 原书 PDF 第 266 页 · TeX](../../../../ConvertedLatex%28CN%29/06Fluid%20Mechanics/chapters/ch05-ex-s57-problems.tex) / [英文第 6 卷 · §57 · 第 1 题 · 原书 PDF 第 237 页 · TeX](../../../../ConvertedLatex%28EN%29/06Fluid%20Mechanics/chapters/ch05-ex-s57-problems.tex)

竖直圆柱管内充满流体，沿管轴维持恒定的温度梯度。求下列两种情况下流体开始发生对流的临界瑞利数。

- （a）管壁理想导热。
- （b）管壁绝热。

## 解答

### 解题思路

用管半径作长度单位，把临界扰动的温度方程和竖直动量方程合并为截面上的四阶方程。圆形边界使方程可以按角向阶数分解。比较各阶的最小本征值，再用两种热边界条件分别求根。

### 临界方程与轴向模式的选择

设 $R$ 为管半径，$z$ 竖直向上，基本态温度梯度为 $\mathrm dT_0/\mathrm dz=-A$，其中 $A>0$。以 $R$、$\chi/R$ 和 $AR$ 分别作长度、速度和温度扰动的单位。记 $\chi$ 为热扩散率，$\nu$ 为运动黏度，$\beta$ 为体膨胀系数，则

$$
Ra=\frac{g\beta A R^4}{\nu\chi}.
$$

设 $\boldsymbol v$、$\tau$、$w$ 分别为无量纲速度、温度扰动和压力扰动。由于向上运动的流体比新位置的环境更暖，线性温度方程带有正的源项 $v_z$。在定常临界点，方程为

$$
-\Delta\boldsymbol v+\nabla w
=Ra\,\tau\,\boldsymbol e_z,
\qquad
-\Delta\tau=v_z,
\qquad
\nabla\cdot\boldsymbol v=0.
$$

因此，轴向不变时有 $\Delta_2\tau=-v_z$。材料中写成 $\Delta_2\tau=v_z$ 的一行与浮力项采用的符号不相容，也无法导出下文的正本征值方程。这里 $\Delta_2$ 是横截面拉普拉斯算符。

对足够长的管，可按轴向波数 $q$ 分解扰动。正 $Ra$ 下，线性演化方程可通过对速度与温度作常量加权，使浮力项和温度源项互为伴随，扩散项也分别自伴，因此增长率为实数，临界点可取零增长率。对给定 $q$，用温度方程消去 $\tau$ 后，临界瑞利数是下列商的最小值

$$
\frac{\displaystyle\int
\bigl(|\nabla_\perp\boldsymbol v|^2+q^2|\boldsymbol v|^2\bigr)\,\mathrm dS}
{\displaystyle
\left\langle v_z,(-\Delta_2+q^2)^{-1}v_z\right\rangle}.
$$

这里 $\nabla_\perp$ 是截面梯度，$\langle\cdot,\cdot\rangle$ 是截面内积，逆算符服从相应的温度边界条件。该商由动量方程乘速度并积分得到，也可对满足不可压缩和无滑移条件的速度作变分得到。绝热且 $q=0$ 时，在截面零均值空间取逆。

对 $q\ne0$，不可压缩与管壁不可穿透给出 $\int v_z\,\mathrm dS=0$。取同一个 $v_z$ 构造轴向不变的试探速度 $v_z\boldsymbol e_z$，它仍满足无滑移、不可压缩和零净流量条件。这样分子减小，分母则因去掉逆算符中的正项 $q^2$ 而增大。因此，轴向周期扰动的阈值高于轴向不变模式的最低阈值。

### 截面本征方程和角向阶数

令 $\boldsymbol v=v(r,\varphi)\boldsymbol e_z$，其中 $r$ 已用管半径归一化。横向动量方程说明 $w$ 只依赖于 $z$，轴向动量方程又要求 $P=\partial_z w$ 为常量。因此

$$
\Delta_2v=-Ra\,\tau+P,
\qquad
\Delta_2\tau=-v,
\qquad
\Delta_2^2v=Ra\,v.
$$

管壁上 $v=0$。理想导热时 $\tau=0$，绝热时 $\partial_r\tau=0$。此外 $\int v\,\mathrm dS=0$。

设 $k^4=Ra$。按角变量分离后，取任一阶 $n$ 的角因子 $\cos n\varphi$，轴心正则的径向解是 $J_n(kr)$ 和 $I_n(kr)$ 的线性组合，其中 $J_n$ 是贝塞尔函数，$I_n$ 是修正贝塞尔函数。这两项分别满足 $\Delta_2v=-k^2v$ 和 $\Delta_2v=k^2v$。对 $n\ge1$，角向积分自动保证零净流量，常量压力梯度 $P$ 也不进入该角向分量。

在 $n\ge1$ 中，最低阈值出现在 $n=1$。这一点可由上面的变分商看出。对同一径向速度，把阶数从 $1$ 增至 $n$，分子里的角向梯度项由 $|v|^2/r^2$ 增至 $n^2|v|^2/r^2$。同时，温度径向算符 $-\Delta_2$ 增加正项 $(n^2-1)/r^2$，所以逆算符的二次型减小。由此 $n>1$ 的阈值更高。

轴对称模式 $n=0$ 须单独施加零净流量。写 $v=aJ_0(kr)+bI_0(kr)$，由 $v(1)=0$ 及 $\int_0^1 rv\,\mathrm dr=0$ 得

$$
aJ_0(k)+bI_0(k)=0,
\qquad
aJ_1(k)+bI_1(k)=0.
$$

故正根须满足 $J_1(k)I_0(k)-J_0(k)I_1(k)=0$。设 $j_{0,1}$ 和 $j_{1,1}$ 分别为 $J_0$ 和 $J_1$ 的第一正零点。对于 $0<k<j_{0,1}$，$J_0(kr)$ 随 $r$ 递减且为正，而 $I_0(kr)$ 随 $r$ 递增。由积分恒等式

$$
\frac{J_1(k)}{k}=\int_0^1 rJ_0(kr)\,\mathrm dr,
\qquad
\frac{I_1(k)}{k}=\int_0^1 rI_0(kr)\,\mathrm dr
$$

可得 $J_1/J_0>k/2>I_1/I_0$。在 $j_{0,1}\le k\le j_{1,1}$，行列式也为正，因为 $J_0\le0$、$J_1\ge0$ 且两者不会同时为零。因此，轴对称模式的正根高于 $j_{1,1}$。

### （a）管壁理想导热

对 $n=1$，同时满足 $v(1,\varphi)=0$ 和轴心正则性的解，以及由动量方程求得的温度，为

$$
\begin{aligned}
v&=v_0\cos\varphi\,
\bigl[J_1(kr)I_1(k)-I_1(kr)J_1(k)\bigr],\\
\tau&=\frac{v_0}{k^2}\cos\varphi\,
\bigl[J_1(kr)I_1(k)+I_1(kr)J_1(k)\bigr].
\end{aligned}
$$

在 $r=1$ 处令 $\tau=0$，得到 $J_1(k)I_1(k)=0$。由于 $I_1(k)>0$，第一正根是 $k=j_{1,1}\simeq3.8317$，所以

$$
\boxed{Ra_{\mathrm{cr}}^{(a)}=j_{1,1}^4\simeq216.}
$$

### （b）管壁绝热

对同一个 $n=1$ 解，在 $r=1$ 处令 $\partial_r\tau=0$，得到

$$
J_1'(k)I_1(k)+I_1'(k)J_1(k)=0.
$$

利用 $J_1'=J_0-J_1/k$ 和 $I_1'=I_0-I_1/k$，在所求第一正根处可写为

$$
\frac{J_0(k)}{J_1(k)}+\frac{I_0(k)}{I_1(k)}=\frac{2}{k}.
$$

第一正根约为 $2.87$，小于 $j_{1,1}$，故

$$
\boxed{Ra_{\mathrm{cr}}^{(b)}\simeq68.}
$$

两种情况下，临界流动均因 $\cos\varphi$ 因子而在穿过轴线的一个竖直平面两侧反号，一侧上升，另一侧下降。对这一轴向不变的纯轴向流动，速度和温度的非线性平流项都含有 $\partial_z$，因而恒为零。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. We seek a solution of (57.2) - (57.4) in which the convective velocity v is everywhere parallel to the axis of the pipe (the z-axis) and the flow pattern does not vary along this axis, i.e. $v_{z} = v, \tau$ and $\partial w / \partial z$ depend only on the coordinates in the plane of the pipe cross-section.§ The equations become

$$
\partial w / \partial x = \partial w / \partial y = 0, \quad \triangle_ {2} v = - \mathcal {R} \tau + \partial w / \partial z, \quad \triangle_ {2} \tau = v,
$$

where $\mathcal{R} = \beta gAR^4 /\chi v$ and $R$ is the pipe radius. From the first two, it follows that $\partial w / \partial z =$ constant; eliminating $\tau$ from the others, we find $\triangle_2^2 v = \mathcal{R}v$ . On the walls of the pipe $(r = 1)$ we must have $v = 0$ and $\tau = 0$ for case a, $\partial \tau /\partial r = 0$ for case b. In addition, the total mass flux through a cross-section of the pipe must be zero.

The equation has solutions of the form $J_{n}(kr)\cos n\phi$ and $I_{n}(kr)\cos n\phi$ , where $J_{n}$ and $I_{n}$ are Bessel functions with real and imaginary argument respectively, $k^{4} = \mathcal{R}$ , $r$ and $\phi$ are polar coordinates in the pipe cross-section. The onset of convection corresponds to the solution for which $\mathcal{R}$ is least. This is found to be the solution with $n = 1$ :

$$
\begin{array}{l} v = v _ {0} \cos \phi [ J _ {1} (k r) I _ {1} (k) - I _ {1} (k r) J _ {1} (k) ], \\ \tau = (v _ {0} / \mathcal {R} ^ {\frac {1}{2}}) \cos \phi [ J _ {1} (k r) I _ {1} (k) + I _ {1} (k r) J _ {1} (k) ], \end{array}
$$

<!-- Source PDF p. 238 -->

with the gradient $\partial w / \partial z = 0$ . The flow described by these formulae is antisymmetrical about a vertical plane through the pipe axis bisecting the cavity; the fluid descends in one half and rises in the other. The solution shown satisfies the condition $v = 0$ for $r = 1$ . In case a, the condition $\tau = 0$ leads to $J_{1}(k) = 0$ ; its smallest root gives $\mathcal{R}_{\mathrm{cr}} = k^{4} = 216$ . In case b, the condition $\partial \tau / \partial r = 0$ leads to

$$
\frac {J _ {0} (k)}{J _ {1} (k)} + \frac {I _ {0} (k)}{I _ {1} (k)} = \frac {2}{k}.
$$

The smallest root gives $R_{cr}=68$ .

<!-- Source footnote, PDF p. 237 -->
§ The equations also have solutions periodic in the z-direction, which contain a factor $e^{ikz}$ . These, however, all give higher values of $R_{cr}$ . It should be noted that the solution under consideration with k = 0 also satisfies the exact (not linearized) equations (57.10), since the non-linear terms $(\mathbf{v} \cdot \text{grad})\mathbf{v}$ and $v \cdot \text{grad} \tau$ vanish identically.

---

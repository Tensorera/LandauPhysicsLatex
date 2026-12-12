## 题面

> [中文第 3 卷 · §76 · 第 4 题 · 原书 PDF 第 279 页 · TeX](../../../../ConvertedLatex%28CN%29/03Quantum%20Mechanics/chapters/ch10-ex-s76-problems.tex) / [英文第 3 卷 · §76 · 第 4 题 · 原书 PDF 第 302 页 · TeX](../../../../ConvertedLatex%28EN%29/03Quantum%20Mechanics/chapters/ch10-ex-s76-problems.tex)

计算基态氢原子的静电极化率。采用固定原子核的非相对论近似和高斯单位制，玻尔半径为 $a_{\mathrm B}=\hbar^2/(me^2)$，其中 $m$ 为电子质量，$e=|e|$ 为元电荷大小。

## 解答

### 解题思路

氢原子 $1s$ 态球对称，取电场沿 $z$ 轴即可求出标量极化率。二阶微扰的求和可以改写为求解一个由 $z\psi_0$ 驱动的方程，而这个源项的角向依赖只有 $\cos\theta$，所以只需解一个径向方程。

### 把二阶微扰化为非齐次方程

记无场哈密顿量、归一化基态和基态能量为

$$
\hat H_0=-\frac{\hbar^2}{2m}\nabla^2-\frac{e^2}{r},
\qquad
\psi_0(r)=\frac{1}{\sqrt{\pi a_{\mathrm B}^3}}e^{-r/a_{\mathrm B}},
\qquad
\hat H_0\psi_0=E_0\psi_0.
$$

电子带电 $-e$，在沿 $z$ 轴的均匀电场中有 $\hat V=e\mathcal E z$。基态的宇称使一阶位移为零。定义二阶位移 $\Delta E^{(2)}=-\frac12\alpha\mathcal E^2$，则

$$
\alpha=2e^2\sum_{k\ne0}\frac{|\langle k|z|0\rangle|^2}{E_k-E_0},
$$

其中求和包括连续谱积分。引入与基态正交的函数 $\chi$，令

$$
(\hat H_0-E_0)\chi=z\psi_0.
$$

因为 $z\psi_0$ 与 $\psi_0$ 正交，方程在基态的正交补空间上可解。将 $\chi$ 展开到无场本征态中可见，$\langle k|\chi\rangle=\langle k|z|0\rangle/(E_k-E_0)$，故

$$
\alpha=2e^2\langle 0|z|\chi\rangle.
$$

这一写法与材料中的辅助算符法等价，其中 $\hat b\psi_0=-\mathrm{i}\hbar^2\chi/m$。若使用 $\hat b$，由 $z=(m/\hbar)\,\mathrm d\hat b/\mathrm dt$ 和海森堡方程得到的交换子系数是 $\mathrm{i}m/\hbar^2$。

### 求径向响应

由于 $z=r\cos\theta$，取 $\chi=\psi_0 F(r)\cos\theta$。记 $g=F(r)\cos\theta$，使用基态方程消去乘积中与 $g$ 成正比的项，得

$$
(\hat H_0-E_0)(\psi_0 g)
=-\frac{\hbar^2}{2m}
\left(\psi_0\nabla^2g+2\nabla\psi_0\cdot\nabla g\right).
$$

角函数 $\cos\theta$ 对应 $l=1$，其球面拉普拉斯本征值是 $-2$。再用 $\psi_0'/\psi_0=-1/a_{\mathrm B}$，径向方程成为

$$
\frac12F''+\left(\frac1r-\frac1{a_{\mathrm B}}\right)F'
-\frac{F}{r^2}=-\frac{m}{\hbar^2}r.
$$

令 $F=cr+dr^2$。代入后左边等于 $2d-c/a_{\mathrm B}-2dr/a_{\mathrm B}$，所以

$$
d=\frac{ma_{\mathrm B}}{2\hbar^2},
\qquad
c=2a_{\mathrm B}d,
\qquad
F(r)=\frac{ma_{\mathrm B}}{\hbar^2}r
\left(a_{\mathrm B}+\frac r2\right).
$$

这一解使 $\chi$ 在原点正则、在无穷远平方可积。若有两个满足这些条件的 $l=1$ 解，它们的差将是能量为 $E_0$ 的 $l=1$ 本征态。氢原子的 $E_0$ 只对应 $1s$ 态，故这类解唯一。

### 计算极化率

用 $z=r\cos\theta$ 和球对称基态的 $\langle\cos^2\theta\rangle_0=1/3$，有

$$
\alpha=\frac{2e^2}{3}\langle rF(r)\rangle_0
=\frac23\left(a_{\mathrm B}\langle r^2\rangle_0
+\frac12\langle r^3\rangle_0\right).
$$

归一化基态给出的径向矩为

$$
\langle r^n\rangle_0
=\frac{4}{a_{\mathrm B}^3}
\int_0^\infty r^{n+2}e^{-2r/a_{\mathrm B}}\,\mathrm dr
=\frac{(n+2)!}{2^{n+1}}a_{\mathrm B}^{n}.
$$

代入 $\langle r^2\rangle_0=3a_{\mathrm B}^2$ 和 $\langle r^3\rangle_0=\frac{15}{2}a_{\mathrm B}^3$，得

$$
\boxed{\alpha=\frac92a_{\mathrm B}^3}.
$$

极化率为正，故二阶电场位移为负。在高斯单位制中 $\alpha$ 具有体积量纲。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. Owing to the spherical symmetry of the $s$ state, the polarizability tensor is a scalar $(\alpha_{ik} = \alpha \delta_{ik})$ , for which we have, according to (76.5),

$$
\alpha = - 2 e ^ {2} \sum_ {k} \frac {| z _ {0 k} | ^ {2}}{E _ {0} - E _ {k}};
$$

the dipole moment of the electron is $d_{z} = \varepsilon z$ , and $E_{0}$ is the energy of the ground state. We define an auxiliary operator $\hat{b}$ by

$$
z = \frac {m}{\hbar} \frac {\mathrm{d} \hat {b}}{\mathrm{d} t},
$$

where $m$ is the electron mass. Then $z_{0k} = (im / \hbar^2)(E_0 - E_k)b_{0k}$ , and

$$
\alpha = \frac {2 i m e ^ {2}}{\hbar^ {2}} \sum_ {k} z _ {0 k} b _ {k 0} = \frac {2 i m e ^ {2}}{\hbar^ {2}} (z \dot {b}) _ {0 0}\tag{1}
$$

To calculate this quantity, we need only know the result of applying $\hat{b}$ to the wave function $\psi_0(r)$ .

According to (9.2),

$$
z \psi_ {0} = \frac {m}{\hbar} \frac {\mathrm{d} \hat {b}}{\mathrm{d} t} \psi_ {0} = \frac {i m}{\hbar} (\hat {H} \hat {b} - \hat {b} \hat {H}) \psi_ {0}.
$$

Denoting the function $\hat{b}\psi_0$ by $b(\mathbf{r})\psi_0$ and noticing that $\psi_0$ satisfies the equation $\hat{H}\psi_0 = E_0\psi_0$ , where $\hat{H} = -\hbar^2\triangle / 2m + U(\mathbf{r})$ , we obtain for $b(\mathbf{r})$ the differential equation

$$
\frac {1}{2} \psi_ {0} \triangle b + \nabla b. \nabla \psi_ {0} = i z \psi_ {0}.
$$

By substituting $b = f(r) \cos \theta$ (where $\theta$ is the polar angle in spherical polar coordinates and $z = r \cos \theta$ ), this becomes

$$
\frac {1}{2} f ^ {\prime \prime} + \frac {f ^ {\prime}}{r} - \frac {f}{r ^ {2}} + \frac {\psi_ {0} ^ {\prime}}{\psi_ {0}} f ^ {\prime} = i r.\tag{2}
$$

Its solution must satisfy the condition that $f\psi_0$ is finite as $r \to 0$ and as $r \to \infty$ .

For the ground state of the hydrogen atom, $\psi_0 = (1/\sqrt{\pi a_B^3})\exp(-r/a_B)$ , where $a_{B} = \hbar^{2}/me^{2}$ is the Bohr radius. The solution of equation (2) which satisfies the condition stated is $f = -ira_{B}(a_{B} + \frac{1}{2}r)$ . From formula (1) we now have†

$$
\alpha = \frac {2 i}{a _ {B}} (r f \cos^ {2} \theta) _ {0 0} = \frac {2 i}{3 a _ {B}} (r f) _ {0 0} = \frac {9}{2} a _ {B} ^ {3}.
$$

[Source: Quantum Mechanics, §76, Problem 4, English PDF p. 302.]

---

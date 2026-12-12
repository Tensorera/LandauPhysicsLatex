## 题面

> [中文第 8 卷 · §73 · 第 2 题 · 原书 PDF 第 330 页 · TeX](../../../../ConvertedLatex%28CN%29/08Electrodynamics%20of%20Continuous%20Media/chapters/ch08-ex-s73-problems.tex) / [英文第 8 卷 · §73 · 第 2 题 · 原书 PDF 第 266 页 · TeX](../../../../ConvertedLatex%28EN%29/08Electrodynamics%20of%20Continuous%20Media/chapters/ch08-ex-s73-problems.tex)

激波前的切向磁场为 $\boldsymbol H_{t1}=0$，激波后则有 $\boldsymbol H_{t2}\ne0$，这种激波称为开闸激波。气体在热力学上是理想的单原子气体，热容比为 $c_p/c_v=5/3$。求开闸激波的上游法向速度 $v_{n1}$ 的允许区间。速度取在激波静止系中，采用高斯单位制。

## 解答

### 解题思路

上游切向磁场为零，下游却出现切向磁场，因此切向跳跃条件会把下游法向流速锁定在法向阿尔文速度上。用这个关系消去下游密度和速度，再由法向动量与能量守恒求出下游切向磁压，要求它严格为正即可。

### 切向跳跃条件

记两侧共同的法向磁场为 $H_n\ne0$，质量通量为 $j=\rho_1v_{n1}=\rho_2v_{n2}$，取 $j>0$。记 $u_{\mathrm A i}=|H_n|/\sqrt{4\pi\rho_i}$，$u_{0i}=\sqrt{5P_i/(3\rho_i)}$。通过沿激波面选取参考系，可使上游切向速度为零。此时上游电场的切向分量也为零，由切向电场连续与切向动量通量连续，

$$
v_{n2}\boldsymbol H_{t2}=H_n\boldsymbol v_{t2},
\qquad
j\boldsymbol v_{t2}=\frac{H_n\boldsymbol H_{t2}}{4\pi}.
$$

消去 $\boldsymbol v_{t2}$，并用 $\boldsymbol H_{t2}\ne0$，得到

$$
\rho_2v_{n2}^2=\frac{H_n^2}{4\pi},
\qquad
v_{n2}=u_{\mathrm A2},
\qquad
v_{n1}v_{n2}=u_{\mathrm A1}^2.
$$

因此压缩比为 $\rho_2/\rho_1=v_{n1}/v_{n2}=v_{n1}^2/u_{\mathrm A1}^2$，压缩支要求 $v_{n1}>u_{\mathrm A1}$。

### 法向守恒条件与允许区间

定义无量纲压缩比 $X=v_{n1}^2/u_{\mathrm A1}^2$，并令 $p=P_1/\rho_1$、$N=|\boldsymbol H_{t2}|^2/(8\pi\rho_1)$。由法向动量通量连续，

$$
\frac{P_2}{\rho_1}=p+u_{\mathrm A1}^2(X-1)-N.
$$

在所选参考系中，气流在两侧都与磁场平行，磁场能流为零。切向速度满足 $|\boldsymbol v_{t2}|^2=2N/X$，同时 $v_{n2}^2=u_{\mathrm A1}^2/X$。于是能量守恒 $v_{n1}^2+5P_1/\rho_1=v_{n2}^2+|\boldsymbol v_{t2}|^2+5P_2/\rho_2$ 化为

$$
u_{\mathrm A1}^2X+5p
=\frac{u_{\mathrm A1}^2+2N+5[p+u_{\mathrm A1}^2(X-1)-N]}{X}.
$$

解得 $3N=(X-1)[u_{\mathrm A1}^2(4-X)-5p]$。用 $5p=3u_{01}^2$ 还原，得到

$$
\frac{|\boldsymbol H_{t2}|^2}{8\pi}
=\frac{\rho_1}{3u_{\mathrm A1}^2}
(v_{n1}^2-u_{\mathrm A1}^2)
(4u_{\mathrm A1}^2-3u_{01}^2-v_{n1}^2).
$$

压缩支上第一个速度因子为正，题设又要求下游切向磁压严格为正，因此

$$
\boxed{u_{\mathrm A1}<v_{n1}<
\sqrt{4u_{\mathrm A1}^2-3u_{01}^2}}.
$$

该区间只有在 $u_{\mathrm A1}>u_{01}$ 时才存在。这时上游流速超过上游快磁声速度 $u_{\mathrm A1}$，而下游满足 $v_{n2}=u_{\mathrm A2}$，对应快激波的开闸极限。闭区间可用来标出图 44 中细实线 $BB$ 段的两个端点，但两端均有 $\boldsymbol H_{t2}=0$。左端压缩比为 $1$，右端接到下游恰为阿尔文临界状态的平行激波。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. It follows from (72.2) that when $\mathbb{H}_{t1} = 0$ the speed of the shock wave relative to the gas behind it is $v_{n2} = H_{n'}\sqrt{(4\pi\rho_2)} = u_{A2}$ , and relative to the gas in front $v_{n1} = \rho_2v_{n2} / \rho_1 = u_{A1}\sqrt{(\rho_2 / \rho_1)} >u_{A1}$ . This is a fast shock; $v_{n1}$ and $v_{n2}$ are related by $v_{n1}v_{n2} = u_{A1}^2\ddagger$

For a switch-on shock in a gas with the specified thermodynamic properties, the boundary conditions give

$$
H _ {r 2} ^ {2} / 8 \pi = (\rho_ {1} / 3 u _ {A 1} ^ {2}) (v _ {n 1} ^ {2} - u _ {A 1} ^ {2}) (4 u _ {A 1} ^ {2} - 3 u _ {0 1} ^ {2} - v _ {n 1} ^ {2}).
$$

Since the right-hand side must be positive and $v_{n1} > u_{A1}$ , we see that the possible values of $v_{n1}$ in a switch-on-shock lie in the range

$$
u _ {A 1} \leqslant v _ {n 1} \leqslant \sqrt {(4 u _ {A 1} ^ {2} - 3 u _ {0 1} ^ {2})}.
$$

<!-- Source PDF p. 267 -->

These inequalities show that switch-on shocks can occur only if $u_{A1} > u_{01}$ . In Fig. 44 they correspond to the argument BB of the thin continuous curve.

<!-- Source footnote, PDF p. 266 -->
‡ A switch-off shock is one in which $H_{t1} \neq 0$ and $H_{t2} = 0$ . This is a slow shock, with $v_{n1} = u_{A1}$ , $v_{n2} = \sqrt{\rho_{1}/\rho_{2}}u_{A2} < u_{A2}$ , $v_{n1}v_{n2} = u_{A2}^{2}$ .

There may be doubt as to whether the switch-on and switch-off shocks are evolutionary; for example, in a switch-off shock $v_{n1}>u_{A1}$ , and it might seem that only one Alfven perturbation wave can leave it, travelling backwards with $v_{n2}+u_{A2}=2u_{A2}$ . It must not be forgotten, however, that when a perturbation is imposed the tangential magnetic field becomes non-zero.

---

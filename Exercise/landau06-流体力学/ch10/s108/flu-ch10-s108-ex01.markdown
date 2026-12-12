## 题面

> [中文第 6 卷 · §108 · 第 1 题 · 原书 PDF 第 481 页 · TeX](../../../../ConvertedLatex%28CN%29/06Fluid%20Mechanics/chapters/ch10-ex-s108-problems.tex) / [英文第 6 卷 · §108 · 第 1 题 · 原书 PDF 第 425 页 · TeX](../../../../ConvertedLatex%28EN%29/06Fluid%20Mechanics/chapters/ch10-ex-s108-problems.tex)

求浅水中切向间断的稳定条件（别兹坚科夫、波古采，1983）。切向间断是指这样一条曲线，曲线两侧的液体沿曲线流动，切向速度有跃变。

## 解答

### 解题思路

间断线受到扰动后，两侧流体都必须跟随同一条变形的界面，而界面两侧的压强必须相等。用浅水方程求出两侧随离界面距离衰减的波，再把这两个界面条件合起来，就能判断是否存在指数增长的扰动。

### 浅水方程与界面条件

考察平底、均匀浅水层中的平直切向间断。取 $x$ 沿间断线，$y$ 为水层平面内的法向。两侧为同一种液体，基态压强连续使两侧水深同为 $h$。沿间断线作伽利略变换，可把两侧基流写成 $U_+=U$ 和 $U_-=-U$，速度跃变的大小为 $\Delta v=2U$。

设 $\eta$ 为自由表面高度扰动，$u_x,u_y$ 为速度扰动。在线性浅水近似下，两侧分别满足

$$
(\partial_t+U_\pm\partial_x)\eta+h(\partial_xu_x+\partial_yu_y)=0,
\qquad
(\partial_t+U_\pm\partial_x)\boldsymbol u=-g\nabla\eta.
$$

消去速度扰动，得到 $(\partial_t+U_\pm\partial_x)^2\eta=gh\nabla^2\eta$。因此浅水重力波速 $c=\sqrt{gh}$ 对应于可压缩气流中的声速。这里采用长波条件 $\lambda\gg h$，扰动只依赖水层平面内的坐标。英文材料中的 $\lambda\ge h$ 若按字面理解，会把波长与水深同阶的情形也包括进来，超出这里采用的浅水近似。

取扰动沿界面按 $e^{i(kx-\omega t)}$ 变化，取 $k>0$。对增长模态 $\operatorname{Im}\omega>0$，两侧的高度扰动必须向远处衰减，所以在 $y>0$ 和 $y<0$ 分别取 $e^{-q_+y}$ 和 $e^{q_-y}$，其中

$$
q_\pm^2=k^2-\frac{(\omega-kU_\pm)^2}{c^2},
\qquad \operatorname{Re}q_\pm>0.
$$

若 $\zeta$ 是间断线的位移振幅，运动学条件给出 $u_{y,\pm}=-i(\omega-kU_\pm)\zeta$。代入法向动量方程，得 $g\partial_y\eta_\pm=(\omega-kU_\pm)^2\zeta$。在界面处用压强连续条件 $\eta_+=\eta_-$，得到

$$
\frac{(\omega-kU)^2}{q_+}+\frac{(\omega+kU)^2}{q_-}=0.
$$

### 增长模态与临界速度

令 $s=\omega/(kc)$、$m=U/c$，并记 $A=(s-m)^2$、$B=(s+m)^2$。色散方程成为 $A/\sqrt{1-A}+B/\sqrt{1-B}=0$。把两项移到等号两边再平方，得

$$
(A-B)(A+B-AB)=0.
$$

对于 $m>0$ 的增长模态，$A-B=-4sm\ne 0$。于是 $(s^2-m^2)^2=2(s^2+m^2)$，解为

$$
s^2=1+m^2\pm\sqrt{1+4m^2}.
$$

只有减号支可能给出增长，且它恰在 $0<m<\sqrt 2$ 时为负。为检验平方所得的根，取这一支的 $s=ib$，其中 $b>0$。此时 $B=\overline A$，而 $A+B=AB$ 给出 $|1-A|=1$、$2\operatorname{Re}A=|A|^2>0$。因此

$$
\left(\frac{A}{\sqrt{1-A}}\right)^2
=\frac{A^2}{1-A}
=-2\operatorname{Re}A<0.
$$

色散方程中的两项互为共轭，且均为纯虚数，确实相消。于是 $0<\Delta v<2\sqrt{2gh}$ 时存在指数增长模态。严格稳定区为

$$
\boxed{\Delta v>2\sqrt{2gh}.}
$$

等号是增长率趋于零的临界值。$\Delta v=0$ 时没有切向速度间断。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. Because of the analogy mentioned above between the hydrodynamics of shallow water and polytropic gas dynamics, the problem is equivalent to that of the stability of a tangential discontinuity in a gas (§84, Problem 1). There is a difference, however, because in the shallow-water case we have to consider perturbations depending only on the coordinates in the plane of the liquid layer (parallel and perpendicular to the velocity v), not on the depth coordinate† z; the shallow-water approximation corresponds to perturbations with wavelength λ ≥ h. The velocity v₀ found in §84, Problem 1, is therefore now the limit of instability: the discontinuity is stable for v > v₀, where v is the velocity change there. Since the density and the depth are the same on either side of the discontinuity, the velocity of sound is the same on either side, c₁ = c₂ = √(għ), and the discontinuity is therefore stable if v > 2√(2għ).

<!-- Source footnote, PDF p. 425 -->
† Corresponding to y in §84, Problem 1.

---

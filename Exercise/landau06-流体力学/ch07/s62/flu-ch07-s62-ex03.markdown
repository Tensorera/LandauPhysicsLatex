## 题面

> [中文第 6 卷 · §62 · 第 3 题 · 原书 PDF 第 291 页 · TeX](../../../../ConvertedLatex%28CN%29/06Fluid%20Mechanics/chapters/ch07-ex-s62-problems.tex) / [英文第 6 卷 · §62 · 第 3 题 · 原书 PDF 第 259 页 · TeX](../../../../ConvertedLatex%28EN%29/06Fluid%20Mechanics/chapters/ch07-ex-s62-problems.tex)

重力场中有一个水平的切向速度间断面，间断面两侧是不同的流体。计入界面张力，求这一间断面的稳定性条件（开尔文，1871）。

## 解答

### 解题思路

界面起伏时，两侧流体都必须跟随界面作法向运动，但上层流体还会沿倾斜界面平流。由各自的运动学条件求出两侧速度势，再用含界面张力的压强跃变求频率，检查是否有扰动随时间指数增长。

### 界面波的色散关系

按题中解法，取两层流体均为无黏、不可压缩，深度相对于扰动的竖直衰减长度可视为无穷大。未扰动界面为 $z=0$，重力向下，大小为 $g$。取下层静止，其密度为 $\rho$。上层密度为 $\rho'$，相对于下层以速度 $U$ 沿 $+x$ 运动。记界面张力系数为 $\alpha>0$。

对于沿流向传播的扰动，记界面位移为 $\zeta=b e^{i(kx-\omega t)}$，以下各场取实部。两侧扰动速度势满足拉普拉斯方程，并远离界面衰减，因此取

$$
\varphi_-=A e^{kz}e^{i(kx-\omega t)},
\qquad
\varphi_+=A' e^{-kz}e^{i(kx-\omega t)},\qquad k>0.
$$

上层总速度势为 $Ux+\varphi_+$。界面随两侧流体运动，线性化后在 $z=0$ 处有

$$
\partial_z\varphi_-=\partial_t\zeta,
\qquad
\partial_z\varphi_+=(\partial_t+U\partial_x)\zeta.
$$

由此得 $kA=-i\omega b$ 和 $-kA'=-i(\omega-kU)b$。线性伯努利方程给出实际界面两侧相对于平界面基准压强的改变量

$$
p_-^{(1)}=-\rho(\partial_t\varphi_-+g\zeta),
\qquad
p_+^{(1)}=-\rho'[(\partial_t+U\partial_x)\varphi_++g\zeta].
$$

含界面张力时，应满足拉普拉斯压强跃变 $p_-^{(1)}-p_+^{(1)}=-\alpha\partial_x^2\zeta$。给定材料中称两侧「压强相等」的文字应按这一跃变条件理解。将两个势振幅代入，可得

$$
\rho\omega^2+\rho'(\omega-kU)^2
=gk(\rho-\rho')+\alpha k^3.
$$

令 $S=\rho+\rho'$，对 $\omega$ 配方即得

$$
\omega=\frac{\rho' kU}{S}
\pm\sqrt{
\frac{gk(\rho-\rho')}{S}
-\frac{\rho\rho' U^2 k^2}{S^2}
+\frac{\alpha k^3}{S}
}.
$$

### 对所有波数的稳定性条件

采用 $e^{i(kx-\omega t)}$ 的约定时，$\operatorname{Im}\omega>0$ 对应指数增长。根号内的量若为负，两支频率中必有一支满足这个条件。因此，要求任意 $k>0$ 的根号内的量都非负。将其乘以 $S/k$，条件化为

$$
\alpha k^2-Bk+g(\rho-\rho')\geq0,
\qquad
B=\frac{\rho\rho' U^2}{S}.
$$

当 $U\ne0$ 时，左端在 $k=B/(2\alpha)$ 处最小，最小值为 $g(\rho-\rho')-B^2/(4\alpha)$。当 $U=0$ 时，同一个判据由 $k\to0^+$ 得出。故无指数增长的条件为

$$
\boxed{
U^4\leq
\frac{4\alpha g(\rho-\rho')(\rho+\rho')^2}{\rho^2\rho'^2}
}.
$$

对斜向波，将 $k$ 理解为水平波矢的模，把平流频移 $kU$ 换成 $\boldsymbol k\cdot\boldsymbol U$。在固定 $k$ 下，剪切的失稳贡献在波矢平行于流向时最大，所以这个条件也涵盖斜向扰动。

下层比上层轻时，足够长的波已经会失稳。下层较重时，重力抑制长波，界面张力抑制短波，剪切足够强时才会使中间波段失稳。对下层较重且 $U\ne0$ 的情形，取等号时临界波数处出现重根，属于边际情形。该波数的线性方程允许带有 $t e^{-i\omega t}$ 的解，所以若要求任意初始扰动始终有界，应取严格不等号。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. Let U be the velocity of the upper fluid relative to the lower. On the original flow we superpose a perturbation periodic in the horizontal direction, and seek the velocity potential in the form

$$
\phi = A e ^ {k z} \cos (k x - \omega t) \text {   in   the   lower   fluid, }
$$

$$
\phi^ {\prime} = A ^ {\prime} e ^ {- k z} \cos (k x - \omega t) + U x \text {   in   the   upper   fluid.   }
$$

For the lower fluid we have on the surface of discontinuity $v_{z} = \partial\phi/\partial z = \partial\zeta/\partial t$ , where $\zeta$ is a vertical coordinate in the surface of discontinuity, and for the upper fluid

$$
v _ {z} ^ {\prime} = \partial \phi^ {\prime} / \partial z = U \partial \zeta / \partial x + \partial \zeta / \partial t.
$$

The condition of equal pressures in the two fluids at the surface of discontinuity is

$$
\rho \partial \phi / \partial t + \rho g \zeta - \alpha \partial^ {2} \zeta / \partial x ^ {2} = \rho^ {\prime} \partial \phi^ {\prime} / \partial t + \rho^ {\prime} g \zeta + \frac {1}{2} \rho^ {\prime} (v ^ {\prime 2} - U ^ {2});
$$

only terms of the first order in $A'$ need be retained in expanding the expression $v^2 - U^2$ . We seek the displacement $\zeta$ in the form $\zeta = a\sin (kx - \omega t)$ . Substituting $\phi, \phi'$ and $\zeta$ in the above three conditions for $z = 0$ , we obtain three equations from which $a, A$ and $A'$ can be eliminated, leaving

$$
\omega = \frac {k \rho^ {\prime} U}{\rho + \rho^ {\prime}} \pm \sqrt {\left[ \frac {k g (\rho - \rho^ {\prime})}{\rho + \rho^ {\prime}} - \frac {k ^ {2} \rho \rho^ {\prime} U ^ {2}}{(\rho + \rho^ {\prime}) ^ {2}} + \frac {\alpha k ^ {3}}{\rho + \rho^ {\prime}} \right]}.
$$

<!-- Source PDF p. 260 -->

In order that this expression should be real for all $k$ , it is necessary that

$$
U ^ {4} \leqslant 4 \alpha g (\rho - \rho^ {\prime}) (\rho + \rho^ {\prime}) ^ {2} / \rho^ {2} \rho^ {\prime 2}.
$$

If this condition does not hold, there are complex $\omega$ with a positive imaginary part, and the motion is unstable.

---

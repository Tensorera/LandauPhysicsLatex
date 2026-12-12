## 题面

> [中文第 2 卷 · §73 · 第 1 题 · 原书 PDF 第 234 页 · TeX](../../../../ConvertedLatex%28CN%29/02The%20Classical%20Theory%20of%20Fields/chapters/ch09-ex-s73-problems.tex) / [英文第 2 卷 · §73 · 第 1 题 · 原书 PDF 第 208 页 · TeX](../../../../ConvertedLatex%28EN%29/02The%20Classical%20Theory%20of%20Fields/chapters/ch09-ex-s73-problems.tex)

一个质量为 $m$、电荷为 $e_1$ 的相对论粒子，以碰撞参量 $\rho$ 掠过固定中心的库仑场。中心的电势为 $\varphi=e_2/r$，其中 $r$ 是粒子到中心的距离。求这次掠过所辐射的总能量。采用高斯单位制。

提示采用小偏转近似。给定材料的脚注指出，当 $v\sim c$ 且两电荷的量级相当时，显著偏转需要碰撞参量小到约 $e^2/(mc^2)$，这一尺度一般不能用经典近似处理。

## 解答

### 解题思路

在小偏转近似下，用匀速直线轨迹计算粒子沿途所受的电场。把电场分解为平行和垂直于速度的分量，可直接看出哪一部分辐射受到相对论增强，再把功率沿整条轨迹积分。

### 瞬时辐射功率

令 $\gamma=(1-v^2/c^2)^{-1/2}$，用 $\mathbf w$ 表示加速度。利纳德公式可写成

$$
I=\frac{2e_1^2}{3c^3}
\left(\gamma^6w_\parallel^2+\gamma^4w_\perp^2\right).
$$

由 $\mathrm d(\gamma m\mathbf v)/\mathrm dt=e_1\mathbf E$，有 $m\gamma^3w_\parallel=e_1E_\parallel$、$m\gamma w_\perp=e_1E_\perp$，所以

$$
I=\frac{2e_1^4}{3m^2c^3}
\left(E_\parallel^2+\gamma^2E_\perp^2\right).
$$

取轨迹为 $(x,y,z)=(vt,\rho,0)$，$t=0$ 为最近点时刻。库仑场沿这条轨迹有

$$
E_\parallel=\frac{e_2vt}{(\rho^2+v^2t^2)^{3/2}},
\qquad
E_\perp=\frac{e_2\rho}{(\rho^2+v^2t^2)^{3/2}}.
$$

### 对掠过过程积分

令 $u=vt/\rho$，则

$$
\Delta\mathcal E
=\frac{2e_1^4e_2^2}{3m^2c^3\rho^3v}
\int_{-\infty}^{\infty}\frac{u^2+\gamma^2}{(1+u^2)^3}\,\mathrm du.
$$

用 $u=\tan s$ 换元，$u^2$ 项的积分为 $\pi/8$，常数项对应的积分为 $3\pi/8$。因此

$$
\boxed{\displaystyle
\Delta\mathcal E
=\frac{\pi e_1^4e_2^2}{12m^2c^3\rho^3v}(1+3\gamma^2)
=\frac{\pi e_1^4e_2^2}{12m^2c^3\rho^3v}
 \frac{4c^2-v^2}{c^2-v^2}.}
$$

此式用未受扰的轨迹计算辐射，要求速度和方向的改变足够小，辐射能量损失也足够小。超相对论极限下，主导贡献来自横向库仑力。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

Solution: In passing through the field, the relativistic particle is hardly deflected at all.† We may therefore regard the velocity v in (73.7) as constant, so that the field at the position of the particle is

$$
\mathbf {E} = \frac {e _ {2} \mathbf {r}}{r ^ {3}} \cong \frac {e _ {2} \mathbf {r}}{(\varrho^ {2} + v ^ {2} t ^ {2}) ^ {3 / 2}},
$$

with $x = vt$ , $y = \varrho$ . Performing the time integration in (73.7), we obtain:

$$
\Delta \mathcal {E} = \frac {\pi e _ {1} ^ {4} e _ {2} ^ {2}}{1 2 m ^ {2} c ^ {3} \varrho^ {3} v} \frac {4 c ^ {2} - v ^ {2}}{c ^ {2} - v ^ {2}}.
$$

Original footnotes

† For $v \sim c$ , deviations through sizable angles can occur only for impact parameters $\varrho \sim e^{2}/mc^{2}$ , which cannot in general be treated classically.

[Source: The Classical Theory of Fields, §73, Problem 1, English PDF p. 208.]

---

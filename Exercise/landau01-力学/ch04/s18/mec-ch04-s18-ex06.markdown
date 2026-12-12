## 题面

> [中文第 1 卷 · §18 · 第 6 题 · 原书 PDF 第 66 页 · TeX](../../../../ConvertedLatex%28CN%29/01Mechanics/chapters/ch04-ex-s18-problems.tex) / [英文第 1 卷 · §18 · 第 6 题 · 原书 PDF 第 78 页 · TeX](../../../../ConvertedLatex%28EN%29/01Mechanics/chapters/ch04-ex-s18-problems.tex)

质量为 $m_1$ 的质点从无穷远处飞向质量为 $m_2$、半径为 $R$ 的球体，两者之间的引力服从牛顿定律。求质点击中球面的有效截面。

## 解答

### 解题思路

临界轨道恰好擦过球面，此时相对径向速度在 $r=R$ 处为零。把能量和角动量守恒用于两体相对运动，可以先求任意质量比的截面，再取原解采用的重球近似。

### 相对运动中的擦边条件

记 $\gamma$ 为引力常数，$v_\infty$ 为无穷远处的相对速率，$\rho$ 为相对轨道的瞄准距离。球外势能为 $-\alpha/r$，其中 $\alpha=\gamma m_1m_2$。用约化质量 $\mu=m_1m_2/(m_1+m_2)$ 表示相对运动，有

$$
E=\frac12\mu v_\infty^2,\qquad
L=\mu v_\infty\rho,\qquad
U_{\mathrm{eff}}(r)=\frac{L^2}{2\mu r^2}-\frac{\alpha}{r}.
$$

从无穷远入射的质点能否到达球面，可由径向动能判断。将 $E-U_{\mathrm{eff}}(r)$ 乘以 $r^2$，所得 $Er^2+\alpha r-L^2/(2\mu)$ 在 $r>0$ 上严格递增。因此，只要径向动能在 $R$ 处非负，球面外就没有阻止质点到达的转向点。临界瞄准距离满足

$$
\frac{\mu v_\infty^2\rho_{\max}^2}{2R^2}
-\frac{\alpha}{R}
=\frac12\mu v_\infty^2.
$$

### 有效截面和重球极限

解出 $\rho_{\max}^2$ 并乘以 $\pi$，得

$$
\sigma=\pi R^2\left(1+\frac{2\alpha}{\mu Rv_\infty^2}\right)
=\pi R^2\left(1+\frac{2\gamma(m_1+m_2)}{Rv_\infty^2}\right).
$$

题面未指定质量比。原解另取 $m_2\gg m_1$，于是 $\mu\simeq m_1$，结果化为

$$
\sigma\simeq\pi R^2
\left(1+\frac{2\gamma m_2}{Rv_\infty^2}\right).
$$

引力使原本会从球旁掠过的一部分轨道也能到达球面。修正项中的 $v_\infty$ 应为平方，整个括号才是无量纲的。$v_\infty\to\infty$ 时，截面趋于几何面积 $\pi R^2$。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. The condition for a particle to reach the sphere is that $r_{\mathrm{min}} < R$ , where $r_{\mathrm{min}}$ is the point on the path which is nearest to the centre of the sphere. The greatest possible value of $\rho$ is given by $r_{\mathrm{min}} = R$ ; this is equivalent to $U_{\mathrm{eff}}(R) = E$ or $\frac{1}{2} m_1 v_{\infty} g_{\mathrm{max}} / R^2 - \alpha / R = \frac{1}{2} m_1 v_{\infty}^2$ , where $\alpha = \gamma m_1 m_2 (\gamma$ being the gravitational constant) and we have put $m \approx m_1$ on the assumption that $m_2 \gg m_1$ . Solving for $\rho_{\mathrm{max}}^2$ , we finally obtain $\sigma = \pi R^2 (1 + 2\gamma m_2 / Rv_{\infty})$ .

When $v_{\infty} \to \infty$ the effective cross-section tends, of course, to the geometrical cross-section of the sphere.

[Source: Mechanics, §18, Problem 6, English PDF pp. 78–79.]

---

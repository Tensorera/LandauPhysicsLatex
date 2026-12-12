## 题面

> [中文第 8 卷 · §3 · 第 5 题 · 原书 PDF 第 37 页 · TeX](../../../../ConvertedLatex%28CN%29/08Electrodynamics%20of%20Continuous%20Media/chapters/ch01-ex-s03-problems.tex) / [英文第 8 卷 · §3 · 第 5 题 · 原书 PDF 第 29 页 · TeX](../../../../ConvertedLatex%28EN%29/08Electrodynamics%20of%20Continuous%20Media/chapters/ch01-ex-s03-problems.tex)

求导体表面细圆锥形凹坑的坑底尖端附近的电场。设凹坑的全顶角为 $2\theta_0$，其中 $\theta_0\ll1$。

## 解答

### 解题思路

电场所在的整个凹坑都处于小极角范围内，所以角向方程可化成零阶贝塞尔方程。轴线上的正则性选出允许的解，坑壁上的等势条件再用它的第一个零点确定径向幂次。

### 由凹坑的角向边界条件求电场

以坑底尖端为原点，以指向坑口的对称轴为极轴，场区为 $0\le\theta<\theta_0$。设导体电势为 $\varphi_s$，将最低的轴对称模式写为 $\varphi-\varphi_s=A r^n f(\theta)$。拉普拉斯方程给出

$$
\frac{1}{\sin\theta}\frac{d}{d\theta}
\left(\sin\theta\,f'\right)+n(n+1)f=0,\qquad
f(\theta_0)=0.
$$

在整个场区内 $\sin\theta\simeq\theta$。令 $k=\sqrt{n(n+1)}$，角方程化为

$$
f''+\frac1\theta f'+k^2f=0.
$$

以 $k\theta$ 为自变量，这是零阶贝塞尔方程。$Y_0(k\theta)$ 在轴线上对数发散，正则解为 $f(\theta)\simeq J_0(k\theta)$。若 $j_{0,1}\simeq2.4048$ 是 $J_0$ 的第一个正零点，坑壁的等势条件给出

$$
k\theta_0\simeq j_{0,1},\qquad
\boxed{n\sim \frac{2.4048}{\theta_0}\gg1}.
$$

以这一角函数写出电场，利用 $J_0'(x)=-J_1(x)$，

$$
E_r\simeq -An r^{n-1}J_0(k\theta),\qquad
E_\theta\simeq Ak r^{n-1}J_1(k\theta),\qquad E_\phi\simeq0.
$$

这些式子中的径向指数在固定开角时由完整的角向方程确定，也就是 $P_n(\cos\theta_0)=0$ 的最小正根。只要最低模式被激发，场强便按 $r^{n-1}$ 趋于零。若其系数为零，更高模式的指数更大，电场衰减得更快。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. The region outside the conductor now corresponds to the range $0 \leqslant \theta \leqslant \theta_0$ . As in Problem 4, we seek $\phi$ in the form (1), but now $n \gg 1$ . Since $\theta \ll 1$ for all points in the field, equation (2) becomes

$$
\frac {1}{\theta} \frac {\mathrm{d}}{\mathrm{d} \theta} \left(\theta \frac {\mathrm{d} f}{\mathrm{d} \theta}\right) + n ^ {2} f = 0.
$$

This is Bessel's equation, and the solution having no singularities in the field is $J_0(n\theta)$ . The value of $n$ is determined as the smallest root of the equation $J_0(n\theta_0) = 0$ , whence $n = 2.4 / \theta_0$ .

---

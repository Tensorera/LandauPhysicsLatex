## 题面

> [中文第 6 卷 · §62 · 第 1 题 · 原书 PDF 第 290 页 · TeX](../../../../ConvertedLatex%28CN%29/06Fluid%20Mechanics/chapters/ch07-ex-s62-problems.tex) / [英文第 6 卷 · §62 · 第 1 题 · 原书 PDF 第 259 页 · TeX](../../../../ConvertedLatex%28EN%29/06Fluid%20Mechanics/chapters/ch07-ex-s62-problems.tex)

液体的深度为 $h$。求其自由面上的表面张力重力波的频率与波数之间的关系。

## 解答

### 解题思路

有限水深通过底部不可穿透条件改变速度势的竖直分布。先求满足底部条件的速度势，再联立自由面的运动学条件和压强条件消去波幅。

### 有限水深的色散关系

设液体不可压缩，忽略黏性与气体运动，取平衡自由面为 $z=0$，水平刚性底面为 $z=-h$。记液体密度为 $\rho$，表面张力系数为 $\alpha$，重力加速度为 $g$。小振幅波的速度可写为 $\boldsymbol v=\nabla\varphi$，由不可压缩条件有 $\nabla^2\varphi=0$。对波数 $k>0$、角频率 $\omega$ 的波，取

$$
\varphi=A\cos(kx-\omega t)\cosh k(z+h),
\qquad
\zeta=B\sin(kx-\omega t),
$$

其中 $\zeta$ 是自由面位移。这个速度势满足拉普拉斯方程，也满足底面条件 $\partial_z\varphi=0$。

在自由面，线性运动学条件要求 $\partial_t\zeta=\partial_z\varphi|_{z=0}$。线性伯努利方程给出的液面压强相对气压的变化为 $-\rho(\partial_t\varphi|_{z=0}+g\zeta)$，而拉普拉斯压强差为 $-\alpha\partial_x^2\zeta$。故两条自由面条件为

$$
\partial_t\zeta=\left.\partial_z\varphi\right|_{z=0},
\qquad
\left.\partial_t\varphi\right|_{z=0}
+g\zeta-\frac{\alpha}{\rho}\partial_x^2\zeta=0.
$$

代入波形后得到

$$
-\omega B=kA\sinh(kh),
\qquad
\omega A\cosh(kh)
+\left(g+\frac{\alpha k^2}{\rho}\right)B=0.
$$

消去 $A$ 和 $B$，得到色散关系

$$
\boxed{\omega^2=\left(gk+\frac{\alpha k^3}{\rho}\right)\tanh(kh)}.
$$

### 深水与浅水极限

当 $kh\gg1$ 时，$\tanh(kh)\simeq1$，于是 $\omega^2\simeq gk+\alpha k^3/\rho$。当 $kh\ll1$ 时，取 $\tanh(kh)$ 的首项 $kh$，重力和表面张力分别给出

$$
\omega^2\simeq ghk^2+\frac{\alpha h}{\rho}k^4.
$$

若在固定 $h$ 下要求严格展开到 $k^4$ 阶，还须保留 $\tanh(kh)$ 的三次项对重力项的贡献，得到

$$
\omega^2=ghk^2+\left(\frac{\alpha h}{\rho}-\frac{gh^3}{3}\right)k^4+O(k^6).
$$

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. Substituting in the condition (62.1) $\phi = A\cos (kx - \omega t)\cosh k(z + h)$ (cf. §12, Problem 1), we obtain $\omega^2 = (gk + ak^3 /\rho)\tanh kh$ . For $kh\gg 1$ we return to formula (62.2), while for long waves $(kh\ll 1)$ we have $\omega^2 = ghk^2 +\alpha hk^4 /\rho$

---

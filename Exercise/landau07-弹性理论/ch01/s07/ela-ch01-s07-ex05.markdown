## 题面

> [中文第 7 卷 · §7 · 第 5 题 · 原书 PDF 第 35 页 · TeX](../../../../ConvertedLatex%28CN%29/07Theory%20of%20Elasticity/chapters/ch01-ex-s07-problems.tex) / [英文第 7 卷 · §7 · 第 5 题 · 原书 PDF 第 32 页 · TeX](../../../../ConvertedLatex%28EN%29/07Theory%20of%20Elasticity/chapters/ch01-ex-s07-problems.tex)

一均匀各向同性实心圆柱体绕柱轴以恒定角速度 $\Omega$ 旋转。求其形变。圆柱的半径为 $R$，外圆柱面无外加面力，长度保持固定，无纵向形变。求沿轴向均匀的形变。

## 解答

### 解题思路

在随圆柱转动的参考系中，把离心力作为向外的径向体力。它正比于 $r$，径向位移方程积分后会出现 $r^3$ 项，再用自由侧面的零径向应力确定线性项。

### 径向平衡与位移

设 $\rho$ 为密度，$E$ 为杨氏模量，$\nu$ 为泊松比，$\lambda,\mu$ 为拉梅常数。记

$$
M=\lambda+2\mu=\frac{E(1-\nu)}{(1+\nu)(1-2\nu)}.
$$

在小变形近似下，用未变形半径 $r$ 计算离心力密度 $\rho\Omega^2r\,\mathbf e_r$。取 $\mathbf u=u(r)\mathbf e_r$，有 $\nabla\times\mathbf u=0$，而弹性力密度与离心力密度之和为零，故

$$
M\frac{\mathrm d}{\mathrm dr}
\left(\frac{1}{r}\frac{\mathrm d(ru)}{\mathrm dr}\right)
=-\rho\Omega^2r.
$$

积分两次得到

$$
\frac{1}{r}\frac{\mathrm d(ru)}{\mathrm dr}
=2a-\frac{\rho\Omega^2r^2}{2M},\qquad
u(r)=ar-br^3+\frac{c}{r},\qquad
b=\frac{\rho\Omega^2}{8M}.
$$

轴线上位移有限，故 $c=0$。由 $\varepsilon_{rr}=a-3br^2$、$\varepsilon_{\varphi\varphi}=a-br^2$ 和 $\varepsilon_{zz}=0$，求得

$$
\sigma_{rr}
=2\mu(a-3br^2)+\lambda(2a-4br^2)
=2(\lambda+\mu)a-(4\lambda+6\mu)br^2.
$$

在 $r=R$ 处令 $\sigma_{rr}=0$，由 $(2\lambda+3\mu)/(\lambda+\mu)=3-2\nu$ 得 $a=(3-2\nu)bR^2$。所以

$$
u(r)=
\frac{\rho\Omega^2(1+\nu)(1-2\nu)}{8E(1-\nu)}
\,r\left[(3-2\nu)R^2-r^2\right].
$$

对稳定的各向同性弹性材料，$-1<\nu<1/2$，故 $0<r\le R$ 处位移向外。表面的径向扩张量为 $u(R)=(1-\nu)\rho\Omega^2R^3/(4M)$，随 $\Omega$ 的平方增长。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. Replacing the gravitational force in (7.3) by the centrifugal force $\rho\Omega^{2}r$ (where $\Omega$ is the angular velocity), we have in cylindrical co-ordinates the following equation for the displacement $u_{r}=u(r)$ :

$$
\frac {E (1 - \sigma)}{(1 + \sigma) (1 - 2 \sigma)} \frac {\mathrm{d}}{\mathrm{d} r} \left(\frac {1}{r} \frac {\mathrm{d} (r u)}{\mathrm{d} r}\right) = - \rho \Omega^ {2} r.
$$

The solution which is finite for r = 0 and satisfies the condition $\sigma_{rr} = 0$ for r = R is

$$
u = \frac {\rho \Omega^ {2} (1 + \sigma) (1 - 2 \sigma)}{8 E (1 - \sigma)} r [ (3 - 2 \sigma) R ^ {2} - r ^ {2} ].
$$

---

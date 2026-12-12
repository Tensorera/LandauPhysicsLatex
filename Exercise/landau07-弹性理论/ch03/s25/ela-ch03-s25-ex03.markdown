## 题面

> [中文第 7 卷 · §25 · 第 3 题 · 原书 PDF 第 130 页 · TeX](../../../../ConvertedLatex%28CN%29/07Theory%20of%20Elasticity/chapters/ch03-ex-s25-problems.tex) / [英文第 7 卷 · §25 · 第 3 题 · 原书 PDF 第 126 页 · TeX](../../../../ConvertedLatex%28EN%29/07Theory%20of%20Elasticity/chapters/ch03-ex-s25-problems.tex)

确定长度为 $l$、两端固定的张紧均匀弦的横向固有频率。

## 解答

### 解题思路

从一小段弦两端张力的横向分量之差求出波速，再用两端固定条件确定弦长内能容纳多少个半波。

### 波动方程与频率

令 $z$ 沿平衡时的弦，$X(z,t)$ 为小横向位移，$T$ 为平衡张力，$\mu=\rho S$ 为线密度，其中 $\rho$ 是材料的质量密度，$S$ 是截面积。小斜率下，长度为 $\mathrm dz$ 的弦段受到的横向合力是 $T X_{zz}\,\mathrm dz$。牛顿第二定律给出

$$
\mu X_{tt}=T X_{zz},\qquad X(0,t)=X(l,t)=0.
$$

令 $X(z,t)=U(z)\cos(\omega t+\alpha)$，则 $U''+k^2U=0$，其中 $k^2=\mu\omega^2/T$。左端条件给出 $U(z)=A\sin(kz)$，右端条件使 $\sin(kl)=0$。取非平凡模态的正波数 $k_n=n\pi/l$，得到

$$
\boxed{\omega_n=\sqrt{\frac{T}{\rho S}}\,\frac{n\pi}{l}},
\qquad n=1,2,\ldots .
$$

中文材料的频率式把 $T/(\rho S)$ 写成了倒数，英文材料的根号范围也有歧义。运动方程给出的 $\sqrt{T/(\rho S)}$ 具有速度量纲，乘以 $n\pi/l$ 后具有角频率量纲。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. The equation of motion of the string is

$$
\frac {\partial^ {2} X}{\partial z ^ {2}} - \frac {\rho S}{T} \frac {\partial^ {2} X}{\partial t ^ {2}} = 0;
$$

cf. the equilibrium equation (20.17). The boundary conditions are that $X = 0$ for $z = 0$ and $l$ . The characteristic frequencies are $\omega = \sqrt{(\rho S / T)n\pi / l}$ .

---

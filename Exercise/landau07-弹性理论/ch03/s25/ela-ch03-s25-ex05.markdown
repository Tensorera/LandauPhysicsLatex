## 题面

> [中文第 7 卷 · §25 · 第 5 题 · 原书 PDF 第 130 页 · TeX](../../../../ConvertedLatex%28CN%29/07Theory%20of%20Elasticity/chapters/ch03-ex-s25-problems.tex) / [英文第 7 卷 · §25 · 第 5 题 · 原书 PDF 第 126 页 · TeX](../../../../ConvertedLatex%28EN%29/07Theory%20of%20Elasticity/chapters/ch03-ex-s25-problems.tex)

确定长度为 $l$、两端简支的均匀细杆的横向振动固有频率和振型。

## 解答

### 解题思路

简支端的横向位移与弯矩都为零，所以每端给出 $X_0=0$ 和 $X_0''=0$ 两个条件。把它们同时代入四阶方程的通解，可以看出双曲函数项如何被消去。

### 简支条件与振型

取杆轴坐标为 $0\le z\le l$，设沿 $x$ 方向的位移为 $X(z,t)=X_0(z)\cos(\omega t+\alpha)$。记 $E$ 为杨氏模量，$I_y$ 为截面对中性 $y$ 轴的面积二次矩，$\rho$ 为质量密度，$S$ 为截面积。细杆的弯曲方程给出

$$
X_0^{(4)}=\kappa^4X_0,\qquad
\omega=\kappa^2\sqrt{\frac{EI_y}{\rho S}} .
$$

在线性弯曲中，弯矩与 $EI_yX_0''$ 成正比，因此在 $z=0,l$ 处有 $X_0=X_0''=0$。对 $\kappa>0$，写出通解

$$
X_0(z)=A\cos(\kappa z)+B\sin(\kappa z)
+C\cosh(\kappa z)+D\sinh(\kappa z).
$$

左端条件给出 $A+C=0$ 和 $-A+C=0$，所以 $A=C=0$。右端条件于是变为

$$
B\sin(\kappa l)+D\sinh(\kappa l)=0,\qquad
-B\sin(\kappa l)+D\sinh(\kappa l)=0.
$$

两式相加得 $D=0$，因为 $\sinh(\kappa l)>0$。剩下的非零正弦振幅要求 $\kappa l=n\pi$。因此

$$
X_{0n}(z)=B_n\sin\frac{n\pi z}{l},\qquad
\boxed{\omega_n=\frac{n^2\pi^2}{l^2}\sqrt{\frac{EI_y}{\rho S}}},
\qquad n=1,2,\ldots .
$$

若 $\omega=0$，则 $X_0^{(4)}=0$，$X_0''$ 是一次函数，且在两端为零，故它恒为零。再用两端位移为零得到 $X_0=0$。因此最低固有频率是 $\omega_{\min}=(\pi^2/l^2)\sqrt{EI_y/(\rho S)}\approx(9.87/l^2)\sqrt{EI_y/(\rho S)}$。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. In the same way as in Problem 4, we obtain $X_0 = A \sin \kappa z$ , and the frequencies are given by $\sin \kappa l = 0$ , i.e. $\kappa = n\pi / l (n = 1, 2, \ldots)$ . The smallest frequency is

$$
\omega_ {\mathrm{min}} = \frac {9 \cdot 8 7}{l ^ {2}} \sqrt {\frac {E I _ {y}}{\rho S}}.
$$

---

## 题面

> [中文第 7 卷 · §21 · 第 6 题 · 原书 PDF 第 111 页 · TeX](../../../../ConvertedLatex%28CN%29/07Theory%20of%20Elasticity/chapters/ch02-ex-s21-problems.tex) / [英文第 7 卷 · §21 · 第 6 题 · 原书 PDF 第 109 页 · TeX](../../../../ConvertedLatex%28EN%29/07Theory%20of%20Elasticity/chapters/ch02-ex-s21-problems.tex)

一根长为 $l$ 的圆截面直杆受扭转，两端为铰支。求使直杆形状开始屈曲的临界扭转。端部铰支限制横向位移、允许弯曲转动，扭转载荷由端部施加。

## 解答

### 解题思路

杆内方程与固支扭转杆相同。铰支端的斜率可以变化，因此用端部弯矩为零来限制曲率，再看扭转使曲率方向沿杆转过多少角度时能满足两端条件。

### 铰支边界条件与临界扭转

设 $z$ 沿未变形的杆轴，$\xi=X+iY$ 为两个横向位移分量组成的复函数。记 $EI$ 为弯曲刚度，$C$ 为扭转刚度，$\tau$ 为单位长度扭转角，$\kappa=C\tau/(EI)$。沿用上一题无轴向预载的条件，杆内线性方程为

$$
\xi^{(4)}-i\kappa\xi''=0.
$$

这里的铰支条件是端部可施加沿局部切线的扭矩，端部弯矩为零。圆截面杆的两弯矩分量分别与 $-Y''$、$X''$ 成正比，故边界条件为

$$
\xi(0)=\xi(l)=0,\qquad
\xi''(0)=\xi''(l)=0.
$$

令 $\eta=\xi''$。当 $\kappa\ne0$ 时，$\eta''-i\kappa\eta'=0$。用 $\eta(0)=0$ 后，

$$
\eta=D(e^{i\kappa z}-1).
$$

若 $D=0$，则 $\xi$ 是线性函数，两端位移为零会使它恒为零。因此非零弯曲解要求 $\eta(l)=0$，即

$$
e^{i\kappa l}=1.
$$

此条件也足以构造非零模态。积分两次并令 $\xi(0)=0$，可写成 $\xi=A(1-e^{i\kappa z}-\kappa^2z^2/2)+Bz$。在 $e^{i\kappa l}=1$ 时，取 $B=A\kappa^2l/2$ 即满足 $\xi(l)=0$。当 $\kappa=0$ 时，$\xi''$ 为线性函数，两端曲率为零使它处处为零，继而两端位移条件给出 $\xi=0$。

最小的非零 $|\kappa|l$ 为 $2\pi$。所以单位长度扭转角、端到端扭转角和扭矩的临界大小分别为

$$
\boxed{
|\tau|_{\mathrm c}=\frac{2\pi EI}{Cl},
\qquad
|\tau l|_{\mathrm c}=\frac{2\pi EI}{C},
\qquad
|H|_{\mathrm c}=\frac{2\pi EI}{l}.
}
$$

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. In this case we have $\xi = a(1 - e^{ikz} - \frac{1}{2}\kappa^2 z^2) + bz$ , where $\kappa$ is given by

$$
e ^ {i \kappa l} = 1, \text {   i.e.   } \kappa l = 2 \pi .
$$

Hence the required critical torsion angle is $\tau_{cr} = 2\pi EI/Cl$ .

---

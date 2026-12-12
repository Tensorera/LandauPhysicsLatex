## 题面

> [中文第 1 卷 · §23 · 第 1 题 · 原书 PDF 第 85 页 · TeX](../../../../ConvertedLatex%28CN%29/01Mechanics/chapters/ch05-ex-s23-problems.tex) / [英文第 1 卷 · §23 · 第 1 题 · 原书 PDF 第 96 页 · TeX](../../../../ConvertedLatex%28EN%29/01Mechanics/chapters/ch05-ex-s23-problems.tex)

两个本征角频率均为 $\omega_0$ 的一维振子通过相互作用势能 $-\alpha xy$ 耦合。系统的拉格朗日函数为
$$
L=\frac12(\dot x^2+\dot y^2)-\frac{\omega_0^2}{2}(x^2+y^2)+\alpha xy.
$$
求系统的振动。

## 解答

### 解题思路

两个振子的方程在交换 $x$ 和 $y$ 后保持原样。分别考察 $x+y$ 和 $x-y$，即可找出两个独立的振动，以及它们叠加时产生的拍。

### 简正坐标与一般运动

对 $x$ 和 $y$ 分别使用欧拉–拉格朗日方程，得到
$$
\ddot x+\omega_0^2x=\alpha y,
\qquad
\ddot y+\omega_0^2y=\alpha x.
$$
英文材料的拉格朗日函数中，动能项的 $x,y$ 漏了时间导数。若用 $x=A_xe^{i\omega t}$、$y=A_ye^{i\omega t}$ 试探，第二个方程右端为 $\alpha A_x$，两式的对角系数均为 $\omega_0^2-\omega^2$。

把运动方程相加、相减，并令
$$
Q_1=\frac{x+y}{\sqrt2},\qquad Q_2=\frac{x-y}{\sqrt2},
$$
就有
$$
\ddot Q_1+(\omega_0^2-\alpha)Q_1=0,
\qquad
\ddot Q_2+(\omega_0^2+\alpha)Q_2=0.
$$
因子 $1/\sqrt2$ 使动能变为 $(\dot Q_1^2+\dot Q_2^2)/2$。在 $|\alpha|<\omega_0^2$ 时，两个简正模的角频率和一般解为
$$
\begin{gathered}
\omega_1=\sqrt{\omega_0^2-\alpha},\qquad
\omega_2=\sqrt{\omega_0^2+\alpha},\\
Q_j=C_j\cos(\omega_j t+\phi_j),\qquad j=1,2,\\
x=\frac{Q_1+Q_2}{\sqrt2},\qquad y=\frac{Q_1-Q_2}{\sqrt2}.
\end{gathered}
$$
其中 $C_j,\phi_j$ 由初始条件确定。模 1 中 $x=y$，模 2 中 $x=-y$。当 $|\alpha|=\omega_0^2$ 时，零频模的解为 $Q_j=a_j+b_jt$。当 $|\alpha|>\omega_0^2$ 时，有一个模的频率平方为负，其通解包含指数增长项，平衡点失稳。

### 弱耦合时的拍

当 $0<|\alpha|\ll\omega_0^2$ 时，
$$
\omega_1\simeq\omega_0-\frac{\alpha}{2\omega_0},
\qquad
\omega_2\simeq\omega_0+\frac{\alpha}{2\omega_0}.
$$
取 $C_1,C_2\ge 0$，记相位差为 $\Delta(t)=(\omega_2-\omega_1)t+\phi_2-\phi_1$。由两个近频振动的复振幅相加或相减，得到缓慢变化的振幅包络
$$
A_x^2(t)=\frac{C_1^2+C_2^2+2C_1C_2\cos\Delta(t)}{2},
\qquad
A_y^2(t)=\frac{C_1^2+C_2^2-2C_1C_2\cos\Delta(t)}{2}.
$$
两个模都被激发时，$x$ 的包络取最大值的时刻正是 $y$ 的包络取最小值的时刻，反之亦然。拍的角频率为 $|\omega_2-\omega_1|\simeq|\alpha|/\omega_0$。只激发一个模时，两个坐标都以恒定振幅振动。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. The equations of motion are $\ddot{x} + \omega_{0}^{2}x = \alpha y$ , $\ddot{y} + \omega_{0}^{2}y = \alpha x$ . The substitution (23.6) gives

$$
A _ {x} (\omega_ {0} ^ {2} - \omega^ {2}) = \alpha A _ {y}, \qquad A _ {y} (\omega_ {0} ^ {2} - \omega^ {2}) = \alpha A _ {z}.\tag{1}
$$

The characteristic equation is $(\omega_{0}^{2}-\omega)^{2}=\alpha^{2}$ , whence $\omega_{1}^{2}=\omega_{0}^{2}-\alpha$ , $\omega_{2}^{2}=\omega_{0}^{2}+\alpha$ . For $\omega=\omega_{1}$ , the equations (1) give $A_{x}=A_{y}$ , and for $\omega=\omega_{2}$ , $A_{x}=-A_{y}$ . Hence $x=(Q_{1}+Q_{2})/\sqrt{2}$ , $y=(Q_{1}-Q_{2})/\sqrt{2}$ , the coefficients $1/\sqrt{2}$ resulting from the normalisation of the normal co-ordinates as in equation (23.13).

For $\alpha \ll \omega_0^2$ (weak coupling) we have $\omega_{1} \simeq \omega_{0}| - \frac{1}{2}\alpha/\omega_{0}$ , $\omega_{2} \simeq \omega_{0}| + \frac{1}{2}\alpha/\omega_{0}$ . The variation of $x$ and $y$ is in this case a superposition of two oscillations with almost equal frequencies, i.e. beats of frequency $\omega_{2} - \omega_{1} = \alpha/\omega_{0}$ (see §22). The amplitude of $y$ is a minimum when that of $x$ is a maximum, and vice versa.

[Source: Mechanics, §23, Problem 1, English PDF pp. 96–97.]

---

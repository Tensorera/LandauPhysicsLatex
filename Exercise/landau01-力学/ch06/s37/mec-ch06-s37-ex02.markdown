## 题面

> [中文第 1 卷 · §37 · 第 2 题 · 原书 PDF 第 139 页 · TeX](../../../../ConvertedLatex%28CN%29/01Mechanics/chapters/ch06-ex-s37-problems.tex) / [英文第 1 卷 · §37 · 第 2 题 · 原书 PDF 第 148 页 · TeX](../../../../ConvertedLatex%28EN%29/01Mechanics/chapters/ch06-ex-s37-problems.tex)

设非对称陀螺的三个主转动惯量满足 $I_1<I_2<I_3$。当角动量的大小 $M$ 与转动动能 $E$ 满足 $M^2=2EI_2$ 时，求陀螺的自由转动。图 51 表示角动量端点在陀螺本体坐标系中的轨迹。

## 解答

### 解题思路

用 $M^2=2EI_2$ 把能量积分与角动量平方相减，可直接得到 $\Omega_1$ 和 $\Omega_3$ 的比例。再用两个守恒量把欧拉方程化成关于 $\Omega_2$ 的单变量方程，最后选 $x_2$ 为欧拉角的本体极轴来恢复空间姿态。

### 求本体系中的角速度分量

设 $M>0$，记 $\Omega_0=M/I_2=2E/M$。由 $M_i=I_i\Omega_i$ 以及两个守恒量，

$$
2E=\sum_{i=1}^3 I_i\Omega_i^2,
\qquad
M^2=\sum_{i=1}^3 I_i^2\Omega_i^2,
$$

可得

$$
0=M^2-2EI_2
=-I_1(I_2-I_1)\Omega_1^2+I_3(I_3-I_2)\Omega_3^2.
$$

令 $s=\Omega_2/\Omega_0$。把上面的比例代回能量式，得到

$$
\begin{aligned}
\Omega_1^2&=\Omega_0^2
\frac{I_2(I_3-I_2)}{I_1(I_3-I_1)}(1-s^2),\\
\Omega_3^2&=\Omega_0^2
\frac{I_2(I_2-I_1)}{I_3(I_3-I_1)}(1-s^2).
\end{aligned}
$$

在非恒定解上，$|s|<1$，所以 $\Omega_1,\Omega_3$ 各自保持符号。把这两个符号记作 $\epsilon_1,\epsilon_3$，令 $\eta=\epsilon_1\epsilon_3$。由第二条欧拉方程 $I_2\dot\Omega_2=(I_3-I_1)\Omega_3\Omega_1$，得到

$$
\frac{\mathrm ds}{\mathrm dt}
=\eta\lambda(1-s^2),
\qquad
\lambda=\Omega_0
\sqrt{\frac{(I_2-I_1)(I_3-I_2)}{I_1I_3}}.
$$

积分给出 $\operatorname{artanh}s=\eta\lambda(t-t_0)$，其中 $t_0$ 为 $\Omega_2=0$ 的时刻。令 $\tau=\lambda(t-t_0)$，则所有非恒定分支可写为

$$
\begin{aligned}
\Omega_1&=\frac{\epsilon_1\Omega_0}{\cosh\tau}
\sqrt{\frac{I_2(I_3-I_2)}{I_1(I_3-I_1)}},\\
\Omega_2&=\eta\Omega_0\tanh\tau,\\
\Omega_3&=\frac{\epsilon_3\Omega_0}{\cosh\tau}
\sqrt{\frac{I_2(I_2-I_1)}{I_3(I_3-I_1)}}.
\end{aligned}
$$

中文所列解取 $\epsilon_1=\epsilon_3=+1$，并把时间原点选在 $t_0$。英文 OCR 中 $s$、$\Omega_0$ 和时间尺度有错漏。归一化所用的惯量是 $I_2$，而增长率 $\lambda$ 含相邻惯量差 $I_2-I_1$ 和 $I_3-I_2$，这两个因子直接来自上述守恒量与欧拉方程。另有 $s=\pm1$ 的恒定解，对应绕中间惯量轴匀速转动。若 $M=0$，陀螺静止。

### 求空间姿态与渐近运动

取空间 $Z$ 轴沿固定的 $\mathbf M$，取右手顺序 $(x_3,x_1,x_2)$ 作为定义欧拉角的本体坐标轴。因此 $\theta$ 是 $x_2$ 正向与 $Z$ 轴的夹角，有

$$
\cos\theta=\frac{M_2}{M}=\eta\tanh\tau,
\qquad
\sin\theta\sin\psi=\frac{M_3}{M},
\qquad
\sin\theta\cos\psi=\frac{M_1}{M}.
$$

在每条非恒定分支上，$M_3$ 与 $M_1$ 具有共同的时间因子 $1/\cosh\tau$，所以 $\psi$ 为常量，其象限由两个分量的符号决定，且

$$
\tan\psi=\frac{I_3\Omega_3}{I_1\Omega_1}
=\eta\sqrt{\frac{I_3(I_2-I_1)}{I_1(I_3-I_2)}}.
$$

角速度在 $Z$ 轴上的分量同时满足

$$
\Omega_Z=\frac{\boldsymbol\Omega\cdot\mathbf M}{M}
=\frac{2E}{M}
=\dot\varphi+\dot\psi\cos\theta.
$$

由于 $\dot\psi=0$，得到 $\varphi=\Omega_0t+\varphi_0$。于是 $x_2$ 以恒定方位角速度绕 $Z$ 轴转动，而倾角随时间变化。对 $\eta=+1$ 的分支，$\theta$ 从 $\pi$ 渐近降到 $0$，此时 $x_2$ 正向趋于 $Z$ 正向，$\boldsymbol\Omega$ 在本体系中趋于沿 $x_2$ 正向。对 $\eta=-1$ 的分支，$\theta$ 从 $0$ 渐近升到 $\pi$，相应地趋于 $x_2$ 负向的是 $\boldsymbol\Omega$。这就是图 51 中连接中间惯量轴两个极点的分界轨迹，抵达任一极点所需的时间为无穷大。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. This case corresponds to the movement of the terminus of M along a curve through the pole on the $x_{2}$ -axis (Fig. 51). Equation (37.7) becomes $\mathrm{d}\tau/\mathrm{d}\tau=1-s^{2}$ , $\tau=t\sqrt{[(I_{3}-I_{1})(I_{3}-I_{2})/I_{1}I_{3}]}\Omega_{0}$ , $s=\Omega_{0}/\Omega_{0}$ , where $\Omega_{0}=M/I_{3}=2E/M$ . Integration of this equation and the use of formulae (37.6) gives

$$
\begin{array}{r l} & {\Omega_ {1} = \Omega_ {0} \sqrt {[ I _ {2} (I _ {3} - I _ {2}) / I _ {1} (I _ {3} - I _ {1}) ] \mathrm{sech} \tau},} \\ & {\Omega_ {2} = \Omega_ {0} \tanh \tau ,} \\ & {\Omega_ {3} = \Omega_ {0} \sqrt {[ I _ {2} (I _ {2} - I _ {1}) / I _ {3} (I _ {3} - I _ {1}) ] \mathrm{sech} \tau}.} \end{array}\tag{1}
$$

To describe the absolute motion of the top, we use Eulerian angles, defining $\theta$ as the angle between the $Z$ -axis (direction of M) and the $x_{2}$ -axis (not the $x_{3}$ -axis as previously). In formulae (37.14) and (37.16), which relate the components of the vector $\Omega$ to the Eulerian angles, we

must cyclically permute the suffixes 1, 2, 3 to 3, 1, 2. Substitution of (1) in these formulae then gives $\cos \theta = \tanh \tau$ , $\phi = \Omega_0 t + \text{constant}$ , $\tan \psi = \sqrt{[I_3(I_2 - I_1)/I_1(I_3 - I_2)]}$ .

It is seen from these formulae that, as $t \to \infty$ , the vector $\Omega$ asymptotically approaches the $x_2$ -axis, which itself asymptotically approaches the $Z$ -axis.

[Source: Mechanics, §37, Problem 2, English PDF pp. 148–149.]

---

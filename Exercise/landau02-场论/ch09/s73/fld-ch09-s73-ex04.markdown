## 题面

> [中文第 2 卷 · §73 · 第 4 题 · 原书 PDF 第 235 页 · TeX](../../../../ConvertedLatex%28CN%29/02The%20Classical%20Theory%20of%20Fields/chapters/ch09-ex-s73-problems.tex)

将上一题的圆偏振平面波换成线偏振平面波，求粒子的辐射功率及其周期平均值。采用高斯单位制，粒子的质量和电荷为 $m,e$，波的角频率和电场峰值为 $\omega,E_0$。取波沿 $x$ 轴传播，电场沿 $y$ 轴，磁场沿 $z$ 轴，且 $H_z=E_y$。采用 §48 习题2中的闭合周期轨道，即在所选参考系中一个周期内没有净漂移。

## 解答

### 解题思路

平面波中的运动守恒 $\gamma(1-v_x/c)$，辐射公式中恰好出现它的平方。周期平均仍须从波相位换回实验室时间，因为粒子的纵向运动会改变它经历相位的快慢。

### 瞬时功率与平面波中的守恒量

设 $\boldsymbol\beta=\mathbf v/c$。用洛伦兹力改写利纳德公式，有

$$
I=\frac{2e^4}{3m^2c^3}\gamma^2
\left[(\mathbf E+\boldsymbol\beta\times\mathbf H)^2
-(\boldsymbol\beta\cdot\mathbf E)^2\right].
$$

在 $xy$ 平面运动时，$\mathbf E+\boldsymbol\beta\times\mathbf H=E_y(\beta_y,1-\beta_x,0)$，而 $\boldsymbol\beta\cdot\mathbf E=\beta_y E_y$。所以

$$
I=\frac{2e^4 E_y^2}{3m^2c^3}\gamma^2(1-\beta_x)^2.
$$

定义无量纲动量 $u_i=p_i/(mc)$ 和相位 $\phi=\omega(t-x/c)$。由于 $\mathrm d(\gamma mc^2)/\mathrm dt=eE_yv_y$，且 $\mathrm dp_x/\mathrm dt=eE_yv_y/c$，故 $h=\gamma-u_x=\gamma(1-\beta_x)>0$ 为常量。对 $E_y=E_0\cos\phi$，横向运动方程给出

$$
\frac{\mathrm d\phi}{\mathrm dt}=\frac{\omega h}{\gamma},
\qquad
\frac{\mathrm du_y}{\mathrm d\phi}=\frac{eE_0}{mc\omega}\cos\phi.
$$

令 $a_0=eE_0/(mc\omega)$。一个周期的横向位移正比于 $\int_0^{2\pi}u_y\,\mathrm d\phi$，故闭合轨道要求 $u_y=a_0\sin\phi$。再由 $\gamma^2=1+u_x^2+u_y^2$ 得

$$
\gamma=\frac{1+h^2+a_0^2\sin^2\phi}{2h},
\qquad
u_x=\frac{1-h^2+a_0^2\sin^2\phi}{2h}.
$$

同理，纵向闭合要求 $\int_0^{2\pi}u_x\,\mathrm d\phi=0$，所以 $h^2=1+a_0^2/2$。

### 实验室时间平均

令 $C=2e^4E_0^2/(3m^2c^3)$，则 $I=Ch^2\cos^2\phi$。用 $\mathrm dt=\gamma\,\mathrm d\phi/(\omega h)$ 加权，并用 $\langle\cos^2\phi\rangle_\phi=1/2$、$\langle\cos^2\phi\sin^2\phi\rangle_\phi=1/8$，得到

$$
\overline I
=Ch^2\frac{\langle\gamma\cos^2\phi\rangle_\phi}
{\langle\gamma\rangle_\phi}
=Ch^2\frac{(1+h^2)/2+a_0^2/8}{1+h^2+a_0^2/2}
=\boxed{\displaystyle
\frac{e^4E_0^2}{3m^2c^3}
\left[1+\frac38\left(\frac{eE_0}{mc\omega}\right)^2\right].}
$$

弱场极限下，平均功率是峰值电场所对应的非相对论功率的一半。

## 原始解答

> 本题按中文版收录，以下为中文原解的扫描识别文本。 公式和符号可对照上方原页链接核查。

解：按照 §48 习题 2 的结果，运动发生在 $xy$ 平面内，穿过波的传播方向（ $x$ 轴）和 $\pmb{E}$ 的方向（ $y$ 轴）；磁场 $\pmb{H}$ 沿 $z$ 方向（且有 $H_z = E_y$ ）。从（73.7）我们得到：

$$
I = \frac {2 e ^ {4} E ^ {2}}{3 m ^ {2} c ^ {3}} \frac {(1 - v _ {x} / c) ^ {2}}{1 - v ^ {2} / c ^ {2}}.
$$

使用所引习题的参数表示，对运动周期作平均，得到结果

$$
\overline {{I}} = \frac {e ^ {4} E _ {0} ^ {2}}{3 m ^ {2} c ^ {3}} \left[ 1 + \frac {3}{8} \left(\frac {e E _ {0}}{m c \omega}\right) ^ {2} \right].
$$

---

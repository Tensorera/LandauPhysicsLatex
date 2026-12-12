## 题面

> [中文第 1 卷 · §39 · 第 3 题 · 原书 PDF 第 148 页 · TeX](../../../../ConvertedLatex%28CN%29/01Mechanics/chapters/ch06-ex-s39-problems.tex) / [英文第 1 卷 · §39 · 第 3 题 · 原书 PDF 第 156 页 · TeX](../../../../ConvertedLatex%28EN%29/01Mechanics/chapters/ch06-ex-s39-problems.tex)

求地球自转对单摆微振动的影响，即傅科摆问题。

## 解答

### 解题思路

小振幅下，摆球的竖直位移是二阶小量，可以先写出水平面内的两个振动方程。用复变量 $x+\mathrm i y$ 合并这两个方程，就能从解的相位中读出摆动图样相对地面的转速。

### 水平振动方程

取摆球平衡位置为原点，取 $z$ 轴竖直向上，水平的 $x,y$ 轴与之构成右手坐标系。设摆长为 $\ell$，重力加速度大小为 $g$，忽略地球自转时的固有角频率为 $\omega=\sqrt{g/\ell}$。摆球的竖直位移为

$$
z=\ell-\sqrt{\ell^2-x^2-y^2}
\simeq \frac{x^2+y^2}{2\ell}.
$$

因此在线性近似中，水平回复加速度为 $-\omega^2(x,y)$，计算科里奥利加速度时可取 $\boldsymbol v=(\dot x,\dot y,0)$。科里奥利加速度的水平分量只含自转角速度的竖直分量 $\Omega_z=\Omega\sin\lambda$，其中 $\lambda$ 为纬度。略去 $\Omega^2$ 项后，方程为

$$
\ddot x+\omega^2 x=2\Omega_z\dot y,
\qquad
\ddot y+\omega^2 y=-2\Omega_z\dot x.
$$

### 摆动图样的进动

令 $\xi=x+\mathrm i y$，把第二式乘以 $\mathrm i$ 后与第一式相加，得

$$
\ddot\xi+2\mathrm i\Omega_z\dot\xi+\omega^2\xi=0.
$$

令 $\xi=e^{-\mathrm i\Omega_z t}\eta$，代入后有

$$
\ddot\eta+(\omega^2+\Omega_z^2)\eta=0.
$$

与原方程的一阶精度一致地略去 $\Omega_z^2$，于是

$$
\xi(t)=e^{-\mathrm i\Omega_z t}
\bigl(A_1e^{\mathrm i\omega t}+A_2e^{-\mathrm i\omega t}\bigr),
$$

其中 $A_1,A_2$ 由初始位置和速度决定。括号内描述频率为 $\omega$ 的平面简谐振动，轨迹一般为椭圆，直线摆动是它的退化情形。外部的相位因子使整幅摆动图样相对地面转过角度 $-\Omega_z t$。

以绕向上的 $z$ 轴按右手规则转动为正，进动角速度为

$$
\boxed{\omega_{\mathrm{进动}}=-\Omega\sin\lambda}.
$$

从上方俯视，北半球顺时针进动，南半球逆时针进动，赤道处的一阶进动为零。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. Neglecting the vertical displacement of the pendulum, as being a quantity of the second order of smallness, we can regard the motion as taking place in the horizontal xy-plane. Omitting terms in $\Omega^{2}$ , we have the equations of motion $\ddot{x}+\omega^{2}x=2\Omega_z\dot{y}$, $\ddot{y}+\omega^{2}y=-2\Omega_z\dot{x}$ , where $\omega$ is the frequency of oscillation of the pendulum if the Earth's rotation is neglected. Multiplying the second equation by i and adding, we obtain a single equation

$\ddot{\xi} + 2i\Omega_z\dot{\xi} + \omega^{2}\xi = 0$ for the complex quantity $\xi = x + iy$ . For $\Omega_z \ll \omega$ , the solution of this equation is

$$
\xi = \exp (- i \Omega_ {z} t) [ A _ {1} \exp (i \omega t) + A _ {2} \exp (- i \omega t) ]
$$

or

$$
x + i y = (x _ {0} + i y _ {0}) \exp (- i \Omega_ {z} t),
$$

where the functions $x_0(t), y_0(t)$ give the path of the pendulum when the Earth's rotation is neglected. The effect of this rotation is therefore to turn the path about the vertical with angular velocity $\Omega_z$ .

[Source: Mechanics, §39, Problem 3, English PDF pp. 156–157.]

---

## 题面

> [中文第 6 卷 · §12 · 第 4 题 · 原书 PDF 第 56 页 · TeX](../../../../ConvertedLatex%28CN%29/06Fluid%20Mechanics/chapters/ch01-ex-s12-problems.tex) / [英文第 6 卷 · §12 · 第 4 题 · 原书 PDF 第 49 页 · TeX](../../../../ConvertedLatex%28EN%29/06Fluid%20Mechanics/chapters/ch01-ex-s12-problems.tex)

宽为 $a$、长为 $b$ 的矩形池中盛有深度为 $h$ 的液体。求液体小振动的固有频率（见 §69）。

## 解答

### 解题思路

池底和侧壁都要求流体的法向速度为零，因此可以用沿池宽、池长方向的余弦驻波来满足边界条件。侧壁决定允许的水平波数，自由面条件再将这些波数转换为固有频率。

### 刚性池壁所允许的驻波

沿池宽和池长分别取 $x$、$y$ 轴，使 $0\le x\le a$、$0\le y\le b$。取静止自由面为 $z=0$，池底为 $z=-h$，$z$ 向上。在线性不可压缩势流近似下，速度势 $\varphi$ 满足 $\nabla^2\varphi=0$。设

$$
\varphi=f(x,y)\cosh[k(z+h)]\cos\omega t,
$$

其中 $k$ 是水平波数，$\omega$ 是固有角频率。竖直因子自动满足池底的无穿透条件 $\partial_z\varphi=0$。代入拉普拉斯方程可得

$$
\partial_x^2 f+\partial_y^2 f+k^2f=0.
$$

侧壁上的无穿透条件分别为 $x=0,a$ 处 $\partial_x f=0$，以及 $y=0,b$ 处 $\partial_y f=0$。取 $f=\cos(px)\cos(qy)$，代入方程得到 $k^2=p^2+q^2$。两组侧壁的条件分别给出

$$
p=\frac{m\pi}{a},\qquad q=\frac{n\pi}{b},
\qquad m,n=0,1,2,\ldots
$$

矩形区域的这一组余弦本征函数可以展开任意满足侧壁条件的水平驻波形状。

### 自由面条件与固有频率

记自由面位移为 $\zeta$。设外界压强恒定，忽略表面张力。在 $z=0$ 处，线性运动条件和压强条件为

$$
\partial_t\zeta=\partial_z\varphi,\qquad
\partial_t\varphi+g\zeta=0,
$$

其中 $g$ 为重力加速度。消去 $\zeta$，再代入驻波形式，得到

$$
gk\sinh(kh)-\omega^2\cosh(kh)=0.
$$

因此固有角频率为

$$
\boxed{
\omega_{mn}=\sqrt{gk_{mn}\tanh(k_{mn}h)},\qquad
k_{mn}=\pi\sqrt{\frac{m^2}{a^2}+\frac{n^2}{b^2}},
\qquad (m,n)\ne(0,0).
}
$$

普通频率为 $\omega_{mn}/(2\pi)$。$m$ 或 $n$ 可以单独为零，此时自由面沿相应方向没有变化。$m=n=0$ 时速度势在空间上恒定，流体速度为零，因此没有相应的振荡模式。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. We take the x and y axes along two sides of the tank. Let us seek a solution in the form of a stationary wave:

$$
\phi = f (x, y) \cosh k (z + h) \cos \omega t.
$$

We obtain for $f$ the equation

$$
\frac {\partial^ {2} f}{\partial x ^ {2}} + \frac {\partial^ {2} f}{\partial y ^ {2}} + k ^ {2} f = 0,
$$

and the condition at the free surface gives, as in Problem 1, the relation

$$
\omega^ {2} = g k \tanh k h.
$$

We take the solution of the equation for $f$ in the form

$$
f = \cos p x \cos q y, \quad p ^ {2} + q ^ {2} = k ^ {2}.
$$

At the sides of the tank we must have the conditions

$$
\begin{array}{l l} v _ {x} = \partial \phi / \partial x = 0 & \text { for } \quad x = 0, a; \\ v _ {y} = \partial \phi / \partial y = 0 & \text { for } \quad y = 0, b. \end{array}
$$

Hence we find $p = m\pi / a$ , $q = n\pi / b$ , where $m, n$ are integers. The possible values of $k^2$ are therefore

$$
k ^ {2} = \pi^ {2} \left(\frac {m ^ {2}}{a ^ {2}} + \frac {n ^ {2}}{b ^ {2}}\right).
$$

---

## 题面

> [中文第 6 卷 · §69 · 第 1 题 · 原书 PDF 第 318 页 · TeX](../../../../ConvertedLatex%28CN%29/06Fluid%20Mechanics/chapters/ch08-ex-s69-problems.tex) / [英文第 6 卷 · §69 · 第 1 题 · 原书 PDF 第 280 页 · TeX](../../../../ConvertedLatex%28EN%29/06Fluid%20Mechanics/chapters/ch08-ex-s69-problems.tex)

求盛有流体的长方体容器中声波的本征频率。

## 解答

### 解题思路

刚性容器壁要求流体的法向速度为零。把速度势的空间部分分离成三个一维因子，每一对相对壁面就会分别将对应方向的波数限制为离散值。

### 刚性壁边界与本征频率

设流体均匀、静止，声速为 $c$，容器三条边长为 $\alpha,\beta,\gamma$。取容器范围为 $0\le x\le\alpha$、$0\le y\le\beta$、$0\le z\le\gamma$。令质点速度扰动为 $\boldsymbol v=\nabla\varphi$，并取简谐速度势 $\varphi(\boldsymbol r,t)=\operatorname{Re}[\Phi(\boldsymbol r)e^{-i\omega t}]$。波动方程给出

$$
\nabla^2\Phi+\frac{\omega^2}{c^2}\Phi=0.
$$

刚性壁面上 $\partial\Phi/\partial n=0$。取 $\Phi=X(x)Y(y)Z(z)$，分离变量后，三个因子分别满足

$$
X''+k_x^2X=0,\qquad
Y''+k_y^2Y=0,\qquad
Z''+k_z^2Z=0,\qquad
k_x^2+k_y^2+k_z^2=\frac{\omega^2}{c^2}.
$$

以 $x$ 方向为例，$X'(0)=0$ 使非零波数的解只保留余弦，$X'(\alpha)=0$ 则给出 $\sin(k_x\alpha)=0$。零波数时，两个边界条件给出常数解，也可用余弦表示。$y$ 方向的条件 $Y'(0)=Y'(\beta)=0$ 给出 $\sin(k_y\beta)=0$，$z$ 方向的条件 $Z'(0)=Z'(\gamma)=0$ 给出 $\sin(k_z\gamma)=0$，两方向都允许零波数的常数解。于是

$$
k_x=\frac{m\pi}{\alpha},\qquad
k_y=\frac{n\pi}{\beta},\qquad
k_z=\frac{p\pi}{\gamma},
$$

其中 $m,n,p$ 可取非负整数，对应的空间振型为三个余弦因子的乘积。本征角频率为

$$
\boxed{
\omega_{mnp}=c\pi\sqrt{
\frac{m^2}{\alpha^2}+\frac{n^2}{\beta^2}+\frac{p^2}{\gamma^2}
}.
}
$$

$m=n=p=0$ 给出空间常数的零频解，速度扰动处处为零，故声学振动模态取至少一个指标非零。普通频率为 $f_{mnp}=\omega_{mnp}/(2\pi)$。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. We seek a solution of the equation (69.2) in the form

$$
\phi_ {0} = \text { constant } \times \cos q x \cos r y \cos s z,
$$

where $q^{2} + r^{2} + s^{2} = \omega^{2}/c^{2}$ . At the walls of the vessel we have the conditions $v_{x} = \partial\phi/\partial x = 0$ for x = 0 and a, $\partial\phi/\partial y = 0$ for y = 0 and b, $\partial\phi/\partial z = 0$ for z = 0 and c, where a, b, c are the sides of the cuboid. Hence we find q = mπ/a, r = nπ/b, s = pπ/c, where m, n, p are any integers. Thus the characteristic frequencies are

$$
\omega^ {2} = c ^ {2} \pi^ {2} (m ^ {2} / a ^ {2} + n ^ {2} / b ^ {2} + p ^ {2} / c ^ {2}).
$$

---

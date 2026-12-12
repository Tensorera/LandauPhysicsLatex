## 题面

> [中文第 7 卷 · §22 · 第 3 题 · 原书 PDF 第 119 页 · TeX](../../../../ConvertedLatex%28CN%29/07Theory%20of%20Elasticity/chapters/ch03-ex-s22-problems.tex) / [英文第 7 卷 · §22 · 第 3 题 · 原书 PDF 第 116 页 · TeX](../../../../ConvertedLatex%28EN%29/07Theory%20of%20Elasticity/chapters/ch03-ex-s22-problems.tex)

试确定一个半径为 $R$、表面自由的均匀各向同性弹性球的径向固有振动频率。

## 解答

### 解题思路

球对称径向位移可以写成一个标量势的径向导数，因此球内方程只含纵波波速。求出球心正则的解后，再用球面上的径向应力为零确定允许的频率。径向应力还含有剪切模量，所以最终频率方程也会含有横波波速。

### 求球内的径向位移

取球心为原点，$r$ 为径向坐标。设位移为 $\boldsymbol u=u_r(r,t)\boldsymbol e_r$，并写成

$$
\boldsymbol u=\nabla\varphi,\qquad
u_r=\frac{\partial\varphi}{\partial r}.
$$

设 $c_l,c_t$ 分别为纵波、横波波速。由于 $\nabla\times\boldsymbol u=0$，线性弹性运动方程化为 $\ddot{\boldsymbol u}=c_l^2\nabla(\nabla\cdot\boldsymbol u)$。将势中只依赖时间的部分选取适当，可令 $\ddot\varphi=c_l^2\Delta\varphi$。取时间因子 $\mathrm e^{-\mathrm i\omega t}$，略去公共时间因子后有

$$
\varphi''+\frac2r\varphi'+k^2\varphi=0,\qquad
k=\frac{\omega}{c_l},
$$

其中撇号表示对 $r$ 求导。这等价于 $(r\varphi)''+k^2(r\varphi)=0$。其中的 $\cos(kr)/r$ 支在球心导致奇异位移，应当舍去，于是

$$
\varphi(r)=A\frac{\sin kr}{r}.
$$

这个解在球心附近给出 $u_r=\varphi'=O(r)$，与球心处位移的正则性相符。

### 用自由表面条件定频

径向应变为 $\varepsilon_{rr}=\varphi''$，两个切向正应变均为 $\varphi'/r$，应变迹为 $\Delta\varphi$。以 $\rho$ 表示密度，径向应力为

$$
\begin{aligned}
\frac{\sigma_{rr}}{\rho}
&=(c_l^2-2c_t^2)\Delta\varphi+2c_t^2\varphi''\\
&=c_l^2\Delta\varphi-\frac{4c_t^2}{r}\varphi'
=-\omega^2\varphi-\frac{4c_t^2}{r}\varphi'.
\end{aligned}
$$

这里体积应变前的系数为 $\lambda/\rho=c_l^2-2c_t^2$，其中 $\lambda$ 是第一拉梅常数。给定英文材料在该系数的首项误用了 $c_t^2$，其波动方程中的时间导数也应为二阶。

由于球对称，球面上没有切向牵引。将

$$
\varphi'(R)=\frac{A}{R^2}\bigl(kR\cos kR-\sin kR\bigr)
$$

代入 $\sigma_{rr}(R)=0$，令 $x=kR$，得到

$$
\boxed{
\left(1-\frac{c_l^2}{4c_t^2}x^2\right)\sin x-x\cos x=0.
}
$$

在分母非零时，也可写成题给材料中的形式

$$
\frac{\tan x}{x}
=\frac{1}{1-(xc_l/2c_t)^2}.
$$

未作除法的方程也适用于 $\cos x$ 与 $1-(xc_l/2c_t)^2$ 同时为零的情形。设该方程的正根按从小到大排列为 $x_n$，则径向固有角频率为

$$
\boxed{\omega_n=\frac{c_l}{R}x_n,\qquad n=1,2,\ldots.}
$$

普通频率为 $\omega_n/(2\pi)$。方程形式上的零根不对应径向振动。在零频率下，球心正则的静态径向位移只能取 $u_r=ar$，而自由表面要求 $3Ka=0$，其中体积模量 $K>0$，故只有零位移。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. We take spherical polar co-ordinates, with the origin at the centre of the sphere. For radial vibrations, u is along the radius, and is a function of r and t only. Hence curl u = 0. We define the displacement “potential” $\phi$ by $u_{r} = u = \partial\phi/\partial r$ . The equation of motion, expressed in terms of $\phi$ , is just the wave equation $ct^{2}\triangle\phi = \dot{\phi}$ , or, for oscillations periodic in time ( $\sim e^{-i\omega t}$ ),

$$
\triangle \phi \equiv \frac {1}{r ^ {2}} \frac {\partial}{\partial r} \left(r ^ {2} \frac {\partial \phi}{\partial r}\right) = - k ^ {2} \phi , k = \omega / c _ {l}.\tag{1}
$$

The solution which is finite at the origin is $\phi = (A/r) \sin kr$ (the time factor is omitted). The radial stress is

$$
\begin{array}{r} \sigma_ {r r} = \rho \Bigl \{(c _ {t} ^ {2} - 2 c _ {t} ^ {2}) u _ {i i} + 2 c _ {t} ^ {2} u _ {r r} \Bigr \} \\ = \rho \Bigl \{(c _ {t} ^ {2} - 2 c _ {t} ^ {2}) \triangle \phi + 2 c _ {t} ^ {2} \phi^ {\prime \prime} \Bigr \} \end{array}
$$

or, using (1),

$$
\sigma_ {r r} / \rho = - \omega^ {2} \phi - 4 c _ {t} ^ {2} \phi^ {\prime} / r.\tag{2}
$$

The boundary condition $\sigma_{rr}(R) = 0$ leads to the equation

$$
\frac {\tan k R}{k R} = \frac {1}{1 - (k R c _ {l} / 2 c _ {t}) ^ {2}},\tag{3}
$$

whose roots determine the characteristic frequencies $\omega = k c_{l}$ of the vibrations.

---

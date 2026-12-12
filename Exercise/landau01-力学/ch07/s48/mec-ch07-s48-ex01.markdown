## 题面

> [中文第 1 卷 · §48 · 第 1 题 · 原书 PDF 第 172 页 · TeX](../../../../ConvertedLatex%28CN%29/01Mechanics/chapters/ch07-ex-s48-problems.tex) / [英文第 1 卷 · §48 · 第 1 题 · 原书 PDF 第 181 页 · TeX](../../../../ConvertedLatex%28EN%29/01Mechanics/chapters/ch07-ex-s48-problems.tex)

质量为 $m$ 的质点在势能

$$
U=\frac{\alpha}{r}-Fz
$$

所描述的库仑场和均匀场的复合场中运动，其中 $r=|\boldsymbol r|$，$\alpha$ 和 $F$ 为常数。求哈密顿–雅可比方程的全积分，并求这一运动特有的、用坐标和动量表示的守恒量。

## 解答

### 解题思路

选取以 $z$ 轴为对称轴的抛物坐标，使 $r$ 和 $z$ 分别成为两个坐标的和与差。分离方程后，再把分离常数中的正则动量换成柱坐标动量，即可得到所求守恒量。

### 在抛物坐标中分离变量

令 $\rho,\varphi,z$ 为柱坐标，定义

$$
\xi=r+z,\qquad \eta=r-z,\qquad
\rho^2=\xi\eta,\qquad z=\frac{\xi-\eta}{2}.
$$

把 $\rho=\sqrt{\xi\eta}$ 和 $z=(\xi-\eta)/2$ 代入 $\mathrm d\rho^2+\mathrm dz^2+\rho^2\mathrm d\varphi^2$，线元为

$$
\mathrm d\boldsymbol r^2
=\frac{\xi+\eta}{4\xi}\,\mathrm d\xi^2
+\frac{\xi+\eta}{4\eta}\,\mathrm d\eta^2
+\xi\eta\,\mathrm d\varphi^2.
$$

势能可写为 $U=[a(\xi)+b(\eta)]/(\xi+\eta)$，其中

$$
a(\xi)=\alpha-\frac F2\xi^2,\qquad
b(\eta)=\alpha+\frac F2\eta^2.
$$

由于势能与时间和方位角无关，取 $S=-Et+L\varphi+S_\xi(\xi)+S_\eta(\eta)$，其中 $L=p_\varphi$。由线元确定动能，哈密顿–雅可比方程为

$$
\frac{2}{m(\xi+\eta)}
\left(\xi (S_\xi')^2+\eta (S_\eta')^2\right)
+\frac{L^2}{2m\xi\eta}
+\frac{a(\xi)+b(\eta)}{\xi+\eta}=E.
$$

乘以 $m(\xi+\eta)$ 后，利用 $(\xi+\eta)/(\xi\eta)=1/\xi+1/\eta$，把两组单变量项分别置为 $\beta$ 和 $-\beta$。写 $p_\xi=S_\xi'$、$p_\eta=S_\eta'$，得到

$$
\begin{aligned}
2\xi p_\xi^2+ma(\xi)-mE\xi+\frac{L^2}{2\xi}&=\beta,\\
2\eta p_\eta^2+mb(\eta)-mE\eta+\frac{L^2}{2\eta}&=-\beta.
\end{aligned}
$$

因此，以 $E,L,\beta$ 为独立参数的局部全积分是

$$
\begin{aligned}
S={}&-Et+L\varphi\\
&+\int^\xi \epsilon_\xi
\sqrt{\frac{\beta-m\alpha+mEu+\tfrac12 mFu^2-L^2/(2u)}{2u}}\,\mathrm du\\
&+\int^\eta \epsilon_\eta
\sqrt{\frac{-\beta-m\alpha+mEv-\tfrac12 mFv^2-L^2/(2v)}{2v}}\,\mathrm dv .
\end{aligned}
$$

$\epsilon_\xi,\epsilon_\eta=\pm1$ 分别选定两个动量的分支，经过相应的转向点时换支。

### 将分离常数化为相空间守恒量

在柱坐标中，$p_\rho=m\dot\rho$，$p_z=m\dot z$，$p_\varphi=m\rho^2\dot\varphi$。保持动量一形式 $p_\xi\,\mathrm d\xi+p_\eta\,\mathrm d\eta=p_\rho\,\mathrm d\rho+p_z\,\mathrm dz$，得到

$$
p_\xi=\frac{\eta}{2\rho}p_\rho+\frac12p_z,\qquad
p_\eta=\frac{\xi}{2\rho}p_\rho-\frac12p_z.
$$

两条分离方程相减时，动量平方项和方位角项分别化为

$$
2\xi p_\xi^2-2\eta p_\eta^2=z(p_z^2-p_\rho^2)+2\rho p_\rho p_z,
\qquad
\frac{L^2}{2\xi}-\frac{L^2}{2\eta}=-\frac{zL^2}{\rho^2}.
$$

再代入 $a(\xi)-b(\eta)=-F(\xi^2+\eta^2)/2$，有

$$
2\beta=z(p_z^2-p_\rho^2)+2\rho p_\rho p_z-\frac{zL^2}{\rho^2}
-2mEz-\frac{mF}{2}(\xi^2+\eta^2).
$$

用 $2mE=p_\rho^2+p_z^2+L^2/\rho^2+2m(\alpha/r-Fz)$ 消去 $E$，并用 $\xi^2+\eta^2=4z^2+2\rho^2$，得

$$
\beta=-m\left[
\frac{\alpha z}{r}
+\frac{p_\rho}{m}(zp_\rho-\rho p_z)
+\frac{zL^2}{m\rho^2}
\right]-\frac{mF}{2}\rho^2.
$$

括号内是矢量 $\boldsymbol A=\boldsymbol p\times(\boldsymbol r\times\boldsymbol p)/m+\alpha\boldsymbol r/r$ 的 $z$ 分量。因而也可将所求守恒量写成

$$
-\frac{\beta}{m}=A_z+\frac F2\rho^2.
$$

当 $F=0$ 时，它化为纯库仑场的拉普拉斯–龙格–楞次矢量的 $z$ 分量。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. The field is of the type (48.15), with $a(\xi) = \alpha - \frac{1}{2} F\xi^2$ , $b(\eta) = \alpha + \frac{1}{2} F\eta^2$ . The complete integral of the Hamilton-Jacobi equation is given by (48.16) with these functions $a(\xi)$ and $b(\eta)$ . To determine the significance of the constant $\beta$ , we write the equations

$$
2 \xi p _ {\xi} ^ {+} + m a (\xi) \quad m E \xi + \frac {1}{2} p _ {3} ^ {+} / \xi = \beta ,
$$

$$
2 \eta p _ {\eta} ^ {2} + m b (\eta) - m E \eta + \frac {1}{2} p _ {\phi} ^ {2 /} \eta = - \beta .
$$

Subtracting, and expressing the momenta $p_{z} = \partial S / \partial \xi$ and $p_{q} = \partial S / \partial \eta$ in terms of the momenta $p = \partial S / \partial \rho$ and $p_z = \partial S / \partial z$ in cylindrical co-ordinates, we obtain after a simple calculation

$$
\beta = - m \left[ \frac {\alpha z}{r} + \frac {p _ {o}}{m} (z p - \rho p _ {z}) + \frac {p _ {o} ^ {2}}{m \rho^ {2}} z \right] - \frac {1}{2} m F \rho^ {2}.
$$

The expression in the brackets is an integral of the motion that is specific to the pure Coulomb field (the z-component of the vector (15.17)).

[Source: Mechanics, §48, Problem 1, English PDF p. 181.]

---

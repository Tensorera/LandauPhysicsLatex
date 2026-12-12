## 题面

> [中文第 1 卷 · §48 · 第 2 题 · 原书 PDF 第 173 页 · TeX](../../../../ConvertedLatex%28CN%29/01Mechanics/chapters/ch07-ex-s48-problems.tex) / [英文第 1 卷 · §48 · 第 2 题 · 原书 PDF 第 181 页 · TeX](../../../../ConvertedLatex%28EN%29/01Mechanics/chapters/ch07-ex-s48-problems.tex)

质量为 $m$ 的质点在两个相距 $2\sigma$ 的固定力心产生的库仑场中运动。设质点到两力心的距离分别为 $r_1,r_2$，势能为

$$
U=\frac{\alpha_1}{r_1}+\frac{\alpha_2}{r_2}.
$$

求哈密顿–雅可比方程的全积分，并求这一运动特有的、用坐标和动量表示的守恒量。守恒量中的几何角 $\theta_1,\theta_2$ 见图 55，下文用两力心的位置明确其取向。

## 解答

### 解题思路

用两力心作为长旋转椭球坐标的焦点，使势能在乘以 $\xi^2-\eta^2$ 后分成两项。求出分离常数后，把它写成柱坐标动量的二次式，再辨认其中关于两力心连线中点的角动量。

### 两焦点坐标与全积分

取两力心的中点为原点，令力心 $1$ 位于 $z=\sigma$，力心 $2$ 位于 $z=-\sigma$。定义

$$
\xi=\frac{r_1+r_2}{2\sigma},\qquad
\eta=\frac{r_2-r_1}{2\sigma}.
$$

于是 $r_1=\sigma(\xi-\eta)$、$r_2=\sigma(\xi+\eta)$。由两距离的平方之差及柱坐标距离公式得到

$$
z=\sigma\xi\eta,\qquad
\rho^2=\sigma^2(\xi^2-1)(1-\eta^2).
$$

将这两个关系代入柱坐标线元，得

$$
\mathrm d\boldsymbol r^2
=\sigma^2(\xi^2-\eta^2)
\left(\frac{\mathrm d\xi^2}{\xi^2-1}
+\frac{\mathrm d\eta^2}{1-\eta^2}\right)
+\rho^2\,\mathrm d\varphi^2.
$$

势能及其分离函数为

$$
U=\frac{a(\xi)+b(\eta)}{\xi^2-\eta^2},
\qquad
a(\xi)=\frac{\alpha_1+\alpha_2}{\sigma}\xi,\qquad
b(\eta)=\frac{\alpha_1-\alpha_2}{\sigma}\eta.
$$

令 $S=-Et+L\varphi+S_\xi(\xi)+S_\eta(\eta)$，其中 $L=p_\varphi$。由线元写出动能，用 $2m\sigma^2(\xi^2-\eta^2)$ 乘哈密顿–雅可比方程，并利用

$$
\frac{\xi^2-\eta^2}{(\xi^2-1)(1-\eta^2)}
=\frac{1}{\xi^2-1}+\frac{1}{1-\eta^2},
$$

得到两个单变量方程。把能量项分别写成与 $\xi^2-1$ 和 $1-\eta^2$ 成正比的形式，可将分离常数取为

$$
\begin{aligned}
(\xi^2-1)p_\xi^2+\frac{L^2}{\xi^2-1}
+2m\sigma^2\bigl[a(\xi)-E(\xi^2-1)\bigr]&=\beta,\\
(1-\eta^2)p_\eta^2+\frac{L^2}{1-\eta^2}
+2m\sigma^2\bigl[b(\eta)-E(1-\eta^2)\bigr]&=-\beta .
\end{aligned}
$$

故全积分为

$$
\begin{aligned}
S={}&-Et+L\varphi\\
&+\int^\xi \epsilon_\xi
\sqrt{\frac{\beta+2m\sigma^2[E(u^2-1)-a(u)]-L^2/(u^2-1)}
{u^2-1}}\,\mathrm du\\
&+\int^\eta \epsilon_\eta
\sqrt{\frac{-\beta+2m\sigma^2[E(1-v^2)-b(v)]-L^2/(1-v^2)}
{1-v^2}}\,\mathrm dv .
\end{aligned}
$$

这里 $E,L,\beta$ 是三个独立参数，$\epsilon_\xi,\epsilon_\eta=\pm1$ 选定各自的动量分支。

### 将分离常数写成动量和几何角

由 $p_\eta=p_\rho(\partial\rho/\partial\eta)_\xi+p_z(\partial z/\partial\eta)_\xi$ 得

$$
p_\eta=-\frac{\rho\eta}{1-\eta^2}p_\rho+\sigma\xi p_z.
$$

把它和 $2mE=p_\rho^2+p_z^2+L^2/\rho^2+2mU$ 代入第二条分离方程。$\beta$ 中与动量有关的部分为

$$
\begin{aligned}
&\sigma^2(1-\eta^2)\left(p_\rho^2+p_z^2+\frac{L^2}{\rho^2}\right)
-(1-\eta^2)p_\eta^2-\frac{L^2}{1-\eta^2}\\
&\qquad=(\sigma^2-z^2)p_\rho^2-\rho^2p_z^2
+2z\rho p_\rho p_z+(\sigma^2-r^2)\frac{L^2}{\rho^2},
\end{aligned}
$$

其中 $r^2=\rho^2+z^2$。关于两力心中点的角动量平方为

$$
M^2=|\boldsymbol r\times\boldsymbol p|^2
=(zp_\rho-\rho p_z)^2+r^2\frac{L^2}{\rho^2}.
$$

因此上面的动量二次式等于 $\sigma^2(p_\rho^2+L^2/\rho^2)-M^2$。势能贡献则为

$$
\begin{aligned}
2m\sigma^2\bigl[(1-\eta^2)U-b(\eta)\bigr]
&=2m\sigma\left(
\alpha_1\frac{1-\xi\eta}{\xi-\eta}
+\alpha_2\frac{1+\xi\eta}{\xi+\eta}
\right)\\
&=2m\sigma\left(
\alpha_1\frac{\sigma-z}{r_1}
+\alpha_2\frac{\sigma+z}{r_2}
\right).
\end{aligned}
$$

令 $\theta_i$ 为从力心 $i$ 指向质点的方向与从该力心指向另一力心的方向之间的夹角。图 55 中两角的余弦按此取向分别为 $(\sigma-z)/r_1$ 和 $(\sigma+z)/r_2$。所求守恒量为

$$
\beta=\sigma^2\left(p_\rho^2+\frac{p_\varphi^2}{\rho^2}\right)-M^2
+2m\sigma\bigl(\alpha_1\cos\theta_1+\alpha_2\cos\theta_2\bigr).
$$

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. This field is of the type (48.21), with $a(\xi) = (\alpha_{1} + \alpha_{2})\xi_{t}\sigma, b(\eta) = (\alpha_{1} - \alpha_{2})\eta/\sigma$ . The action $S(\xi, \eta, \varphi, t)$ is obtained by substituting these expressions in (48.22). The significance of the constant $\beta$ is found in a manner similar to that in Problem 1; in this case it expresses the conservation of the quantity

$$
\beta = \sigma^ {2} \left(p ^ {2} + \frac {p _ {\alpha} ^ {2}}{p ^ {2}}\right) - M ^ {2} + 2 m \sigma (\alpha_ {1} \cos \theta_ {1} + \alpha_ {2} \cos \theta_ {2}),
$$

$$
\begin{array}{r l} M ^ {2} & = (\mathbf {r} \times \mathbf {p}) ^ {\frac {1}{2}} \\ & = p ^ {\frac {2}{3}} z ^ {\frac {1}{2}} + p _ {z} ^ {2} p ^ {\frac {2}{3}} + \frac {r ^ {2} p _ {z} ^ {2}}{p ^ {\frac {2}{3}}} - 2 z p p _ {z} p _ {z}, \end{array}
$$

and $\theta_{1}$ and $\theta_{2}$ are the angles shown in Fig. 55.

Fig. 55 [English PDF p. 181]

[Source: Mechanics, §48, Problem 2, English PDF p. 181.]

---

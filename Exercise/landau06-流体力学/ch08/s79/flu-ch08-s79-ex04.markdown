## 题面

> [中文第 6 卷 · §79 · 第 4 题 · 原书 PDF 第 362 页 · TeX](../../../../ConvertedLatex%28CN%29/06Fluid%20Mechanics/chapters/ch08-ex-s79-problems.tex) / [英文第 6 卷 · §79 · 第 4 题 · 原书 PDF 第 317 页 · TeX](../../../../ConvertedLatex%28EN%29/06Fluid%20Mechanics/chapters/ch08-ex-s79-problems.tex)

设声音在由两种物质组成的混合物中传播，求扩散引起的附加声吸收。（И. Г. 沙波什尼科夫和 З. А. 戈尔德贝格，1952 年。）

## 解答

### 解题思路

先用无耗散声波确定温度梯度和压强梯度之间的关系，再求这两个梯度共同激发的扩散流。扩散流的平方决定熵产生率，将它折算成声能损失即可得到振幅吸收系数。

### 求声波激发的扩散流

设 $C$ 为组分 1 的质量分数，$\boldsymbol i$ 为该组分相对于混合物质量平均运动的扩散质量流密度，$D$ 为扩散系数。记 $\mu$ 为两组分单位质量化学势之差，$\mu_C=(\partial\mu/\partial C)_{p,T}$。对稳定的均匀混合物，$\mu_C>0$。

在弱耗散近似下，先取均匀混合物中的无耗散声波。此时比熵和质量分数随质点守恒，且背景均匀，所以声波的零阶扰动满足 $s'=C'=0$。计算由扩散引起的首阶耗散时，扩散流可用这列声波的温度和压强梯度求出，

$$
\boldsymbol i=-\rho D
\left(\frac{k_T}{T}\nabla T'+\frac{k_p}{p}\nabla p'\right),
$$

其中 $k_T$ 和 $k_p$ 分别为热扩散比和压强扩散比。此处省去的是正比于 $\nabla C'$ 的普通扩散项。$\boldsymbol i$ 本身一般非零，两组分有方向相反的扩散质量流，扩散也会在更高阶产生浓度扰动。

令 $g$ 为单位质量的吉布斯自由能，$s$ 为比熵。由 $dg=-s\,dT+\rho^{-1}dp+\mu\,dC$，得到压强扩散项所需的系数

$$
\frac{k_p}{p}
=\frac{1}{\mu_C}\left(\frac{\partial\mu}{\partial p}\right)_{T,C}
=\frac{1}{\mu_C}\left(\frac{\partial(1/\rho)}{\partial C}\right)_{p,T}
=-\frac{1}{\rho^2\mu_C}\left(\frac{\partial\rho}{\partial C}\right)_{p,T}.
$$

同样，在固定 $C$ 时，$(\partial s/\partial p)_{T,C}=-(\partial(1/\rho)/\partial T)_{p,C}$。于是由 $s'=0$ 和 $c_p=T(\partial s/\partial T)_{p,C}$ 得

$$
T'=-\frac{T}{\rho^2 c_p}
\left(\frac{\partial\rho}{\partial T}\right)_{p,C}p'.
$$

将两式代入扩散流，整理为

$$
\boldsymbol i=\frac{D B}{\rho\mu_C}\nabla p',
\qquad
B=\left(\frac{\partial\rho}{\partial C}\right)_{p,T}
+\frac{k_T\mu_C}{c_p}
\left(\frac{\partial\rho}{\partial T}\right)_{p,C}.
$$

### 由熵产生求吸收系数

扩散产生的单位体积、单位时间熵增为 $\mu_C|\boldsymbol i|^2/(T\rho D)$。乘以 $T$ 并取周期平均，得到扩散消耗声能的平均功率密度

$$
\overline Q_D
=\frac{\mu_C}{\rho D}\overline{|\boldsymbol i|^2}
=\frac{D B^2}{\rho^3\mu_C}\overline{|\nabla p'|^2}.
$$

对频率为 $\omega$ 的平面行波，记压强的复振幅为 $P$，声速为 $c$。在弱吸收近似下，取波数 $k=\omega/c$，于是 $\overline{|\nabla p'|^2}=k^2|P|^2/2$，平均声强 $I=|P|^2/(2\rho c)$。若振幅按 $\exp(-\gamma_D x)$ 衰减，声强的空间衰减率就是 $2\gamma_D I$。令它等于 $\overline Q_D$，得到应加到原吸收系数上的一项

$$
\boxed{
\gamma_D=
\frac{D\omega^2}{
2c\rho^2\left(\dfrac{\partial\mu}{\partial C}\right)_{p,T}}
\left[
\left(\frac{\partial\rho}{\partial C}\right)_{p,T}
+\frac{k_T}{c_p}
\left(\frac{\partial\rho}{\partial T}\right)_{p,C}
\left(\frac{\partial\mu}{\partial C}\right)_{p,T}
\right]^2
}.
$$

平方的是两种梯度所驱动的扩散流之和，所以热扩散与压强扩散可以加强彼此，也可以恰好抵消。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. The mixture contains an additional source of absorption of sound because the temperature and pressure gradients occurring in the sound wave result in irreversible processes of thermal diffusion and barodiffusion (but there is evidently no mass-concentration gradient, and therefore no mass transfer). This absorption is given by the term

$$
(1 / T \rho D) (\partial \mu / \partial C) _ {p, T} \int \mathbf {i} ^ {2} \mathbf {d} V
$$

in the rate of change of entropy (59.13); we here denote the concentration by C to distinguish it from c, the velocity of sound. The diffusion flux is

$$
\mathbf {i} = - \rho D [ (k _ {T} / T) \text {   grad   } T + (k _ {p} / p) \text {   grad   } p ],
$$

with $k_{p}$ given by (59.10). A calculation similar to that given in §79, using various relations between the derivatives of thermodynamic quantities, leads to the result that there must be added to the expression (79.6) for the absorption coefficient a term

$$
\gamma_ {D} = \frac {D \omega^ {2}}{2 c \rho^ {2} (\partial \mu / \partial C) _ {p , T}} \left\{\left(\frac {\partial \rho}{\partial C}\right) _ {p, T} + \frac {k _ {T}}{c _ {p}} \left(\frac {\partial \rho}{\partial T}\right) _ {p, C} \left(\frac {\partial \mu}{\partial C}\right) _ {p, T} \right\} ^ {2}.
$$

---

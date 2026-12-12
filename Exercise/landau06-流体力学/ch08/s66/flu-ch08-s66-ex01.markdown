## 题面

> [中文第 6 卷 · §66 · 第 1 题 · 原书 PDF 第 307 页 · TeX](../../../../ConvertedLatex%28CN%29/06Fluid%20Mechanics/chapters/ch08-ex-s66-problems.tex) / [英文第 6 卷 · §66 · 第 1 题 · 原书 PDF 第 272 页 · TeX](../../../../ConvertedLatex%28EN%29/06Fluid%20Mechanics/chapters/ch08-ex-s66-problems.tex)

求声波作用在两种流体分界面上所产生的平均压强。

## 解答

### 解题思路

平均声压可由声波传给界面的法向动量求出。先用法向能流守恒将透射波的能量密度换成入射波能量密度和反射率，再求界面两侧法向动量流的差。

### 斜入射时的平均压强

取法向由流体 1 指向流体 2，平面声波从流体 1 入射。两种流体的平衡密度和声速分别为 $\rho_i$ 和 $c_i$。入射角 $\theta_1$ 和折射角 $\theta_2$ 都相对法线测量，反射角等于入射角。以 $\overline E_1$、$\overline E'_1$、$\overline E_2$ 分别表示入射波、反射波和透射波的周期平均能量密度，并定义能量反射率 $R=\overline E'_1/\overline E_1$。

在无耗散且有传播透射波的情形，法向能流守恒给出

$$
c_1\overline E_1\cos\theta_1
=c_1\overline E'_1\cos\theta_1+c_2\overline E_2\cos\theta_2,
\qquad
\overline E_2=\overline E_1(1-R)\frac{c_1\cos\theta_1}{c_2\cos\theta_2}.
$$

对传播方向的单位矢量为 $\hat{\boldsymbol k}$ 的平面声波，平均声动量流张量为 $\overline E\,\hat k_i\hat k_j$。取其法向分量时，入射波和反射波都含有因子 $\cos^2\theta_1$。反射波虽沿负法向传播，但它携带的法向动量也为负，故在流体 1 一侧对法向动量流作正贡献。界面所受的平均声压 $P$ 以指向流体 2 为正，有

$$
\begin{aligned}
P&=(\overline E_1+\overline E'_1)\cos^2\theta_1-\overline E_2\cos^2\theta_2\\
&=\overline E_1\cos\theta_1
\left[(1+R)\cos\theta_1-(1-R)\frac{c_1}{c_2}\cos\theta_2\right].
\end{aligned}
$$

由界面切向波数连续，有 $\sin\theta_1/c_1=\sin\theta_2/c_2$。上式对非零入射角也可写成

$$
\boxed{P=\overline E_1\sin\theta_1\cos\theta_1
\left[(1+R)\cot\theta_1-(1-R)\cot\theta_2\right].}
$$

### 反射率和垂直入射

令 $Z_i=\rho_i c_i$ 为声阻抗，$A_{\mathrm i}$、$A_{\mathrm r}$、$A_{\mathrm t}$ 为三列波的压强振幅。界面上的声压和法向速度连续，故

$$
A_{\mathrm i}+A_{\mathrm r}=A_{\mathrm t},
\qquad
\frac{\cos\theta_1}{Z_1}(A_{\mathrm i}-A_{\mathrm r})
=\frac{\cos\theta_2}{Z_2}A_{\mathrm t}.
$$

入射波和反射波在同一种流体里，能量密度之比等于压强振幅之比的模平方。因此，当 $\theta_2$ 为实传播角时，

$$
R=\left(\frac{Z_2\cos\theta_1-Z_1\cos\theta_2}
{Z_2\cos\theta_1+Z_1\cos\theta_2}\right)^2.
$$

垂直入射时，$\theta_1=\theta_2=0$，此时

$$
1+R=\frac{2(Z_1^2+Z_2^2)}{(Z_1+Z_2)^2},
\qquad
1-R=\frac{4Z_1Z_2}{(Z_1+Z_2)^2}.
$$

代入 $P=\overline E_1[(1+R)-(c_1/c_2)(1-R)]$，得到

$$
\boxed{
P=2\overline E_1
\frac{\rho_1^2c_1^2+\rho_2^2c_2^2-2\rho_1\rho_2 c_1^2}
{(\rho_1c_1+\rho_2c_2)^2}.
}
$$

两侧流体完全相同时，$R=0$、$c_1=c_2$，由动量流之差得到 $P=0$。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. The sum of the total energy fluxes in the reflected and refracted waves must equal the incident energy flux. Taking the energy flux per unit area of the surface of separation, we can write this condition in the form $c_{1}E_{1}\cos\theta_{1}=c_{1}E_{1}'\cos\theta_{1}+c_{2}E_{2}\cos\theta_{2}$ , where $E_{1}, E_{1}'$ and $E_{2}$ are the energy densities in the three waves. Introducing the reflection coefficient $R=\overline{E_{1}^{\prime}/E_{1}}$ , we therefore have

$$
\overline {{{E}}} _ {2} = \frac {c _ {1} \cos \theta_ {1}}{c _ {2} \cos \theta_ {2}} (1 - R) \overline {{{E}}} _ {1}.
$$

The required pressure p is determined as the x-component of the momentum lost per unit time by the sound wave (per unit area of the boundary). Using the expression (65.12) for the momentum flux density tensor in a sound wave, we find

$$
p = \overline {{{E}}} _ {1} \cos^ {2} \theta_ {1} + \overline {{{E _ {1}} ^ {\prime}}} \cos^ {2} \theta_ {1} - \overline {{{E _ {2}}}} \cos^ {2} \theta_ {2}.
$$

Substituting for $\overline{E}_{2}$ , introducing R and using (66.2), we obtain

$$
p = \overline {{{E}}} _ {1} \sin \theta_ {1} \cos \theta_ {1} [ (1 + R) \cot \theta_ {1} - (1 - R) \cot \theta_ {2} ].
$$

For normal incidence $(\theta_{1} = 0)$ , we find, using (66.5),

$$
p = 2 \overline {{E}} _ {1} \left[ \frac {\rho_ {1} ^ {2} c _ {1} ^ {2} + \rho_ {2} ^ {2} c _ {2} ^ {2} - 2 \rho_ {1} \rho_ {2} c _ {1} ^ {2}}{\left(\rho_ {1} c _ {1} + \rho_ {2} c _ {2}\right) ^ {2}} \right].
$$

---

## 题面

> [中文第 7 卷 · §34 · 第 4 题 · 原书 PDF 第 173 页 · TeX](../../../../ConvertedLatex%28CN%29/07Theory%20of%20Elasticity/chapters/ch05-ex-s34-problems.tex) / [英文第 7 卷 · §35 · 第 4 题 · 原书 PDF 第 170 页 · TeX](../../../../ConvertedLatex%28EN%29/07Theory%20of%20Elasticity/chapters/ch05-ex-s35-problems.tex)

求薄板横向固有振动的阻尼系数。沿用第 3 题的频率条件 $\omega\gg\chi/h^2$，这里 $h$ 为板厚，$\chi$ 为热扩散率。

## 解答

### 解题思路

薄板弯曲时，距中面越远，面内拉伸或压缩越强。先由板面的零法向应力求出体积应变，再用厚度方向的温度梯度求耗散，并用薄板的弯曲刚度求振动能量。

### 柱面弯曲的应变和温度

取中面为 $xy$ 平面，$z$ 从中面沿厚度方向量起。先考虑给定解答采用的柱面弯曲，令横向位移为 $\zeta(x,t)$，曲率为 $b=\partial_x^2\zeta$。薄板小挠度理论给出 $u_{xx}=-zb$、$u_{yy}=0$。在板面自由的平面应力近似下，$\sigma_{zz}=0$ 给出

$$
u_{zz}=-\frac{\sigma_{\mathrm{ad}}}{1-\sigma_{\mathrm{ad}}}(u_{xx}+u_{yy}),
\qquad
u_{ii}=-\frac{1-2\sigma_{\mathrm{ad}}}{1-\sigma_{\mathrm{ad}}}zb.
$$

用 $T$、$\alpha$、$C_p$、$\varkappa$ 分别表示平衡温度、体膨胀系数、单位体积定压热容和热导率。由绝热温度与体积应变的关系，

$$
\tau=-\frac{T\alpha K_{\mathrm{ad}}}{C_p}u_{ii}
=\frac{T\alpha E_{\mathrm{ad}}}{3C_p(1-\sigma_{\mathrm{ad}})}zb.
$$

板内主要温度梯度为 $\partial_z\tau$。对厚度积分，再对振动周期取平均，得到

$$
-\overline{\dot{\mathcal E}}
=\frac{\varkappa T\alpha^2 E_{\mathrm{ad}}^2h}
{9C_p^2(1-\sigma_{\mathrm{ad}})^2}
\int\overline{b^2}\,\mathrm dA,
$$

其中 $\mathrm dA$ 是中面的面积元。

### 用弯曲能量求阻尼

平面应力条件下，柱面弯曲的 $\sigma_{xx}=E_{\mathrm{ad}}u_{xx}/(1-\sigma_{\mathrm{ad}}^2)$。由 $\int_{-h/2}^{h/2}z^2\,\mathrm dz=h^3/12$，平均势能为 $\tfrac12 D\int\overline{b^2}\,\mathrm dA$，其中 $D$ 为弯曲刚度。因此平均总能量为

$$
\overline{\mathcal E}=D\int\overline{b^2}\,\mathrm dA,
\qquad
D=\frac{E_{\mathrm{ad}}h^3}{12(1-\sigma_{\mathrm{ad}}^2)}.
$$

代入 $\beta=-\overline{\dot{\mathcal E}}/(2\overline{\mathcal E})$，得

$$
\boxed{\beta=
\frac{2\varkappa T\alpha^2 E_{\mathrm{ad}}}{3C_p^2h^2}
\frac{1+\sigma_{\mathrm{ad}}}{1-\sigma_{\mathrm{ad}}}.}
$$

用介质中的绝热纵波速度 $c_l$、横波速度 $c_t$ 和密度 $\rho$ 表示时，

$$
E_{\mathrm{ad}}=\rho c_t^2\frac{3c_l^2-4c_t^2}{c_l^2-c_t^2},
\qquad
\frac{1+\sigma_{\mathrm{ad}}}{1-\sigma_{\mathrm{ad}}}
=\frac{3c_l^2-4c_t^2}{c_l^2}.
$$

于是

$$
\boxed{\beta=
\frac{2\varkappa T\alpha^2\rho}{3C_p^2h^2}
\frac{(3c_l^2-4c_t^2)^2c_t^2}{(c_l^2-c_t^2)c_l^2}.}
$$

### 一般板模态的适用条件

对依赖 $x,y$ 的挠度 $\zeta$，面内应变的迹为 $-z\Delta_\parallel\zeta$，其中 $\Delta_\parallel=\partial_x^2+\partial_y^2$。所以耗散式中的 $b^2$ 应换成 $(\Delta_\parallel\zeta)^2$。但总能量还包含两个主曲率乘积所产生的项。将 $-\overline{\dot{\mathcal E}}$ 除以 $2\overline{\mathcal E}$ 时，上面的柱面弯曲结果须乘以

$$
\frac{\int\overline{(\Delta_\parallel\zeta)^2}\,\mathrm dA}
{\int\overline{(\Delta_\parallel\zeta)^2
-2(1-\sigma_{\mathrm{ad}})(\zeta_{xx}\zeta_{yy}-\zeta_{xy}^2)}\,\mathrm dA}.
$$

柱面弯曲时 $\zeta_{yy}=\zeta_{xy}=0$。有限板的边界条件若也使曲率乘积项的面积积分为零，就得到同一个系数。一般有限板若未指定边界和模态，需保留这个能量比。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. According to (11.4), we have for any volume element in the plate

$$
u _ {i t} = - \frac {1 - 2 \sigma_ {\mathrm{ad}}}{1 - \sigma_ {\mathrm{ad}}} z \frac {\partial^ {2} \zeta}{\partial x ^ {2}}
$$

for bending in the $xz$ -plane. The energy dissipation is found from formulae (35.1) and (5.2) and the mean total energy is twice the expression (11.6). The damping coefficient is

$$
\beta = \frac {2 \kappa T \alpha^ {2} E _ {\mathrm{ad}}}{3 C _ {p} ^ {2} h ^ {2}} \cdot \frac {1 + \sigma_ {\mathrm{ad}}}{1 - \sigma_ {\mathrm{ad}}} = \frac {2 \kappa T \alpha^ {2} \rho}{3 C _ {p} ^ {2} h ^ {2}} \cdot \frac {(3 c _ {l} ^ {2} - 4 c _ {t} ^ {2}) ^ {2} c _ {t} ^ {2}}{(c _ {l} ^ {2} - c _ {t} ^ {2}) c _ {l} ^ {2}}.
$$

---

## 题面

> [中文第 6 卷 · §78 · 第 2 题 · 原书 PDF 第 355 页 · TeX](../../../../ConvertedLatex%28CN%29/06Fluid%20Mechanics/chapters/ch08-ex-s78-problems.tex) / [英文第 6 卷 · §78 · 第 2 题 · 原书 PDF 第 311 页 · TeX](../../../../ConvertedLatex%28EN%29/06Fluid%20Mechanics/chapters/ch08-ex-s78-problems.tex)

求液滴对声波的散射截面，计及液体的压缩性和入射波引起的液滴运动。沿用小尺度散射近似，将入射波在液滴附近视为平面波，把液滴视为半径为 $R$ 的小球，取长波极限的首项。

## 解答

### 解题思路

液滴的体积会随声压变化，所以单极强度取决于液滴与同体积气体的压缩量之差。液滴的平动则改变球面与入射气流的相对速度，需要用压力合力和液滴的惯性联立求解。

### 压缩性决定单极项

设外部气体的平衡密度和声速为 $\rho,c$，液滴的相应量为 $\rho_0,c_0$，液滴平衡体积为 $V_0=4\pi R^3/3$。记入射方向为 $\boldsymbol e$，液滴中心处的入射速度为 $\boldsymbol v=v(t)\boldsymbol e$，入射声压为 $p_{\mathrm{in}}=\rho c v$。采用液滴内部压强近似均匀的绝热响应，忽略界面张力对体积响应的修正。

定质量的液滴满足 $\delta V/V_0=-\delta\rho_0/\rho_0$。由绝热关系 $\delta\rho_0=p_{\mathrm{in}}/c_0^2$，液滴的体积变化为

$$
\delta V=-\frac{V_0p_{\mathrm{in}}}{\rho_0c_0^2}.
$$

散射单极的体积流率是液滴的实际体积变化率减去同体积气体原本的变化率，故

$$
Q=\frac{\mathrm d}{\mathrm dt}
\left(-\frac{V_0p_{\mathrm{in}}}{\rho_0c_0^2}
+\frac{V_0p_{\mathrm{in}}}{\rho c^2}\right)
=\frac{V_0}{c}
\left(1-\frac{\rho c^2}{\rho_0c_0^2}\right)\dot v.
$$

### 液滴平动决定偶极项

设液滴的平动速度为 $\boldsymbol u$。球面上法向速度连续，因而外部偶极势 $-\boldsymbol A\cdot\boldsymbol n/r^2$ 的系数满足

$$
\boldsymbol v\cdot\boldsymbol n
+\frac{2\boldsymbol A\cdot\boldsymbol n}{R^3}
=\boldsymbol u\cdot\boldsymbol n,
\qquad
\boldsymbol A=\frac{R^3}{2}(\boldsymbol u-\boldsymbol v).
$$

球面上与平动有关的速度势为 $(R\boldsymbol v-\boldsymbol A/R^2)\cdot\boldsymbol n$。用 $p=-\rho\,\partial_t\phi$ 计算压力合力，并用 $\int n_i n_j\,\mathrm d\Omega=(4\pi/3)\delta_{ij}$，得到

$$
\boldsymbol F=-\int p\boldsymbol n\,\mathrm dS
=\rho V_0\left(\dot{\boldsymbol v}
-\frac{\dot{\boldsymbol A}}{R^3}\right).
$$

代入 $\rho_0V_0\dot{\boldsymbol u}=\boldsymbol F$，有

$$
\left(\rho_0+\frac{\rho}{2}\right)\dot{\boldsymbol u}
=\frac{3\rho}{2}\dot{\boldsymbol v}.
$$

取随入射波振荡的速度分量，便得

$$
\boldsymbol u=\frac{3\rho}{2\rho_0+\rho}\boldsymbol v,
\qquad
\boldsymbol A=R^3\frac{\rho-\rho_0}{2\rho_0+\rho}\boldsymbol v.
$$

### 微分截面与总截面

用远场声压 $p_{\mathrm{sc}}=(\rho/r)[\dot Q/(4\pi)+\boldsymbol n\cdot\ddot{\boldsymbol A}/c]$，其中各源量在延迟时刻取值。设入射角频率为 $\omega$，散射角为 $\theta$，由 $\ddot v=-\omega^2v$ 得

$$
\boxed{
\mathrm d\sigma
=\frac{\omega^4R^6}{9c^4}
\left[
1-\frac{\rho c^2}{\rho_0c_0^2}
-3\frac{\rho_0-\rho}{2\rho_0+\rho}\cos\theta
\right]^2\mathrm d\Omega.
}
$$

单极与偶极的交叉项正比于 $\cos\theta$，对全立体角积分为零。于是

$$
\boxed{
\sigma=\frac{4\pi\omega^4R^6}{9c^4}
\left[
\left(1-\frac{\rho c^2}{\rho_0c_0^2}\right)^2
+\frac{3(\rho_0-\rho)^2}{(2\rho_0+\rho)^2}
\right].
}
$$

当液滴与气体的密度和声速分别相等时，两项同时消失。在重而近乎不可压缩的极限，$\rho_0/\rho\to\infty$ 且 $\rho c^2/(\rho_0c_0^2)\to 0$，结果回到固定刚球的截面。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. When the pressure of the gas surrounding the drop changes adiabatically by $p'$ , the volume of the drop is reduced by $(V_0 / \rho_0)(\partial \rho_0 / \partial p)$ , $p' = V_0 c \rho t / \rho_0 c_0^2$ , where $\rho_0$ is the density of the drop, $c_0$ the velocity of sound in the fluid, and $\rho$ the density of the gas. In the expressions (78.2) and (78.3), we must now replace $V_0 b / c$ by the difference $V_0 (b / c - \mathrm{Bcp} / c_0^2 \rho_0)$ . Moreover, in the expression for A we must replace $-\mathbf{v}$ by the difference $\mathbf{u} - \mathbf{v}$ , where $\mathbf{u}$ is the velocity acquired by the drop as a result of the action of the incident wave. For a sphere we have, using the results of §11, Problem 1, $\mathbf{A} = R^3 \mathbf{v}(\rho - \rho_0) / (2\rho_0 + \rho)$ . Substituting these expressions, we have the cross-section

$$
\mathrm{d} \sigma = \frac {\omega^ {4} R ^ {6}}{9 c ^ {4}} \left\{\left(1 - \frac {c ^ {2} \rho}{c _ {0} {} ^ {2} \rho_ {0}}\right) - 3 \cos \theta \frac {\rho_ {0} - \rho}{2 \rho_ {0} + \rho} \right\} ^ {2} \mathrm{d} o.
$$

The total cross-section is

$$
\sigma = \frac {4 \pi \omega^ {4} R ^ {6}}{9 c ^ {4}} \left\{\left(1 - \frac {c ^ {2} \rho}{c _ {0} {} ^ {2} \rho_ {0}}\right) ^ {2} + \frac {3 (\rho_ {0} - \rho) ^ {2}}{(2 \rho_ {0} + \rho) ^ {2}} \right\}.
$$

---

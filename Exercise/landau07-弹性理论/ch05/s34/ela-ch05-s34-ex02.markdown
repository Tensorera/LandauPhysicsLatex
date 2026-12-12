## 题面

> [中文第 7 卷 · §34 · 第 2 题 · 原书 PDF 第 172 页 · TeX](../../../../ConvertedLatex%28CN%29/07Theory%20of%20Elasticity/chapters/ch05-ex-s34-problems.tex) / [英文第 7 卷 · §35 · 第 2 题 · 原书 PDF 第 169 页 · TeX](../../../../ConvertedLatex%28EN%29/07Theory%20of%20Elasticity/chapters/ch05-ex-s35-problems.tex)

对板的纵向固有振动求阻尼系数。阻尼系数与上一题采用同一定义，即振幅按 $e^{-\beta t}$ 衰减。

## 解答

### 解题思路

先由板面无正应力求出厚度方向的应变，它决定体积应变和偏应变各占多少。把这些量代入黏性耗散式，并用面内应力的迹求绝热温度扰动，即可计算阻尼。

### 板内纵波的应变与有效模量

取均匀各向同性薄板，板面为 $xy$ 平面，厚度沿 $z$ 轴。考察沿 $x$ 传播、偏振也沿 $x$ 的长波模态。记 $e=\partial_x u_x$，且这支波与 $y$ 无关，所以 $\varepsilon_{yy}=0$。薄板自由表面要求最低阶有 $\sigma_{zz}=0$。用绝热拉梅系数 $\lambda_{\mathrm{ad}},\mu_{\mathrm{ad}}$，得

$$
0=\lambda_{\mathrm{ad}}(e+\varepsilon_{zz})+2\mu_{\mathrm{ad}}\varepsilon_{zz},
\qquad
\varepsilon_{zz}=q e,\qquad
q=-\frac{\nu_{\mathrm{ad}}}{1-\nu_{\mathrm{ad}}},
$$

其中 $\nu_{\mathrm{ad}}$ 为绝热泊松比。其余应变分量在所取近似下为零。将 $\varepsilon_{zz}$ 代回面内本构关系，

$$
\sigma_{xx}=Me,\qquad
\sigma_{yy}=\nu_{\mathrm{ad}}Me,\qquad
M=\frac{E_{\mathrm{ad}}}{1-\nu_{\mathrm{ad}}^2}.
$$

这里 $E_{\mathrm{ad}}$ 为绝热杨氏模量。板内纵波速度满足 $v^2=M/\rho$，其中 $\rho$ 为质量密度。角频率为 $\omega$ 的驻波有 $k=\omega/v$，周期平均机械能为 $\overline{\mathcal E}=M\int\overline{e^2}\,\mathrm dV$。

### 纵向振动的三项损耗

令 $\eta,\zeta$ 分别为剪切黏度和体积黏度。由 $\varepsilon_{kk}=(1+q)e$ 和 $\varepsilon_{ij}\varepsilon_{ij}=(1+q^2)e^2$，黏性平均损失功率密度为

$$
\overline{P}_{\mathrm{vis}}=\omega^2
\left[
2\eta\left(1+q^2-\frac{(1+q)^2}{3}\right)+\zeta(1+q)^2
\right]\overline{e^2}.
$$

记 $\varkappa$ 为热导率，$T$ 为平衡温度，$\alpha$ 为体膨胀系数，$C_p$ 为单位体积定压热容。弱耗散时用绝热关系求温度场。由于应力迹为 $(1+\nu_{\mathrm{ad}})Me$，有

$$
\delta T=-\frac{T\alpha}{3C_p}(1+\nu_{\mathrm{ad}})Me.
$$

对驻波用 $\int\overline{(\partial_x e)^2}\,\mathrm dV=k^2\int\overline{e^2}\,\mathrm dV$，热传导的体内损失功率为

$$
\int\frac{\varkappa}{T}\overline{|\nabla\delta T|^2}\,\mathrm dV
=\frac{\varkappa T\alpha^2(1+\nu_{\mathrm{ad}})^2 M^2 k^2}{9C_p^2}
\int\overline{e^2}\,\mathrm dV.
$$

令 $c_l,c_t$ 分别为无限介质中的绝热纵波和横波速度。用各向同性的声速关系，有

$$
q=-\frac{c_l^2-2c_t^2}{c_l^2},\qquad
1+q=\frac{2c_t^2}{c_l^2},\qquad
v^2=\frac{4c_t^2(c_l^2-c_t^2)}{c_l^2}.
$$

将黏性与热传导的总损失功率除以 $2\overline{\mathcal E}$，再代入上述关系，得到

$$
\boxed{
\beta=\frac{\omega^2}{2\rho}\left[
\frac{\eta}{3}
\frac{3c_l^4+4c_t^4-6c_l^2c_t^2}{c_t^2 c_l^2(c_l^2-c_t^2)}
+\frac{\zeta c_t^2}{c_l^2(c_l^2-c_t^2)}
+\frac{\varkappa T\alpha^2\rho^2(1+\nu_{\mathrm{ad}})^2}{9C_p^2}
\right].
}
$$

英文材料在纵波结果中把 $c_l$ 和 $c_t$ 混写。剪切黏度项的分子可写为 $3(c_l^2-c_t^2)^2+c_t^4$，与偏应变耗散的非负性一致。

### 板内横向振动与杆的扭转振动

对于沿 $x$ 传播、位移沿板内 $y$ 方向的横波，只有 $\varepsilon_{xy}=\varepsilon_{yx}=\partial_x u_y/2$。应变迹为零，由各向同性本构关系应力迹也为零，因此没有体积黏性损失和由绝热温度扰动引起的热传导损失。令 $\gamma=\partial_x u_y$，平均剪切黏性损失功率为 $\eta\omega^2\int\overline{\gamma^2}\,\mathrm dV$，平均机械能为 $\mu_{\mathrm{ad}}\int\overline{\gamma^2}\,\mathrm dV$，故

$$
\boxed{\beta=\frac{\eta\omega^2}{2\mu_{\mathrm{ad}}}
=\frac{\eta\omega^2}{2\rho c_t^2}.}
$$

细杆的线性扭转模态也只有剪切应变。各剪切分量在黏性损耗与弹性能中以相同的空间权重出现，因此扭转振动具有同样的阻尼系数。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. For waves whose direction of oscillation is parallel to that of their propagation (the x-axis, say) the non-zero components of the strain tensor are

$$
u _ {x x} = \partial u _ {x} / \partial x, \quad u _ {z z} = - [ \sigma_ {\mathrm{ad}} / (1 - \sigma_ {\mathrm{ad}}) ] \partial u _ {x} / \partial x;
$$

see (13.1). The velocity of propagation of these waves is $\sqrt{[E_{\mathrm{ad}}/\rho(1-\sigma_{\mathrm{ad}}^{2})]}$ . A calculation gives

$$
\beta = \frac {\omega^ {2}}{2 \rho} \left\{\frac {\eta}{3} \frac {3 c _ {t} ^ {4} + 4 c _ {t} ^ {4} - 6 c _ {t} ^ {2} c _ {t} ^ {2}}{c _ {t} ^ {2} c _ {t} ^ {2} (c _ {t} ^ {2} - c _ {t} ^ {2})} + \frac {\zeta c _ {t} ^ {2}}{c _ {t} ^ {2} (c _ {t} ^ {2} - c _ {t} ^ {2})} + \frac {\kappa T \alpha^ {2} \rho^ {2} (1 + \sigma_ {\mathrm{ad}}) ^ {2}}{9 C _ {p} ^ {2}} \right\}.
$$

For waves whose direction of oscillation is perpendicular to the direction of propagation, $u_{ii} = 0$ , and the damping is caused only by the viscosity $\eta$ . In this case the damping coefficient is $\beta = \eta \omega^{2}/2 \rho c_{t}^{2}$ . This applies also to the damping of torsional vibrations of rods.

---

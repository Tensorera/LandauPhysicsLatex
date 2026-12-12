## 题面

> [中文第 7 卷 · §34 · 第 1 题 · 原书 PDF 第 172 页 · TeX](../../../../ConvertedLatex%28CN%29/07Theory%20of%20Elasticity/chapters/ch05-ex-s34-problems.tex) / [英文第 7 卷 · §35 · 第 1 题 · 原书 PDF 第 169 页 · TeX](../../../../ConvertedLatex%28EN%29/07Theory%20of%20Elasticity/chapters/ch05-ex-s35-problems.tex)

求杆的纵向固有振动的阻尼系数。

## 解答

### 解题思路

纵向振动使细杆的每一小段发生单轴拉伸或压缩，泊松收缩同时决定偏应变和体积应变。求出两种黏性耗散以及温度梯度引起的热传导耗散，再用周期平均的能量损失率除以振动能量的两倍。

### 纵向模态与机械能

取均匀各向同性细杆，轴向为 $z$，侧面自由。采用波长远大于横向尺寸的细杆近似，并在弱耗散条件下用无耗散的绝热模态计算平均损耗。令 $\rho$ 为质量密度，$E_{\mathrm{ad}}$ 和 $\nu_{\mathrm{ad}}$ 为绝热杨氏模量和泊松比。定义轴向应变 $e=\partial_z u_z$，则在细杆近似的最低阶，

$$
\varepsilon_{zz}=e,\qquad
\varepsilon_{xx}=\varepsilon_{yy}=-\nu_{\mathrm{ad}}e,\qquad
\varepsilon_{kk}=(1-2\nu_{\mathrm{ad}})e.
$$

写驻波为 $u_z=u_0\cos(kz)\cos(\omega t)$，其中 $v^2=E_{\mathrm{ad}}/\rho$，$k=\omega/v$。对一个固有模态，平均动能与平均弹性能相等，故周期平均总机械能为

$$
\overline{\mathcal E}=E_{\mathrm{ad}}\int\overline{e^2}\,\mathrm dV.
$$

振幅按 $e^{-\beta t}$ 衰减时，能量按 $e^{-2\beta t}$ 衰减，因此 $\beta=|\overline{\dot{\mathcal E}}_{\mathrm{mech}}|/(2\overline{\mathcal E})$。英文材料的阻尼定义漏了时间导数的圆点。

### 黏性与热传导耗散

记剪切黏度为 $\eta$，体积黏度为 $\zeta$，偏应变为 $\varepsilon'_{ij}=\varepsilon_{ij}-\delta_{ij}\varepsilon_{kk}/3$。单位体积的黏性损失功率为 $2\eta\dot\varepsilon'_{ij}\dot\varepsilon'_{ij}+\zeta(\dot\varepsilon_{kk})^2$。三个偏应变率分别为 $2(1+\nu_{\mathrm{ad}})\dot e/3$ 和两个 $-(1+\nu_{\mathrm{ad}})\dot e/3$，于是

$$
\overline{P}_{\mathrm{vis}}
=\omega^2\left[\frac{4\eta}{3}(1+\nu_{\mathrm{ad}})^2
+\zeta(1-2\nu_{\mathrm{ad}})^2\right]\overline{e^2}.
$$

令 $T$ 为平衡温度，$\varkappa$ 为热导率，$\alpha$ 为体膨胀系数，$C_p$ 为单位体积的定压热容。热弹性的熵变关系为

$$
\delta s_V=\frac{C_p}{T}\delta T+\frac{\alpha}{3}\delta\sigma_{kk}.
$$

绝热近似下 $\delta s_V=0$。杆的侧面自由，只有轴向正应力，因此 $\delta\sigma_{kk}=E_{\mathrm{ad}}e$，$\delta T=-T\alpha E_{\mathrm{ad}}e/(3C_p)$。按无耗散模态计算体内热传导损失，忽略额外的边界换热。在所取驻波中，空间积分满足 $\int\overline{(\partial_z e)^2}\,\mathrm dV=k^2\int\overline{e^2}\,\mathrm dV$，故

$$
\int\frac{\varkappa}{T}\overline{|\nabla\delta T|^2}\,\mathrm dV
=\frac{\varkappa T\alpha^2 E_{\mathrm{ad}}^2 k^2}{9C_p^2}
\int\overline{e^2}\,\mathrm dV.
$$

把两种损失功率代入阻尼定义，得到

$$
\beta=\frac{\omega^2}{2\rho}
\left[
\frac{\frac{4\eta}{3}(1+\nu_{\mathrm{ad}})^2+\zeta(1-2\nu_{\mathrm{ad}})^2}{v^2}
+\frac{\varkappa T\rho^2\alpha^2}{9C_p^2}
\right].
$$

### 用体波声速表示

令 $c_l,c_t$ 分别为无限介质中的绝热纵波和横波速度。由 $c_t^2=\mu_{\mathrm{ad}}/\rho$、$c_l^2=(\lambda_{\mathrm{ad}}+2\mu_{\mathrm{ad}})/\rho$ 和各向同性本构关系，

$$
\nu_{\mathrm{ad}}=\frac{c_l^2-2c_t^2}{2(c_l^2-c_t^2)},
\qquad
v^2=\frac{c_t^2(3c_l^2-4c_t^2)}{c_l^2-c_t^2}.
$$

代入上式得

$$
\boxed{
\beta=\frac{\omega^2}{2\rho}\left[
\frac{\eta}{3}
\frac{3c_l^2-4c_t^2}{(c_l^2-c_t^2)c_t^2}
+\frac{\zeta c_t^2}{(c_l^2-c_t^2)(3c_l^2-4c_t^2)}
+\frac{\varkappa T\rho^2\alpha^2}{9C_p^2}
\right].
}
$$

英文材料把若干 $c_l$ 误写成了 $c_t$，产生了零分母。上式中的 $c_l^2-c_t^2$ 与 $3c_l^2-4c_t^2$ 对稳定的各向同性固体均为正。若用单位质量定压热容 $c_p=C_p/\rho$，括号内的热传导项写成 $\varkappa T\alpha^2/(9c_p^2)$。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. The damping coefficient for the vibrations is defined as $\beta = |\overline{E}_{\mathrm{mech}}| / 2\overline{E}$ ; the amplitude of the vibrations diminishes with time as $e^{-\beta t}$ .

In a longitudinal wave, any short section of the rod is subject to simple extension or compression; the components of the strain tensor are $u_{zz} = \partial u_z / \partial z$ , $u_{xx} = u_{yy} = -\sigma_{ad} \partial u_z / \partial z$ . We put $u_z = u_0 \cos kz \cos \omega t$ , where $k = \omega / \sqrt{(E_{ad} / \rho)}$ . Calculations similar to those given above lead to the following expression for the damping coefficient:

$$
\beta = \frac {\omega^ {2}}{2 \rho} \left\{\frac {\eta}{3} \frac {3 c _ {t} ^ {2} - 4 c _ {t} ^ {2}}{(c _ {t} ^ {2} - c _ {t} ^ {2}) c _ {t} ^ {2}} + \frac {\zeta c _ {t} ^ {2}}{(c _ {t} ^ {2} - c _ {t} ^ {2}) (3 c _ {t} ^ {2} - 4 c _ {t} ^ {2})} + \frac {\kappa T \alpha^ {2} \rho^ {2}}{9 C _ {p} ^ {2}} \right\}.
$$

Here we have written $E_{ad}$ and $\sigma_{ad}$ in terms of the velocities $c_{t}, c_{t}$ by means of formulae (22.4).

---

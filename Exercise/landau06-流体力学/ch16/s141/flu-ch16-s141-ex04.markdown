## 题面

> [中文第 6 卷 · §141 · 第 4 题 · 原书 PDF 第 609 页 · TeX](../../../../ConvertedLatex%28CN%29/06Fluid%20Mechanics/chapters/ch16-ex-s141-problems.tex) / [英文第 6 卷 · §141 · 第 4 题 · 原书 PDF 第 543 页 · TeX](../../../../ConvertedLatex%28EN%29/06Fluid%20Mechanics/chapters/ch16-ex-s141-problems.tex)

求氦 II 中第一声和第二声的吸收系数。

## 解答

### 解题思路

弱耗散时，可把无耗散声波的速度场和温度场代入两流体的耗散率。用每单位体积的平均能量损失除以声强，就得到强度的衰减率，取其一半便是振幅的吸收系数。

### 耗散率与吸收系数的定义

以 $\gamma_i$ 表示第 $i$ 种声波的振幅吸收系数，令振幅随距离按 $\exp(-\gamma_i x)$ 衰减。若 $\overline D$ 为单位体积、单位时间内的平均能量耗散，$I$ 为平均声强，则

$$
-\frac{\mathrm d I}{\mathrm dx}=\overline D,\qquad
2\gamma I=\overline D.
$$

设 $\eta$ 为正常分量的剪切黏度，$\zeta_1,\zeta_2,\zeta_3$ 为两流体的体黏性系数，$\varkappa$ 为热导率。对沿 $x$ 传播的纵波，定义 $B=\partial_x v_{\mathrm n}$ 及 $C=\partial_x[\rho_{\mathrm s}(v_{\mathrm s}-v_{\mathrm n})]$。两流体耗散式 (140.10) 化为

$$
D=\left(\frac43\eta+\zeta_2\right)B^2
+2\zeta_1 BC+\zeta_3 C^2
+\frac{\varkappa}{T}(\partial_xT')^2.
$$

$\eta$ 项的 $4/3$ 来自纵向流动的无迹应变率。弱耗散下可在右侧使用实波数 $k_i=\omega/u_i$ 的无耗散波，忽略所有热膨胀项。于是任何同频行波量 $X$ 都满足 $\overline{(\partial_x X)^2}=k_i^2\overline{X^2}$。

### 第一声的吸收

忽略热膨胀时，第一声中 $v_{\mathrm s}=v_{\mathrm n}=v$，且 $T'=0$，故只有 $B^2$ 项贡献。第一声的平均能量密度为 $\rho\overline{v^2}$，包含等量的动能和压缩势能，所以

$$
\overline D_1=\left(\frac43\eta+\zeta_2\right)
\frac{\omega^2}{u_1^2}\overline{v^2},
\qquad I_1=\rho u_1\overline{v^2}.
$$

从而

$$
\boxed{\gamma_1=\frac{\omega^2}{2\rho u_1^3}
\left(\frac43\eta+\zeta_2\right)}.
$$

### 第二声的吸收

忽略热膨胀时，第二声没有总质量流，满足 $\rho_{\mathrm s}v_{\mathrm s}+\rho_{\mathrm n}v_{\mathrm n}=0$。因而 $\rho_{\mathrm s}(v_{\mathrm s}-v_{\mathrm n})=-\rho v_{\mathrm n}$，即 $C=-\rho B$。此时 $p'=0$，超流方程给出 $u_2v_{\mathrm s}=-sT'$，所以

$$
T'=\frac{\rho_{\mathrm n}u_2}{\rho_{\mathrm s}s}v_{\mathrm n}.
$$

将以上关系代入耗散式，再利用 $u_2^2=(\rho_{\mathrm s}/\rho_{\mathrm n})Ts^2/c$，其中 $c$ 是单位质量定压比热，得到

$$
\overline D_2=\frac{\omega^2}{u_2^2}\overline{v_{\mathrm n}^2}
\left(\frac43\eta+\zeta_2-2\rho\zeta_1+\rho^2\zeta_3
+\frac{\rho_{\mathrm n}\varkappa}{\rho_{\mathrm s}c}\right).
$$

第二声的平均能量密度为 $\rho_{\mathrm s}\overline{v_{\mathrm s}^2}+\rho_{\mathrm n}\overline{v_{\mathrm n}^2}=(\rho\rho_{\mathrm n}/\rho_{\mathrm s})\overline{v_{\mathrm n}^2}$。将它乘以 $u_2$ 得 $I_2$，所以

$$
\boxed{
\gamma_2=\frac{\omega^2\rho_{\mathrm s}}{2\rho\rho_{\mathrm n}u_2^3}
\left(
\frac43\eta+\zeta_2+\rho^2\zeta_3-2\rho\zeta_1
+\frac{\rho_{\mathrm n}\varkappa}{\rho_{\mathrm s}c}
\right)
}.
$$

交叉项的负号来自反向流动时的 $C=-\rho B$。体黏性二次型非负，因而物理允许的输运系数仍给出非负的总吸收。若按强度的指数衰减定义吸收系数，则相应系数为 $2\gamma_i$。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. The calculation is similar to that in §79 for sound in ordinary fluids; instead of (79.1), we use (140.10). Neglecting all terms which involve the thermal-expansion coefficient $\beta$ (in (141.10), (141.11) and elsewhere), we find the absorption coefficients

$$
\gamma_ {1} = \frac {\omega^ {2}}{2 \rho u _ {1} ^ {3}} (\frac {4}{3} \eta + \zeta_ {2}),
$$

$$
\gamma_ {2} = \frac {\omega^ {2} \rho_ {s}}{2 \rho \rho_ {n} u _ {2} ^ {3}} (\frac {4}{3} \eta + \zeta_ {2} + \rho^ {2} \zeta_ {3} - 2 \rho \zeta_ {1} + \rho_ {n} \kappa / \rho_ {s} c).
$$

---

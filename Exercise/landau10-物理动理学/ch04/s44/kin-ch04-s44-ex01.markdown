## 题面

> [中文第 10 卷 · §44 · 第 1 题 · 原书 PDF 第 179 页 · TeX](../../../../ConvertedLatex%28CN%29/10Physical%20Kinetics/chapters/ch04-ex-s44-problems.tex) / [英文第 10 卷 · §44 · 第 1 题 · 原书 PDF 第 189 页 · TeX](../../../../ConvertedLatex%28EN%29/10Physical%20Kinetics/chapters/ch04-ex-s44-problems.tex)

在 §44 的洛伦兹等离体模型中，求电子等离体波阻尼中由碰撞造成的部分。

## 解答

### 解题思路

长波电子等离体振荡的电流由电子分布的一阶角谐波携带。先求电子–离子散射对这一谐波的弛豫率，再将所得电容率虚部代入弱阻尼色散方程。

### 计算碰撞引起的电容率虚部

采用高斯单位制和时间因子 $e^{-i\omega t}$。设电子质量为 $m$，电子与离子数密度分别为 $N_{\mathrm e}$ 和 $N_{\mathrm i}$，离子电荷为 $ze$，故 $zN_{\mathrm i}=N_{\mathrm e}$。电子平衡分布为温度 $T_{\mathrm e}$ 的麦克斯韦分布，温度以能量为单位。在洛伦兹模型中，重离子使电子改变运动方向，电子的速率在单次散射中保持不变。

设 $v$ 为电子速率，$\chi$ 为散射角。一阶角谐波的弛豫率为 $\nu_1(v)=N_{\mathrm i}v\sigma_{\mathrm t}(v)$，其中输运截面以 $1-\cos\chi$ 为权重。在产生库仑对数 $L$ 的小角区，冲量参数 $b$ 与散射角满足 $\chi\simeq2ze^2/(mv^2b)$。用 $d\sigma=2\pi b\,db$ 和 $1-\cos\chi\simeq\chi^2/2$ 积分，得到

$$
\sigma_{\mathrm t}(v)=\frac{4\pi z^2e^4}{m^2v^4}L,
\qquad
\nu_1(v)=\frac{4\pi ze^4N_{\mathrm e}L}{m^2v^3}.
$$

在长波极限，线性动理方程中电场驱动的一阶角谐波带有因子 $(\nu_1-i\omega)^{-1}$。取电流矩，利用各向同性平均 $\langle v_x^2 g(v)\rangle_{\mathrm e}=\langle v^2g(v)\rangle_{\mathrm e}/3$，得到电导率

$$
\sigma(\omega)
=\frac{e^2N_{\mathrm e}}{3T_{\mathrm e}}
\left\langle\frac{v^2}{\nu_1(v)-i\omega}\right\rangle_{\mathrm e}.
$$

对碰撞保留一阶修正，并用 $\varepsilon=1+4\pi i\sigma/\omega$，得到所需的长波电容率

$$
\varepsilon(\omega)\simeq
1-\frac{\Omega_{\mathrm e}^2}{\omega^2}
+i\frac{\Omega_{\mathrm e}^2}{\omega^3}\nu_{\mathrm{eff}},
\qquad
\nu_{\mathrm{eff}}=\frac{m}{3T_{\mathrm e}}
\left\langle v^2\nu_1(v)\right\rangle_{\mathrm e},
\qquad
\Omega_{\mathrm e}^2=\frac{4\pi e^2N_{\mathrm e}}{m}.
$$

麦克斯韦分布给出 $\langle v^{-1}\rangle_{\mathrm e}=\sqrt{2m/(\pi T_{\mathrm e})}$。定义本节的碰撞频率参数 $\nu_{\mathrm{ei}}=4\pi ze^4N_{\mathrm e}L/(m^{1/2}T_{\mathrm e}^{3/2})$，代入得 $\nu_{\mathrm{eff}}=2\nu_{\mathrm{ei}}/(3\sqrt{2\pi})$。若同时存在小的朗道阻尼，两者的电容率虚部在一阶近似下相加。

### 从色散方程求阻尼率

以 $\omega=\Omega_{\mathrm e}-i\gamma$ 表示仅计碰撞时的长波频率。展开实部对应的色散项，

$$
1-\frac{\Omega_{\mathrm e}^2}{(\Omega_{\mathrm e}-i\gamma)^2}
\simeq-\frac{2i\gamma}{\Omega_{\mathrm e}}.
$$

碰撞项在同一精度下为 $i\nu_{\mathrm{eff}}/\Omega_{\mathrm e}$。令电容率为零，得到振幅的碰撞衰减率

$$
\gamma=\frac{\nu_{\mathrm{eff}}}{2}
=\frac{\nu_{\mathrm{ei}}}{3\sqrt{2\pi}}
=\frac{2\sqrt{2\pi}}{3}
\frac{ze^4LN_{\mathrm e}}{m^{1/2}T_{\mathrm e}^{3/2}}.
$$

在约定的时间因子下，$\gamma>0$ 对应振幅按 $e^{-\gamma t}$ 衰减。由等离体频率的定义，

$$
\frac{\gamma}{\Omega_{\mathrm e}}
=\frac{\sqrt{2}\,zL}{3}
\left(\frac{e^2N_{\mathrm e}^{1/3}}{T_{\mathrm e}}\right)^{3/2}\ll1.
$$

在固定 $z$ 的稀薄弱耦合极限，括号中的耦合参数很小，库仑对数只作对数增长，因而弱阻尼展开自洽。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. If the imaginary part of the permittivity is small, the contributions to it from Landau damping and from collisions are additive. Then $\epsilon$ is given by (44.9), and equating it to zero gives $\omega = \Omega_{\epsilon} - i\gamma$ , where the damping ratio is

$$
\gamma = \frac {\nu_ {e}}{3 \sqrt {(2 \pi)}} = \frac {2 \sqrt {(2 \pi)}}{3} \frac {z e ^ {4} L N _ {e}}{m ^ {1 / 2} T _ {e} ^ {3 / 2}}.
$$

$^{1}$ In classical statistical physics, the chemical potential contains a term of the form $\zeta T$ with an indefinite constant $\zeta$ (corresponding to the indefinite additive constant in the entropy). This in turn gives an indefinite constant Ue in $\alpha$ . The indefiniteness does not, however, influence any observable effects, since such terms ( $\zeta J_{e}$ )VT cancel on the two sides of (44.12). If $f_{0}$ is written in the form (44.15), this fixes the choice of the constant $\zeta$ ; $\mu = T \log [N_{d}(2\pi mT)^{N}]$ .

<!-- Source PDF p. 190 -->

The ratio

$$
\gamma / \Omega_ {e} = (\sqrt {2 z L / 3}) (e ^ {2} N _ {e} ^ {1 0} / T _ {e}) ^ {1 0} \ll 1
$$

by virtue of the condition for the plasma to be rarefied, and this justifies the use of (44.9).

---

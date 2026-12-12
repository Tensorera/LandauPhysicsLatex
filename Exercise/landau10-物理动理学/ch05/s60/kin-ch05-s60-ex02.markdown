## 题面

> [中文第 10 卷 · §60 · 第 2 题 · 原书 PDF 第 259 页 · TeX](../../../../ConvertedLatex%28CN%29/10Physical%20Kinetics/chapters/ch05-ex-s60-problems.tex) / [英文第 10 卷 · §60 · 第 2 题 · 原书 PDF 第 273 页 · TeX](../../../../ConvertedLatex%28EN%29/10Physical%20Kinetics/chapters/ch05-ex-s60-problems.tex)

在漂移近似下，确定电子与中性原子碰撞所产生的横向扩散系数 $D_\perp$。

## 解答

### 解题思路

电子与中性原子的相互作用是短程的。碰撞改变电子的横向速度，也就使它的回旋中心发生一次跳跃。把跳跃的平方乘以碰撞率并进行角平均，便能用输运截面写出扩散系数。

### 从回旋中心跳跃求扩散系数

记原子数密度为 $N_a$，电子回旋频率的大小为 $\omega_{Be}$。把原子视为重散射体，忽略其热运动和反冲，电子散射前后的速率均为 $v$。短程碰撞只对应范围Ⅰ，其相互作用尺度为原子大小。电子速度由 $\boldsymbol v$ 变为 $\boldsymbol v'$ 时，

$$
|\Delta\boldsymbol R_\perp|^2
=\frac{|(\boldsymbol v'-\boldsymbol v)_\perp|^2}{\omega_{Be}^2}.
$$

设 $\chi$ 为散射角，则 $|\boldsymbol v'-\boldsymbol v|^2=2v^2(1-\cos\chi)$。在固定 $v$ 和 $\chi$ 时，对各向同性的电子入射方向及散射方位角平均，速度改变量平方的 $2/3$ 落在垂直于磁场的二维平面内。因此

$$
\big\langle |(\boldsymbol v'-\boldsymbol v)_\perp|^2\big\rangle_{\rm ang}
=\frac{4}{3}v^2(1-\cos\chi).
$$

按通常的定义取输运截面 $\sigma_t(v)=\int(1-\cos\chi)\,d\sigma$。用 $N_av\,d\sigma$ 计入散射率，再除以二维扩散的因子 $4$，得到

$$
\boxed{
D_\perp=\frac{N_a}{3\omega_{Be}^2}\,
\overline{v^3\sigma_t(v)}.
}
$$

角度为一量级的散射也可以纳入这个计算。扩散近似要求的是一次跳跃 $\Delta R_\perp\sim v/\omega_{Be}$ 远小于密度变化的特征长度，因此可以对回旋中心的位置作小步长展开。

### 输运截面与速率无关时

若 $\sigma_t$ 为常数，对温度为 $T$ 的三维电子麦克斯韦分布求平均，令 $x=mv^2/(2T)$，则

$$
\overline{v^3}
=\frac{2}{\sqrt\pi}\left(\frac{2T}{m}\right)^{3/2}
\int_0^\infty x^2e^{-x}\,dx
=\frac{4}{\sqrt\pi}\left(\frac{2T}{m}\right)^{3/2}.
$$

由此

$$
\boxed{
D_\perp=\frac{4}{3\sqrt\pi}
\left(\frac{2T}{m}\right)^{3/2}
\frac{N_a\sigma_t}{\omega_{Be}^2}.
}
$$

给出的材料把一般式中的系数写为 $1/2$，把恒定截面结果中的系数写为 $2/(3\sqrt\pi)$。采用上述输运截面定义时，前者应由横向投影和二维扩散关系给出 $1/3$，后者应由麦克斯韦三阶速率矩给出 $4/(3\sqrt\pi)$。结果也具有预期量纲，即碰撞频率乘以回旋半径的平方。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. Because the electron-atom interaction is short-range, there is only range 1, in which $a$ is to be taken as the size of the atom. Formula (60.26) also remains valid, but we must now substitute in it the cross-section for electron scattering by a neutral atom. After integration over angles, $D$ is expressed in terms of the transport cross-section $a_{1}$ for this scattering:

$$
D _ {1} = \frac {1}{4} N _ {n} \overline {{((\Delta R _ {1}) ^ {2})}} = (N _ {n} / 2 \omega_ {\mathrm{Re}} ^ {2}) \overline {{\mathrm{e} ^ {1} \sigma_ {t}}},
$$

$$
D = \frac {2}{3 \sqrt {\pi}} \left(\frac {2 \Gamma}{m}\right) ^ {w} \frac {N _ {s} m}{\omega_ {b c} ^ {2}}.
$$

where $N_{e}$ is the number density of atoms. With the cross-section $\alpha_{i}$ independent of the electron speed, we have on averaging over the Maxwellian distribution

<!-- Source footnote, PDF p. 273 -->
$^{†}$ There may be some doubt as to the applicability of the collision integral (60.12) for scattering by a short-range potential, which of course occurs with angles of the order of unity. It is easy to see, however, that in this problem only the change in position of the orbit centre, $\Delta R_{2} \sim r_{B}$ , need be small in comparison with the characteristic distances over which the electron density varies; this corresponds to the condition for the equation of transverse diffusion to be applicable (cf. the end of §59).

---

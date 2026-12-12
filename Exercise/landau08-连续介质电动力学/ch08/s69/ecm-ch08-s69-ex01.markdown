## 题面

> [中文第 8 卷 · §69 · 第 1 题 · 原书 PDF 第 314 页 · TeX](../../../../ConvertedLatex%28CN%29/08Electrodynamics%20of%20Continuous%20Media/chapters/ch08-ex-s69-problems.tex) / [英文第 8 卷 · §69 · 第 1 题 · 原书 PDF 第 253 页 · TeX](../../../../ConvertedLatex%28EN%29/08Electrodynamics%20of%20Continuous%20Media/chapters/ch08-ex-s69-problems.tex)

求不可压缩导电流体中阿尔文波的吸收系数，假定吸收很弱。取波沿 $x$ 方向传播，以振幅按 $\mathrm e^{-\gamma x}$ 衰减定义吸收系数 $\gamma$。采用高斯单位制。

## 解答

### 解题思路

振幅按 $\mathrm e^{-\gamma x}$ 衰减，平均能流便按 $\mathrm e^{-2\gamma x}$ 衰减，因此可由单位体积的平均耗散功率与平均能流之比求出 $\gamma$。耗散已是一阶小量，代入无耗散阿尔文波的速度和磁场扰动即可。

### 无耗散波的扰动关系与能流

记流体密度为 $\rho$，动力黏度为 $\eta$，电导率为 $\sigma$，背景磁场的 $x$ 分量为 $H_x$。用 $\boldsymbol v$ 和 $\boldsymbol h$ 表示速度与磁场扰动。对只依赖于 $x$ 的平面波，不可压缩条件和磁场无散条件给出 $v_x=h_x=0$。

取行波相位为 $\mathrm e^{\mathrm i(kx-\omega t)}$，其中 $k,\omega>0$。理想感应方程 $\partial_t\boldsymbol h=H_x\partial_x\boldsymbol v$ 和阿尔文波的色散关系给出

$$
\boldsymbol h=-\frac{kH_x}{\omega}\boldsymbol v,
\qquad
\frac{\omega}{k}=u_{\mathrm A}
=\frac{|H_x|}{\sqrt{4\pi\rho}}.
$$

因此 $|\boldsymbol h|^2=4\pi\rho|\boldsymbol v|^2$。略去能流中的耗散修正，用横线表示时间平均，有

$$
\overline q_x
=-\frac{H_x}{4\pi}\overline{\boldsymbol h\cdot\boldsymbol v}
=\rho u_{\mathrm A}\,\overline{|\boldsymbol v|^2}.
$$

这里的 $u_{\mathrm A}$ 是沿 $x$ 方向的传播速度，由背景磁场的法向分量 $H_x$ 决定。

### 黏性耗散和焦耳耗散

对上述横波，单位体积的平均耗散功率为

$$
\begin{aligned}
\overline Q
&=\eta\,\overline{|\partial_x\boldsymbol v|^2}
+\frac{c^2}{16\pi^2\sigma}\,
  \overline{|\partial_x\boldsymbol h|^2}\\
&=\rho k^2\left(\frac{\eta}{\rho}+\frac{c^2}{4\pi\sigma}\right)
  \overline{|\boldsymbol v|^2}.
\end{aligned}
$$

第二行利用了简谐波的导数平方在时间平均后给出因子 $k^2$。稳态能量平衡是 $-\mathrm d\overline q_x/\mathrm dx=\overline Q$，因此 $2\gamma\overline q_x=\overline Q$。代入 $k=\omega/u_{\mathrm A}$，得

$$
\boxed{\gamma
=\frac{\omega^2}{2u_{\mathrm A}^3}
\left(\frac{\eta}{\rho}+\frac{c^2}{4\pi\sigma}\right)}.
$$

括号内是运动黏度与磁扩散率之和，量纲为长度平方除以时间，故 $\gamma$ 的量纲为长度的倒数。弱吸收近似要求 $\gamma\ll k$。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. The absorption coefficient for a wave is defined as $\gamma = \overline{Q} /2\bar{q}$ , where $\bar{Q}$ is the (time) average energy dissipated per unit time and volume, and $\bar{q}$ is the mean energy flux density in the wave. The amplitude of the wave decreases as $e^{-\gamma x}$ during its propagation. $Q$ is given by the right-hand side of equation (66.3); in an incompressible fluid we have for a wave propagated in the x-direction (so that $v_{x} = 0$)

$$
Q = \eta (\partial \mathbf{v} / \partial x)^2 +(c^2 /16\pi^2\sigma)(\partial \mathbf{h} /\partial x)^2.
$$

In the energy flux density (66.5), we can omit the small dissipative terms, leaving $q_{x} = -H_{x}\mathbf{h}\cdot \mathbf{v} / 4\pi$ . Using formulae (69.6) and (69.11), we have the result

$$
\gamma = \frac{\omega^2}{2u_A^3}\left(\frac{\eta}{\rho} +\frac{c^2}{4\pi\sigma}\right).
$$

---

## 题面

> [中文第 8 卷 · §87 · 第 1 题 · 原书 PDF 第 392 页 · TeX](../../../../ConvertedLatex%28CN%29/08Electrodynamics%20of%20Continuous%20Media/chapters/ch10-ex-s87-problems.tex) / [英文第 8 卷 · §87 · 第 1 题 · 原书 PDF 第 318 页 · TeX](../../../../ConvertedLatex%28EN%29/08Electrodynamics%20of%20Continuous%20Media/chapters/ch10-ex-s87-problems.tex)

求表面阻抗很小的平坦表面在给定频率下发出的热辐射强度。用同温度黑体在同一频率下的强度作比较。

## 解答

### 解题思路

用基尔霍夫定律把每个方向、每种偏振的发射率换成吸收率，再由表面阻抗求反射振幅。平行偏振在掠射方向的吸收率分母中含有 $\cos\theta$ 和阻抗的同阶项，需保留完整分母后再积分。

### 两种偏振的方向发射率

设物体在热平衡下可视为不透射的半空间。取 $z$ 轴指向物体内部，用高斯单位制下以真空波阻抗为单位的表面阻抗 $\zeta=a+\mathrm{i}b$，其中 $a=\operatorname{Re}\zeta\ge0$、$|\zeta|\ll1$。若 $\hat{\boldsymbol z}$ 指向物体内部，表面条件为 $\boldsymbol{E}_t=\zeta\,\boldsymbol{H}_t\times\hat{\boldsymbol z}$。令 $u=\cos\theta$，其中 $\theta$ 是射线与法线的夹角。

垂直偏振取 $E_y$ 为振幅时，边界条件为 $1+r_\perp=\zeta u(1-r_\perp)$。平行偏振取 $H_y$ 为振幅时，条件为 $u(1-r_\parallel)=\zeta(1+r_\parallel)$。解得

$$
r_\perp=\frac{\zeta u-1}{\zeta u+1},\qquad
r_\parallel=\frac{u-\zeta}{u+\zeta}.
$$

由基尔霍夫定律，非偏振辐射的方向发射率为两种偏振吸收率的平均值。利用 $|p+q|^2-|p-q|^2=4\operatorname{Re}(pq^*)$，得

$$
\mathcal E(u)
=1-\frac{|r_\perp|^2+|r_\parallel|^2}{2}
=2au\left[
\frac{1}{|1+\zeta u|^2}
+\frac{1}{u^2+2au+|\zeta|^2}
\right].
$$

### 按题给的等立体角权重积分

题给解答以各方向相同的黑体辐亮度为基准，采用 $\mathrm{d}I_0=I_0\,\mathrm{d}\Omega/(2\pi)$。因方位角积分给出 $2\pi$，相应的强度比为

$$
\frac{I}{I_0}=\int_0^1\mathcal E(u)\,\mathrm{d}u.
$$

第一项的分母可一致地近似为 $1$，积分贡献为 $a+O(a|\zeta|)$。第二项在 $u\lesssim|\zeta|$ 处不能作同样的展开。令 $s=|b|$，先算

$$
\begin{aligned}
\int_0^1\frac{u\,\mathrm{d}u}{u^2+2au+|\zeta|^2}
&=\frac12\ln\frac{1+2a+|\zeta|^2}{|\zeta|^2}
-a\int_0^1\frac{\mathrm{d}u}{(u+a)^2+s^2}\\
&=\frac12\ln\frac{1+2a+|\zeta|^2}{|\zeta|^2}
-\frac{a}{s}\left[
\arctan\frac{1+a}{s}-\arctan\frac{a}{s}
\right].
\end{aligned}
$$

当 $a>0$ 时，方括号内可写成 $\arctan(s/a)-\arctan(s/(1+a))$。第二个反正切与 $a/s$ 相乘后为 $O(a)$。合并两项便得

$$
\boxed{
\frac{I}{I_0}
=a\left[
\ln\frac{1}{a^2+b^2}+1
-\frac{2a}{|b|}\arctan\frac{|b|}{a}
\right]+O(a|\zeta|).
}
$$

$b=0$ 时，括号中的最后一项按极限取 $-2$。若 $a=0$，两个偏振的吸收率均为零。这个积分也确定了英文材料中 OCR 混淆的量。对数的分母为 $a^2+b^2$，反正切项的系数含有 $a/|b|$。

对高斯单位制下的良导体，若 $\mu=1$ 且 $4\pi\sigma\gg\omega$，欧姆电流可并入有效介电常量 $\varepsilon_{\mathrm{eff}}\simeq4\pi\mathrm{i}\sigma/\omega$。向内传播波的切向场之比给出 $\zeta\simeq1/\sqrt{\varepsilon_{\mathrm{eff}}}$，因此

$$
a=|b|=\sqrt{\frac{\omega}{8\pi\sigma}},\qquad
|\zeta|^2=\frac{\omega}{4\pi\sigma}.
$$

从而在同一角度权重下，

$$
\boxed{
\frac{I}{I_0}\simeq
\sqrt{\frac{\omega}{8\pi\sigma}}
\left(\ln\frac{4\pi\sigma}{\omega}+1-\frac{\pi}{2}\right).
}
$$

### 若强度指单位平面面积的半球辐射功率

黑体辐亮度与方向无关。从辐亮度换算成单位平面面积发出的功率时，还要乘投影因子 $\cos\theta$，因此黑体归一化后的权重为 $2u\,\mathrm{d}u$。用 $P$ 和 $P_0$ 分别表示表面和黑体的这一功率，得到

$$
\frac{P}{P_0}
=4a\int_0^1\left[
\frac{u^2}{|1+\zeta u|^2}
+\frac{u^2}{u^2+2au+|\zeta|^2}
\right]\mathrm{d}u.
$$

小阻抗极限下，两个积分分别趋于 $1/3$ 和 $1$。第二个被积函数在 $a\ge0$ 时有界于 $1$，所以掠射端的极限可在积分中取。由此得到 $P/P_0=16a/3+o(a)$。两种角积分的差别来自平面面积的投影因子。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. According to Kirchhoff's law, the intensity $dl$ of thermal radiation into an element of solid angle $d$ from an arbitrary surface is related to the intensity $dI_0$ of radiation from the surface of a black body by $dI = (1 - R)dI_0$ , where $R$ is the reflection coefficient for natural light incident on the surface concerned. Calculating $R = \frac{1}{2}(R_I + R_S)$ from formulae (87.13) and (87.14) and using the isotropy of radiation from a black surface ( $dI_0 = I_0(d/2\pi)$ ), we have

$$
I = 2 I _ {0} \zeta^ {\prime} \int_ {0} ^ {\frac {1}{2} n} \left\{1 + \frac {1}{\cos^ {2} \theta + 2 \zeta^ {\prime} \cos \theta + \zeta^ {2} + \zeta^ {n 2}} \right\} \cos \theta \sin \theta d \theta .
$$

Effecting the integration and omitting terms of higher order in $\zeta$ , we find

$$
\frac {I}{I _ {0}} = \zeta^ {\prime} \left[ \log \frac {1}{\zeta^ {\prime 2} + \zeta^ {\prime 2}} + 1 - \frac {2 \zeta^ {\prime \prime}}{\zeta^ {\prime \prime}} \tan^ {- 1} \frac {\zeta^ {\prime \prime}}{\zeta^ {\prime}} \right].
$$

In particular, for a metal whose impedance is given by formula (87.3) $(\mu = 1)$ , we have

$$
\frac {I}{I _ {0}} = \sqrt {\frac {\omega}{8 \pi \sigma}} \left[ \log \frac {4 \pi \sigma}{\omega} + 1 - \frac {1}{2} \pi \right].
$$

---

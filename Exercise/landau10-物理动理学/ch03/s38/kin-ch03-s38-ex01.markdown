## 题面

> [中文第 10 卷 · §38 · 第 1 题 · 原书 PDF 第 154 页 · TeX](../../../../ConvertedLatex%28CN%29/10Physical%20Kinetics/chapters/ch03-ex-s38-problems.tex) / [英文第 10 卷 · §38 · 第 1 题 · 原书 PDF 第 163 页 · TeX](../../../../ConvertedLatex%28EN%29/10Physical%20Kinetics/chapters/ch03-ex-s38-problems.tex)

在双温等离体中，电子按式 (36.11) 分布。求弱孤波的电势轮廓和传播速率。设电势峰值为 $\varphi_m$，满足 $e\varphi_m/T_{\mathrm e}\ll1$。沿用单电荷离子、忽略离子热压的近似和高斯单位制。

## 解答

### 解题思路

在随波坐标中，离子密度由粒子通量和能量守恒确定，电子密度则含有与 $\varphi^{3/2}$ 成正比的俘获修正。把二者代入泊松方程并积分一次，利用波峰处电势导数为零来定波速，再积分求轮廓。

### 密度响应和波速

设均匀背景的电子和离子数密度均为 $N_0$，离子质量为 $M$，波的速率为 $u>0$。记

$$
\xi=x-ut,\qquad \psi=\frac{e\varphi}{T_{\mathrm e}},\qquad
\psi_m=\frac{e\varphi_m}{T_{\mathrm e}},\qquad
u_0=\sqrt{\frac{T_{\mathrm e}}M},\qquad
a_{\mathrm e}^2=\frac{T_{\mathrm e}}{4\pi e^2N_0}.
$$

式 (36.11) 的弱势阱密度律保留到首个非线性项为

$$
\frac{N_{\mathrm e}(\psi)}{N_0}
=1+\psi-\frac{4}{3\sqrt{\pi}}\psi^{3/2}+O(\psi^2).
$$

这个展开可以由通过电子和俘获电子的贡献看出。以 $w$ 表示沿波传播方向的速度与 $\sqrt{2T_{\mathrm e}/m}$ 之比，通过电子占 $|w|>\sqrt{\psi}$，其密度贡献为 $\mathrm e^\psi\operatorname{erfc}\sqrt{\psi}$。势阱内的平坦俘获分布给出 $2\sqrt{\psi}/\sqrt{\pi}$。将两项相加，$\sqrt{\psi}$ 项抵消，剩下上式的 $\psi^{3/2}$ 项。

远处 $\varphi=0$，离子在实验室系静止。设波内离子在实验室系的速度为 $v$。在随波系中，通量守恒和能量守恒给出

$$
N_{\mathrm i}(u-v)=N_0u,\qquad
\frac M2(u-v)^2+e\varphi=\frac M2u^2 .
$$

消去 $v$，得

$$
\frac{N_{\mathrm i}}{N_0}
=\left(1-2\frac{u_0^2}{u^2}\psi\right)^{-1/2}
=1+\frac{u_0^2}{u^2}\psi+O(\psi^2).
$$

泊松方程为 $a_{\mathrm e}^2\psi''=(N_{\mathrm e}-N_{\mathrm i})/N_0$，撇号表示对 $\xi$ 求导。令 $A=1-u_0^2/u^2$，保留首个非线性项，乘以 $2\psi'$ 并用远处 $\psi,\psi'\to0$ 确定积分常数，得到

$$
a_{\mathrm e}^2(\psi')^2
=A\psi^2-\frac{16}{15\sqrt{\pi}}\psi^{5/2}.
$$

波峰处 $\psi=\psi_m$ 且 $\psi'=0$，故 $A=16\sqrt{\psi_m}/(15\sqrt{\pi})$，精度到 $\sqrt{\psi_m}$ 阶。于是

$$
\boxed{
u^2=\frac{T_{\mathrm e}}{M}
\left[1+\frac{16}{15}\sqrt{\frac{e\varphi_m}{\pi T_{\mathrm e}}}
+O(\psi_m)\right].
}
$$

### 孤波轮廓

代入波峰条件，得 $a_{\mathrm e}^2(\psi')^2=A\psi^2[1-\sqrt{\psi/\psi_m}]$。将波峰放在 $\xi=0$，并令 $y=(\psi/\psi_m)^{1/4}$。在右侧 $\xi>0$，取衰减的符号，

$$
\frac{\mathrm{d}y}{y\sqrt{1-y^2}}
=-\frac{\sqrt A}{4a_{\mathrm e}}\,\mathrm{d}\xi .
$$

用 $y(0)=1$ 积分得 $\operatorname{arcosh}(1/y)=\sqrt A\,\xi/(4a_{\mathrm e})$。把解偶对称延拓到左侧，得到领先阶轮廓

$$
\boxed{
\varphi(x,t)=\varphi_m\,
\operatorname{sech}^4\left[
\frac{x-ut}{\sqrt{15}\,a_{\mathrm e}}
\left(\frac{e\varphi_m}{\pi T_{\mathrm e}}\right)^{1/4}
\right].
}
$$

双曲函数的自变量必须无量纲，因此英文材料中根号只覆盖 $15$，长度因子 $a_{\mathrm e}$ 在根号外。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

Solution. In (36.11), all terms must be retained, since the formation of the solitary wave is due to the final non-linear term there. A calculation with (38.11) gives

$$
u ^ {2} = \frac {T _ {e}}{M} \left[ 1 + \frac {1 6}{1 5} \left(\frac {e \varphi_ {m}}{\pi T _ {e}}\right) ^ {1 / 2} \right].
$$

The wave profile is found by integration of (38.10):

$$
\varphi = \varphi_ {m} \cosh^ {- 4} \left[ \frac {x}{\sqrt {1 5 a _ {e}}} \left(\frac {e \varphi_ {m}}{\pi T _ {e}}\right) ^ {1 / 4} \right]
$$

---

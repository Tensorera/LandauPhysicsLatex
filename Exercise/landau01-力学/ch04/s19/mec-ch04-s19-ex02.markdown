## 题面

> [中文第 1 卷 · §19 · 第 2 题 · 原书 PDF 第 69 页 · TeX](../../../../ConvertedLatex%28CN%29/01Mechanics/chapters/ch04-ex-s19-problems.tex) / [英文第 1 卷 · §19 · 第 2 题 · 原书 PDF 第 81 页 · TeX](../../../../ConvertedLatex%28EN%29/01Mechanics/chapters/ch04-ex-s19-problems.tex)

求质点被半径为 $a$、深度为 $U_0>0$ 的球形势阱散射时的有效截面。势能在 $r>a$ 时为零，在 $r<a$ 时为 $-U_0$。进出势阱的折射几何见图 21。

## 解答

### 解题思路

在阱内和阱外，质点都沿直线运动。能量守恒给出跨越球面时的速度比，角动量守恒给出两侧角度的关系，由此可把总偏转角写成瞄准距离的函数。

### 球面折射与散射角范围

设质点质量为 $m$，阱外速率为 $v_\infty$，阱内速率为 $v_{\mathrm{in}}$。能量守恒给出

$$
n\equiv\frac{v_{\mathrm{in}}}{v_\infty}
=\sqrt{1+\frac{2U_0}{mv_\infty^2}}>1.
$$

按图 21，设入射角 $\alpha$ 和阱内折射角 $\beta$ 是轨迹与球面法线之间的锐角或其端点值。角动量守恒给出 $ma v_\infty\sin\alpha=ma v_{\mathrm{in}}\sin\beta$，而瞄准距离是球心到入射直线的垂距，故

$$
\sin\alpha=n\sin\beta,\qquad \rho=a\sin\alpha.
$$

中文材料中的 $\alpha\sin\alpha=\rho$ 首因子应为球半径 $a$，这样等式两边才同为长度。阱内的一段直线是球的一条弦，它与进、出口法线所成的角相等。入阱和出阱各使轨迹沿同一转向偏折 $\alpha-\beta$，于是

$$
\chi=2(\alpha-\beta),\qquad
\beta=\arcsin\left(\frac{\sin\alpha}{n}\right).
$$

由于 $\mathrm d\beta/\mathrm d\alpha=\cos\alpha/\sqrt{n^2-\sin^2\alpha}<1$，$\chi$ 随 $\alpha$、从而随 $\rho$ 增大。正碰 $\rho=0$ 时 $\chi=0$。取从阱内一侧逼近的擦边极限 $\rho\to a^-$，有 $\alpha\to\pi/2$，因此

$$
\chi_{\max}=2\arccos\frac1n.
$$

### 微分截面和总截面

令 $\delta=\chi/2$。将 $\beta=\alpha-\delta$ 代入折射关系，得

$$
\frac1n=\cos\delta-\cot\alpha\sin\delta.
$$

用 $\sin^2\alpha=1/(1+\cot^2\alpha)$ 消去 $\alpha$，得到

$$
\rho^2=a^2\frac{n^2\sin^2\delta}{1+n^2-2n\cos\delta}.
$$

令 $c=\cos\delta$、$D=1+n^2-2nc$，则

$$
\frac{\mathrm d\rho^2}{\mathrm dc}
=-2a^2n^2\frac{(nc-1)(n-c)}{D^2},
\qquad
\frac{\mathrm dc}{\mathrm d\chi}=-\frac12\sin\delta.
$$

在允许角域内 $c\geq1/n$，故 $\mathrm d\rho^2/\mathrm d\chi\geq0$。由 $\mathrm d\sigma=\pi\,\mathrm d(\rho^2)$、$\mathrm d\Omega=2\pi\sin\chi\,\mathrm d\chi$，可得

$$
\frac{\mathrm d\sigma}{\mathrm d\Omega}
=\frac{a^2n^2}{4\cos(\chi/2)}
\frac{\bigl[n\cos(\chi/2)-1\bigr]\bigl[n-\cos(\chi/2)\bigr]}
{\bigl[1+n^2-2n\cos(\chi/2)\bigr]^2},
\qquad 0<\chi<\chi_{\max}.
$$

$\rho>a$ 的轨道始终在零势能区域内，沿原方向通过。散射截面集中在上述前向锥内。由 $\rho^2$ 从 $0$ 增到 $a^2$，总散射截面为

$$
\sigma=\pi\int_0^{a^2}\mathrm d(\rho^2)=\pi a^2.
$$

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. The particle moves in a straight line which is “refracted” on entering and leaving the well. According to §7, Problem, the angle of incidence $\alpha$ and the angle of refraction $\beta$ (Fig. 21) are such that $\sin \alpha' \sin \beta = n$ , where $n = \sqrt{(1 + 2U_{0}'mv_{\infty}^{2})}$ . The angle of deflection is $\chi = 2(\alpha - \beta)$ . Hence

$$
\frac {\sin (\alpha - \frac {1}{2} \chi)}{\sin \alpha} = \cos \frac {1}{2} \chi - \cot x \sin \frac {1}{2} \chi = \frac {1}{n}.
$$

Eliminating $\alpha$ from this equation and the relation $a \sin \alpha = \rho$ , which is evident from the diagram, we find the relation between $\rho$ and $\chi$ :

$$
\rho^ {2} = a ^ {2} \frac {n ^ {2} \sin^ {2} \frac {1}{2} \chi}{n ^ {2} + 1 - 2 n \cos \frac {1}{2} \chi}.
$$

Finally, differentiating, we have the effective cross-section:

$$
\mathrm{d} \sigma = \frac {a ^ {2} n ^ {2}}{4 \cos \frac {1}{2} \chi} \frac {(n \cos \frac {1}{2} \chi - 1) (n - \cos \frac {1}{2} \chi)}{(n ^ {2} + 1 - 2 n \cos \frac {1}{2} \chi) ^ {2}} \mathrm{d} o.
$$

The angle $\chi$ varies from zero (for $\rho = 0$ ) to $\chi_{\max}$ (for $\rho = a$ ), where $\cos \frac{1}{2}\chi_{\max} = 1 / n$ .

The total effective cross-section, obtained by integrating $\mathrm{d}\sigma$ over all angles within the cone $\chi < \chi_{\mathrm{max}}$ , is, of course, equal to the geometrical cross-section $\pi a^2$ .

Fig. 21 [English PDF p. 82]

[Source: Mechanics, §19, Problem 2, English PDF pp. 81–82.]

---

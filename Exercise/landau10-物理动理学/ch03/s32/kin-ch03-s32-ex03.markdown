## 题面

> [中文第 10 卷 · §32 · 第 3 题 · 原书 PDF 第 138 页 · TeX](../../../../ConvertedLatex%28CN%29/10Physical%20Kinetics/chapters/ch03-ex-s32-problems.tex) / [英文第 10 卷 · §32 · 第 3 题 · 原书 PDF 第 145 页 · TeX](../../../../ConvertedLatex%28EN%29/10Physical%20Kinetics/chapters/ch03-ex-s32-problems.tex)

求极端相对论性电子等离体中横波的色散关系。与上一题一样，电子温度满足 $T_{\mathrm e}\gg mc^2$，采用高斯单位制。

## 解答

### 解题思路

把极端相对论电子的横向电容率代入 $\omega^2\varepsilon_t=c^2k^2$。写成角积分后，长波修正由速度方向的二阶矩决定，短波修正则由相速度趋近 $c$ 时的角积分极限决定。

### 横波色散方程

取正频率，记 $x=\omega/(kc)$，$\Omega_{\mathrm e,r}^2=4\pi e^2N_{\mathrm e}c^2/(3T_{\mathrm e})$。对 $x>1$，横向电容率为

$$
\varepsilon_t-1=
-\frac{3\Omega_{\mathrm e,r}^2}{4k^2c^2x}
\int_{-1}^1\frac{1-\mu^2}{x-\mu}\,\mathrm{d}\mu ,
$$

其中 $\mu$ 是电子速度与波矢夹角的余弦。由横波的麦克斯韦方程得

$$
\boxed{
\omega^2-c^2k^2=\Omega_{\mathrm e,r}^2 H(x),
\qquad
H(x)=\frac34\int_{-1}^{1}
(1-\mu^2)\frac{x^2}{x^2-\mu^2}\,\mathrm{d}\mu .
}
$$

这里已把 $\mu$ 和 $-\mu$ 的贡献取平均。对 $x>1$，$H(x)$ 为正且随 $x$ 递减。在 $x\to1^+$ 时，积分中的 $1-\mu^2$ 与分母极限相消，得到 $H(1^+)=3/2$。对固定 $k>0$，左侧从零开始严格增大，右侧从正值下降，故有唯一的 $x>1$ 根。此根没有朗道阻尼。

### 长波极限

当 $x\gg1$ 时，积分中的分式为 $1+\mu^2/x^2+O(x^{-4})$。由于

$$
\int_{-1}^{1}(1-\mu^2)\,\mathrm{d}\mu=\frac43,
\qquad
\int_{-1}^{1}\mu^2(1-\mu^2)\,\mathrm{d}\mu=\frac4{15},
$$

有 $H(x)=1+1/(5x^2)+O(x^{-4})$。代回色散方程，在修正项中取 $\omega^2\simeq\Omega_{\mathrm e,r}^2$，得到

$$
\boxed{
\omega^2=\Omega_{\mathrm e,r}^2+\frac65 c^2k^2
+O\left(\frac{c^4k^4}{\Omega_{\mathrm e,r}^2}\right),
\qquad kc\ll\Omega_{\mathrm e,r}.
}
$$

这里的 $6/5$ 包括麦克斯韦方程的 $1$ 和横向角积分给出的 $1/5$。

### 短波极限

因为 $H(x)\le 3/2$，当 $kc\gg\Omega_{\mathrm e,r}$ 时，色散方程要求 $x^2-1=O(\Omega_{\mathrm e,r}^2/(k^2c^2))$，故 $x\to1^+$。取角积分的极限得

$$
\boxed{
\omega^2=c^2k^2+\frac32\Omega_{\mathrm e,r}^2
+o(\Omega_{\mathrm e,r}^2),
\qquad kc/\Omega_{\mathrm e,r}\to\infty .
}
$$

英文材料中的两个系数与角积分不符。长波的 $6/5$ 来自上述两个积分矩，短波的 $3/2$ 则直接来自 $H(1^+)$。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. With the expression for $\epsilon_{\mathrm{f}}(\omega, k)$ derived in §31, Problem 3, we find the dispersion relation

$$
\omega^ {2} = \Omega_ {\text { red }} ^ {2} + \frac {6}{3} c ^ {2} k ^ {2} \quad \text { for } \quad \omega > c k.
$$

The limiting expression for large k is

$$
\omega^ {2} = \frac {1}{2} \Omega_ {e x u l} ^ {2} + c ^ {2} k ^ {2}.
$$

Here too, we have $\omega > ck$ , and so there is no damping.

---

## 题面

> [中文第 10 卷 · §32 · 第 2 题 · 原书 PDF 第 138 页 · TeX](../../../../ConvertedLatex%28CN%29/10Physical%20Kinetics/chapters/ch03-ex-s32-problems.tex) / [英文第 10 卷 · §32 · 第 2 题 · 原书 PDF 第 144 页 · TeX](../../../../ConvertedLatex%28EN%29/10Physical%20Kinetics/chapters/ch03-ex-s32-problems.tex)

求极端相对论性电子等离体中纵向等离体波的色散关系。电子温度满足 $T_{\mathrm e}\gg mc^2$，采用高斯单位制。

## 解答

### 解题思路

纵波没有外加电荷，故其本征频率由 $\varepsilon_l=0$ 决定。把这个条件写成相速度与光速之比的方程，就可以分别在相速度远高于光速和相速度接近光速时求解。

### 色散方程与无阻尼分支

记 $k=|\boldsymbol k|$，取正频率，定义

$$
x=\frac{\omega}{kc},\qquad
\Omega_{\mathrm e,r}^2=\frac{4\pi e^2N_{\mathrm e}c^2}{3T_{\mathrm e}}.
$$

在 $x>1$ 的范围内，极端相对论电子的纵向电容率为

$$
\varepsilon_l=
1+\frac{3\Omega_{\mathrm e,r}^2}{k^2c^2}
\left[1-\frac{x}{2}\ln\frac{x+1}{x-1}\right].
$$

纵波的电场平行于 $\boldsymbol k$，无外加电荷时 $\boldsymbol k\cdot\boldsymbol D=0$，所以非零电场要求 $\varepsilon_l=0$。写成隐式色散关系即

$$
\boxed{
\frac{x}{2}\ln\frac{x+1}{x-1}-1
=\frac{k^2c^2}{3\Omega_{\mathrm e,r}^2},\qquad x>1 .
}
$$

左边在 $x>1$ 可展开为 $\sum_{n=1}^{\infty}x^{-2n}/(2n+1)$，随 $x$ 严格递减，在 $x\to1^+$ 时发散，在 $x\to\infty$ 时趋于零。因此，对每个有限的 $k>0$，极端相对论近似中都有唯一的正频率根 $\omega>kc$。电子的速度投影无法与该相速度共振。

### 长波极限

当 $kc\ll\Omega_{\mathrm e,r}$ 时，$x\gg1$，隐式方程左侧的头两项是 $1/(3x^2)+1/(5x^4)$。故

$$
\varepsilon_l
=1-\frac{\Omega_{\mathrm e,r}^2}{\omega^2}
\left[1+\frac35\frac{k^2c^2}{\omega^2}
+O\left(\frac{k^4c^4}{\omega^4}\right)\right].
$$

所给材料中电容率展开括号内的系数 $3$ 应为 $3/5$，由上述角积分对数的两项之比确定。令 $\varepsilon_l=0$，并在已含 $k^2$ 的项中用 $\omega^2\simeq\Omega_{\mathrm e,r}^2$，得到

$$
\boxed{
\omega^2=\Omega_{\mathrm e,r}^2+\frac35 c^2k^2
+O\left(\frac{c^4k^4}{\Omega_{\mathrm e,r}^2}\right).
}
$$

这也确定了英文材料中有歧义的 $k^2$ 项系数。

### 短波极限

在严格取电子速率为 $c$ 的近似中，当 $kc\gg\Omega_{\mathrm e,r}$ 时，色散方程右侧很大，故令 $x=1+\delta$，其中 $0<\delta\ll1$。展开得

$$
\frac{k^2c^2}{3\Omega_{\mathrm e,r}^2}
=\frac12\ln\frac2\delta-1
+O\left(\delta\ln\frac1\delta\right).
$$

解出 $\delta$ 的主项，

$$
\boxed{
\omega\simeq kc\left[
1+2\exp\left(-\frac{2k^2c^2}{3\Omega_{\mathrm e,r}^2}-2\right)
\right].
}
$$

因此频率从上方指数地逼近 $kc$。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. When $\omega \gg ck$ , the formula in §31, Problem 3, gives

$$
\epsilon_ {i} (\omega , k) = 1 - \frac {\Omega_ {e , p e l} ^ {2}}{\omega^ {2}} \left(1 + \frac {3 k ^ {2} c ^ {2}}{\omega^ {2}}\right),
$$

where

$$
\Omega_ {e r e l} ^ {2} = 4 \pi e ^ {2} N _ {e} c ^ {2} / 3 T _ {e}.
$$

Equating to zero this expression for $\sigma$ , we obtain the dispersion relation

$$
\omega^ {2} = \Omega_ {e, m i} ^ {2} + \frac {1}{4} c ^ {2} k ^ {2} \quad (c k <   \Omega_ {e, m i}).
$$

<!-- Source PDF p. 145 -->

As $k$ increases, this formula becomes invalid, but we still have $\omega > ck$ (and Landau damping is therefore absent). In the limit of large $k$ , the frequency $\omega$ tends to ck according to

$$
\omega = c k \left[ 1 + 2 \exp \left(- \frac {2 k ^ {2} c}{3 \Omega_ {c , i n t} ^ {2}} - 2\right) \right].
$$

---

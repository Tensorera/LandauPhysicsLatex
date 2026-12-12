## 题面

> [中文第 8 卷 · §92 · 第 2 题 · 原书 PDF 第 415 页 · TeX](../../../../ConvertedLatex%28CN%29/08Electrodynamics%20of%20Continuous%20Media/chapters/ch10-ex-s92-problems.tex) / [英文第 8 卷 · §92 · 第 2 题 · 原书 PDF 第 336 页 · TeX](../../../../ConvertedLatex%28EN%29/08Electrodynamics%20of%20Continuous%20Media/chapters/ch10-ex-s92-problems.tex)

真空中有一个半径为 $a$ 的非磁性小球，磁导率 $\mu=1$，介电常量 $\varepsilon$ 的绝对值很大。设入射波的真空波长为 $\lambda$，场在球内的穿透深度为 $\delta$，且 $\lambda\gg a\sim\delta$。求小球的散射截面。角度采用图 47 的约定，$\vartheta$ 是散射方向与入射传播方向之间的夹角，$\varphi$ 是绕入射方向从入射电场方向量起的方位角。

## 解答

### 解题思路

球相对于真空波长很小，可以从电、磁偶极辐射求散射截面。但磁场穿透深度与球半径相当，须保留球内波数与半径的乘积。先用球面边界条件求磁偶极矩，再把电、磁偶极的散射振幅相加，保留决定前后散射差异的干涉项。

### 求球的磁偶极矩和电偶极矩

采用高斯单位制和时间因子 $e^{-i\omega t}$，记真空波数为 $k_0=\omega/c$，球内波数为 $k=k_0\sqrt{\varepsilon}$，并令 $x=ka$。吸收介质取 $\operatorname{Im}k>0$ 的支路，此时振幅穿透深度为 $\delta=1/\operatorname{Im}k$。球外近区满足 $k_0a\ll1$，可在球面匹配时采用准静态场。球内则保留对 $x$ 的完整依赖。

为求磁偶极矩，暂以入射磁场 $\boldsymbol H$ 的方向为极轴，令磁矢势的方位分量为 $A_\phi=f(r)\sin\psi$，其中 $\psi$ 是相对于该极轴的极角。球内正则的偶极解和球外近区解分别为

$$
f_{\rm in}(r)=Cj_1(kr),
\qquad
f_{\rm out}(r)=\frac{Hr}{2}+\frac{\mathcal M}{r^2}.
$$

这里 $j_1(x)=\sin x/x^2-\cos x/x$，$\mathcal M$ 是磁矩沿 $\boldsymbol H$ 的有符号分量。由 $\boldsymbol B=\nabla\times\boldsymbol A$ 得 $B_r=2f\cos\psi/r$、$B_\psi=-(rf)'\sin\psi/r$，此处撇号表示径向微分。由于球内外均有 $\mu=1$，法向 $B_r$ 和切向 $H_\psi$ 的连续性要求 $f$ 和 $(rf)'$ 在球面连续。令 $q=\mathcal M/(a^3H)$，则两式为

$$
Cj_1(x)=aH(1/2+q),
\qquad
C\frac{\mathrm d}{\mathrm dx}\bigl[xj_1(x)\bigr]=aH(1-q).
$$

利用 $(xj_1)'=xj_0-j_1$ 和 $j_0(x)=\sin x/x$，消去 $C$，得到

$$
q=\frac12\left[\frac{3j_1(x)}{xj_0(x)}-1\right].
$$

故磁偶极矩为

$$
\boxed{\boldsymbol{\mathcal M}=-a^3\gamma\boldsymbol H,
\qquad
\gamma=\frac12\left(1+\frac{3}{x}\cot x-\frac{3}{x^2}\right).}
$$

电偶极矩取大 $|\varepsilon|$ 的领先项。这个近似可由对偶的电偶极匹配看出。用矢势的旋度表示 $\boldsymbol D$ 时，连续的是法向 $D$ 和切向 $E=D/\varepsilon$。在相同的球外准静态近似下，令 $p=\mathcal P/(a^3E)$，两条匹配方程的右边分别为 $aE(1/2+p)$ 和 $\varepsilon aE(1-p)$。消去球内振幅后有

$$
p=\frac{\varepsilon-b/2}{\varepsilon+b},
\qquad
b=\frac{(xj_1(x))'}{j_1(x)}.
$$

在题设的穿透条件下，取 $|b/\varepsilon|\ll1$ 的领先项，得到 $\boldsymbol{\mathcal P}=a^3\boldsymbol E$，与导电球的静电极化结果一致。若另取极弱吸收并把频率调到尖锐的球内共振附近，这一展开和球外准静态匹配都需要重新检验。

### 微分截面、偏振和总截面

取入射波沿 $z$ 轴前进，$\boldsymbol E=E\hat{\boldsymbol x}$，$\boldsymbol H=E\hat{\boldsymbol y}$。在高斯单位制下，电偶极与磁偶极的远区散射电场为

$$
\boldsymbol E'
=\frac{k_0^2 e^{ik_0R}}{R}
\bigl[\boldsymbol{\mathcal P}
-\boldsymbol n(\boldsymbol n\cdot\boldsymbol{\mathcal P})
-\boldsymbol n\times\boldsymbol{\mathcal M}\bigr].
$$

把它投影到散射面内的单位矢量 $\hat{\boldsymbol e}_\vartheta$ 和垂直散射面的 $\hat{\boldsymbol e}_\varphi$ 上，可得

$$
\frac{R e^{-ik_0R}}{k_0^2a^3E}\,E'_\vartheta
=(\cos\vartheta-\gamma)\cos\varphi,
\qquad
\frac{R e^{-ik_0R}}{k_0^2a^3E}\,E'_\varphi
=-(1-\gamma\cos\vartheta)\sin\varphi.
$$

设 $\mathrm d\Omega=\sin\vartheta\,\mathrm d\vartheta\,\mathrm d\varphi$。对线偏振入射波，用单位立体角上的散射功率除以入射能流密度，得到

$$
\boxed{\frac{\mathrm d\sigma}{\mathrm d\Omega}
=k_0^4a^6\left[
|\cos\vartheta-\gamma|^2\cos^2\varphi
+|1-\gamma\cos\vartheta|^2\sin^2\varphi
\right].}
$$

两个绝对值平方都包含交叉项 $-2\operatorname{Re}\gamma\cos\vartheta$。对非偏振入射波，两个正交入射偏振等强且互不相干，所以将 $\cos^2\varphi$ 和 $\sin^2\varphi$ 各换成 $1/2$。于是

$$
\boxed{\frac{\mathrm d\sigma_{\rm 非偏振}}{\mathrm d\Omega}
=k_0^4a^6\left[
\frac{1+|\gamma|^2}{2}(1+\cos^2\vartheta)
-2\operatorname{Re}\gamma\cos\vartheta
\right].}
$$

相对于散射面的平行、垂直偏振强度之比为

$$
\boxed{\frac{I_\parallel}{I_\perp}
=\frac{|\cos\vartheta-\gamma|^2}
{|1-\gamma\cos\vartheta|^2}.}
$$

对整个球面积分，干涉项因关于 $\cos\vartheta$ 为奇函数而消失，而且 $\int(1+\cos^2\vartheta)\,\mathrm d\Omega=16\pi/3$。线偏振入射时，先积分方位角也会得到同一结果。因此总散射截面为

$$
\boxed{\sigma=\frac{8\pi}{3}k_0^4a^6(1+|\gamma|^2).}
$$

### 穿透深度的两个极限

当 $|x|\ll1$ 时，代入 $\cot x=1/x-x/3-x^3/45+\cdots$，得到 $\gamma=-x^2/30+O(x^4)$，磁偶极贡献随之减小。当 $\lambda\gg a\gg\delta$ 时，$\operatorname{Im}x\gg1$，故 $\cot x\to-i$，有 $\gamma\simeq \tfrac12(1-3i/x)\to1/2$。这里趋于理想反射球的条件是场在半径尺度内充分衰减。若 $x$ 沿实轴增大，$\cot x$ 仍有振荡和极点，因而单凭 $|x|\gg1$ 不能推出这个极限。

在理想反射极限，非偏振光的微分截面为

$$
\frac{\mathrm d\sigma}{\mathrm d\Omega}
=\frac{5k_0^4a^6}{8}
\left(1+\cos^2\vartheta-\frac85\cos\vartheta\right).
$$

正前方与正后方的强度分别正比于 $|1-\gamma|^2$ 和 $|1+\gamma|^2$，所以两者之比为 $1:9$。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. The problem of calculating the magnetic moment acquired by a sphere with given $\varepsilon$ (and $\mu = 1$ ) in a variable magnetic field $\mathbf{H}$ is the same as that solved in §59, Problem 1, except that $k$ in the formulae derived there must be replaced by $\omega \sqrt{\varepsilon / c}$ . Thus $\mathcal{M} = -a^3\gamma \mathbf{H}$ , where

$$
\gamma = \frac {1}{2} \left(1 + \frac {3}{k a} \cot k a - \frac {3}{(k a) ^ {2}}\right).
$$

When $|ka| \ll 1, \gamma \cong -(ka)^2 / 30$ ; when $|ka| \gg 1$ , $\cot ka \to -i$ and $\gamma \cong \frac{1}{2}(1 - 3i / ka)$ .

When $|\alpha| = \varepsilon$ , the first approximation can be calculated, in the first approximation with respect to $1 / \varepsilon$ , as simply the moment of a conducting $(\varepsilon \to \infty)$ sphere in a uniform static electric field: $\mathcal{P} = a^3\mathbf{E}$ .

Taking into account the fact that E and H are perpendicular, we have after a simple calculation, using (92.1), the following formula for the scattering cross-section:

$$
\mathrm{d} \sigma = (a ^ {6} \omega^ {4} / c ^ {4}) \{| \gamma | ^ {2} \cos^ {2} \phi + \sin^ {2} \phi - (\gamma + \gamma^ {*}) \cos \vartheta + \cos^ {2} \vartheta (\cos^ {2} \phi + | \gamma | ^ {2} \sin^ {2} \phi) \} \mathrm{d} o,
$$

where $\phi$ and $\vartheta$ are the angles shown in Fig. 47. In scattering of unpolarized light we have

$$
\mathrm{d} \sigma = (a ^ {6} \omega^ {4} / c ^ {4}) \left\{\frac {1}{2} [ 1 + | \gamma | ^ {2} ] [ 1 + \cos^ {2} \vartheta ] - (\gamma + \gamma^ {*}) \cos \vartheta \right\} \mathrm{d} \sigma ,
$$

and the degree of depolarization of the scattered light is $I_{1} / I_{\perp} = |(\gamma - \cos 9) / (1 - \gamma \cos 9)|^{2}$ . The total scattering cross-section is $\sigma = 8\pi a^6\omega^4 (1 + |\gamma|^2) / 3c^4$ .

In the limit $ka \to \infty$ (i.e. when $\lambda \gg a \gg \delta$ ) we have $\gamma = \frac{1}{2}$ , corresponding to scattering by a perfectly reflecting sphere into which neither the electric nor the magnetic field penetrates. The differential scattering cross-section is

$$
\mathrm{d} \sigma = \frac {5 a ^ {6} \omega^ {4}}{8 c ^ {4}} (1 + \cos^ {2} \vartheta - \frac {8}{5} \cos \vartheta) \mathrm{d} o.
$$

Note that the angular distribution is highly asymmetrical about the plane $\vartheta=\frac{1}{2}\pi$ : the scattering is mainly backward, the ratio of forward and backward scattered intensities being 1:9.

---

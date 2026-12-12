## 题面

> [中文第 2 卷 · §102 · 第 1 题 · 原书 PDF 第 363 页 · TeX](../../../../ConvertedLatex%28CN%29/02The%20Classical%20Theory%20of%20Fields/chapters/ch12-ex-s102-problems.tex) / [英文第 2 卷 · §100 · 第 1 题 · 原书 PDF 第 311 页 · TeX](../../../../ConvertedLatex%28EN%29/02The%20Classical%20Theory%20of%20Fields/chapters/ch11-ex-s100-problems.tex)

对于黑洞的引力场中的有质量粒子，求其圆轨道的半径及允许的半径范围。（S. A. Kaplan，1949）

## 解答

### 解题思路

把粒子的径向运动写成一维有效势问题。圆轨道上径向速度为零，径向加速度也为零，因此要同时满足能量等于有效势、有效势的径向导数为零。再用二阶导数区分稳定与不稳定的轨道。

### 径向方程与圆轨道条件

设黑洞质量为 $m'$，粒子静质量为 $m$，引力常数为 $k$。史瓦西引力半径是 $r_{\mathrm g}=2km'/c^2$，材料中的分母漏写了一个 $c$。记 $A(r)=1-r_{\mathrm g}/r$。由球对称性，可把轨道所在平面选作赤道面。以 $\tau$ 表示粒子的固有时，守恒能量和角动量大小为

$$
\mathcal E_0=mc^2 A\frac{\mathrm dt}{\mathrm d\tau},
\qquad
M=mr^2\left|\frac{\mathrm d\varphi}{\mathrm d\tau}\right|.
$$

把它们代入四速度归一化条件，得到

$$
\frac{1}{c^2}\left(\frac{\mathrm dr}{\mathrm d\tau}\right)^2
=\frac{\mathcal E_0^2}{m^2c^4}-\frac{U^2(r)}{m^2c^4},
\qquad
U^2(r)=m^2c^4 A(r)\left(1+\frac{M^2}{m^2c^2r^2}\right).
$$

在视界外 $U>0$，允许的运动区域满足 $\mathcal E_0\ge U(r)$。图21所示的正是不同角动量下的 $U(r)$。若只有 $\mathcal E_0=U(r)$，粒子可以在该处转向。要使它始终留在该半径，还须使径向加速度为零，即在固定 $M$ 下满足 $U'(r)=0$。

### 圆轨道半径、能量与稳定性

令 $x=r/r_{\mathrm g}$，$\ell=M/(mcr_{\mathrm g})$。有效势平方的导数为

$$
\frac{\mathrm d}{\mathrm dx}\frac{U^2}{m^2c^4}
=\frac{x^2-2\ell^2x+3\ell^2}{x^4}.
$$

非零角动量的圆轨道要求 $\ell\ge\sqrt3$，两个半径为

$$
\frac{r_\pm}{r_{\mathrm g}}
=\ell^2\left(1\pm\sqrt{1-\frac{3}{\ell^2}}\right).
$$

当 $\ell>\sqrt3$ 时，导数分子的二次项系数为正。因而在内根处导数由正变负，$r_-$ 是势垒顶，对应不稳定圆轨道。在外根处导数由负变正，$r_+$ 是势阱底，对应稳定圆轨道。图22的上支和下支分别对应这两个根。

极值条件也可写成 $\ell^2=x^2/(2x-3)$。代回能量条件得

$$
\frac{\mathcal E_0}{mc^2}
=\frac{1-1/x}{\sqrt{1-3/(2x)}},
\qquad
\mathcal E_0=Mc\sqrt{\frac{2}{r r_{\mathrm g}}
\left(1-\frac{r_{\mathrm g}}{r}\right)}.
$$

两支在 $x=3$ 相接。此处一阶和二阶导数同时为零，是稳定圆轨道的内边界，参数为

$$
r=3r_{\mathrm g},
\qquad
M=\sqrt3\,mcr_{\mathrm g},
\qquad
\mathcal E_0=\sqrt{\frac89}\,mc^2.
$$

严格稳定的圆轨道位于 $r>3r_{\mathrm g}$，不稳定圆轨道位于 $3r_{\mathrm g}/2<r<3r_{\mathrm g}$。沿不稳定支令 $r\downarrow3r_{\mathrm g}/2$，角动量和能量均趋于无穷大。因此，有质量粒子的圆轨道半径下限是 $3r_{\mathrm g}/2$，该下限只在类光极限达到。

作为比较，在牛顿引力场中，圆轨道满足 $r=M^2/(km'm^2)$，任意正半径处的圆轨道均稳定。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

Solution: The dependence $r = r(t)$ for a particle moving in the Schwarzschild field with an angular momentum $M$ different from zero is obtained in a way analogous to (100.5); in differential form,

$$
\frac {1}{1 - \frac {r _ {g}}{r}} \frac {d r}{c d t} = \frac {m c ^ {2}}{\mathcal {E}} \sqrt {\left(\frac {\mathcal {E}}{m c ^ {2}}\right) ^ {2} - 1 + \frac {r _ {g}}{r} - \frac {M ^ {2}}{m ^ {2} c ^ {2} r ^ {2}} + \frac {M ^ {2} r _ {g}}{m ^ {2} c ^ {2} r ^ {3}}}\tag{1}
$$

(where $m$ is the mass of the particle and $r_g$ the gravitational radius of the body). Equating the integrand in (1) to zero, we get the function $\mathcal{E}(r)$ , which here replaces the potential curve of non-relativistic theory; in Fig. 21 these curves are shown for different values of the angular momentum $M$ .

Fig. 21. [English PDF p. 312]

The radii of the circular orbits and the corresponding energies are determined by the extrema of the curves, where the minima correspond to stable, and the maxima to unstable orbits. For $M > \sqrt{3} mcr_{g}$ , each curve has one minimum and one maximum. As M increases from $\sqrt{3} mcr_{g}$ to $\infty$ the coordinates of the minimum increase from $3r_{g}$ to $\infty$ (and the corresponding energies from $\sqrt{8/9} mc^{2}$ to $mc^{2}$ ); the coordinates of the maximum decrease from $3r_{g}$ to $3r_{g}/2$ (while the corresponding energies go from $\sqrt{8/9} mc^{2}$ to $\infty$ ). For $r < 3r_{g}/2$ there are no circular orbits.

[Source: The Classical Theory of Fields, §100, Problem 1, English PDF pp. 311–312.]

---

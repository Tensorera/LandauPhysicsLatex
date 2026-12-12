## 题面

> [中文第 2 卷 · §99 · 第 1 题 · 原书 PDF 第 345 页 · TeX](../../../../ConvertedLatex%28CN%29/02The%20Classical%20Theory%20of%20Fields/chapters/ch12-ex-s99-problems.tex) / [英文第 2 卷 · §96 · 第 1 题 · 原书 PDF 第 293 页 · TeX](../../../../ConvertedLatex%28EN%29/02The%20Classical%20Theory%20of%20Fields/chapters/ch11-ex-s96-problems.tex)

求绕固定轴作整体匀速旋转、引力质量密度均匀的自引力流体的平衡形状。

## 解答

### 解题思路

流体在共转系中静止，自由表面上的压强为常数，所以该表面必须是引力势与离心势之和的等势面。均匀椭球的内部引力势是坐标的二次函数，可以从与旋转轴同轴的扁椭球入手，把等势条件化成一个半轴比方程。

### 自由表面的平衡条件

取旋转轴为 $z$ 轴，记角速度为 $\Omega$，引力常量为 $k$，质量密度为 $\mu$。在共转系中，单位质量的离心势为 $-\Omega^2(x^2+y^2)/2$。记 $s_\perp^2=x^2+y^2$，静力平衡方程为

$$
\nabla p=-\mu\nabla\Phi_{\rm eff},
\qquad
\Phi_{\rm eff}=\varphi-\frac{\Omega^2}{2}s_\perp^2.
$$

因为 $\mu$ 均匀，$p+\mu\Phi_{\rm eff}$ 在流体内为常量。自由表面上的 $p$ 为常数，因此 $\Phi_{\rm eff}$ 在该表面上也为常数。

设赤道半轴为 $a$，极半轴为 $c\leq a$，椭球面满足

$$
\frac{s_\perp^2}{a^2}+\frac{z^2}{c^2}=1.
$$

均匀椭球的内部引力势略去加法常数后为

$$
\varphi=\pi k\mu a^2c\left(I_a s_\perp^2+I_c z^2\right),
$$

其中

$$
I_a=\int_0^\infty\frac{\mathrm du}{(a^2+u)^2\sqrt{c^2+u}},
\qquad
I_c=\int_0^\infty\frac{\mathrm du}{(a^2+u)(c^2+u)^{3/2}}.
$$

在表面上代入 $z^2=c^2(1-s_\perp^2/a^2)$。从极点到赤道，$s_\perp^2$ 连续变化，因此它在 $\Phi_{\rm eff}$ 中的系数必须为零。于是

$$
\frac{\Omega^2}{2\pi k\mu}
=a^2c\left(I_a-\frac{c^2}{a^2}I_c\right).
$$

满足此式时，有效势的二次部分正比于 $s_\perp^2/a^2+z^2/c^2$，比例系数为 $\pi k\mu a^2c^3 I_c>0$。势从内部向表面升高，压强相应降低。若表面是真空，内部压强为正。这样便构造出轴对称的平衡形状，即麦克劳林扁椭球。

### 积分与半轴比方程

令 $D=a^2-c^2>0$，$\alpha=\arccos(c/a)$。在两个积分中作代换 $v=\sqrt{c^2+u}$，可得

$$
\begin{aligned}
I_a
&=2\int_c^\infty\frac{\mathrm dv}{(v^2+D)^2}
=\frac{\alpha}{D^{3/2}}-\frac{c}{Da^2},\\
I_c
&=\frac{2}{D}\int_c^\infty
\left(\frac{1}{v^2}-\frac{1}{v^2+D}\right)\mathrm dv
=\frac{2}{D}\left(\frac1c-\frac{\alpha}{\sqrt D}\right).
\end{aligned}
$$

代入平衡条件，得到

$$
\boxed{
\frac{\Omega^2}{2\pi k\mu}
=\frac{c(a^2+2c^2)}{(a^2-c^2)^{3/2}}\arccos\frac ca
-\frac{3c^2}{a^2-c^2}.
}
$$

反余弦项的分子必须有因子 $c$，该项才是无量纲量。令 $q=c/a$，把上式右侧记为 $F(q)$。若总质量为 $m$，绕轴角动量的大小为 $M$，则

$$
m=\frac{4\pi}{3}\mu a^3 q,
\qquad
M=\frac25 ma^2\Omega.
$$

消去 $a$ 和 $\Omega$ 后，半轴比满足

$$
\boxed{
F(q)=\frac{25}{6}\left(\frac{4\pi}{3}\right)^{1/3}
\frac{M^2\mu^{1/3}}{k m^{10/3}}q^{4/3}.
}
$$

要判断单调性，可在积分形式中令 $u=a^2 v$，再合并两项，得到

$$
\frac{F(q)}{q^{4/3}}
=q^{-1/3}(1-q^2)
\int_0^\infty\frac{v\,\mathrm dv}{(1+v)^2(q^2+v)^{3/2}}.
$$

在 $0<q<1$ 内，右侧的正因子和积分均随 $q$ 增大而减小。右侧在 $q\to1$ 时趋于零，在 $q\to0$ 时发散。因此，给定 $M$ 时轴对称支上的 $q$ 唯一，且 $M$ 越大，$c/a$ **越小**。$M=0$ 对应球形。若给定的是 $\Omega$，则直接解 $F(q)=\Omega^2/(2\pi k\mu)$。$F$ 在 $0<q<1$ 内为正，在两端都趋于零，因此给定角速度时可能有两个轴对称平衡形状。

### 三轴平衡分支与临界值

表面等势只给出平衡条件。要看轴对称支何时出现三轴分支，可设三个半轴为 $a,b,c$，仍绕 $c$ 轴转动。定义 $a_1=a,\ a_2=b,\ a_3=c$ 及

$$
A_i=abc\int_0^\infty
\frac{\mathrm du}{(a_i^2+u)\Delta(u)},
\qquad
\Delta(u)=\sqrt{(a^2+u)(b^2+u)(c^2+u)},
\qquad
W=\frac{\Omega^2}{2\pi k\mu}.
$$

三个轴端的有效势相等，给出

$$
a^2(A_1-W)=b^2(A_2-W)=c^2A_3.
$$

当 $a\ne b$ 时，用前两个轴端的条件求 $W$，再合并被积函数，可得

$$
W=\frac{a^2A_1-b^2A_2}{a^2-b^2}
=abc\int_0^\infty\frac{u\,\mathrm du}{(a^2+u)(b^2+u)\Delta(u)}.
$$

令 $b\to a$，把这个方程与 $W=A_1-(c^2/a^2)A_3$ 联立，得到三轴支与轴对称支相接处的半轴比 $c/a\simeq0.583$。代入角动量公式得到 $M\simeq0.24\,k^{1/2}m^{5/3}\mu^{-1/6}$。在允许耗散而保持总角动量的稳定性问题中，这是轴对称支对三轴形变的临界点。理想无耗散流体的动力学稳定性还须分析随时间演化的扰动。

沿雅可比三轴平衡支继续增大 $M$，$b/a$ 和 $c/a$ 由上述临界值继续减小。题给材料列出的下一处稳定性临界形状约为 $a:b:c=1:0.43:0.34$，这一临界形状需要另作扰动分析。用这组轴比代入三轴等势条件，并使用 $m=4\pi\mu abc/3$ 和 $M=m(a^2+b^2)\Omega/5$，得到 $M\simeq0.31\,k^{1/2}m^{5/3}\mu^{-1/6}$。按题中角动量的定义，两处临界值分别约为 $0.24$ 和 $0.31$ 乘以同一量纲因子。英文材料中的 $2.89$ 和 $3.84$ 与所列轴比及该定义不相容。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

Solution: The condition of equilibrium is the constancy on the surface of the body of the sum of the gravitational potential and the potential of the centrifugal forces:

$$
\phi - \frac {\Omega^ {2}}{2} (x ^ {2} + y ^ {2}) = \text { const. }
$$

( $\Omega$ is the angular velocity; the axis of rotation is the z axis). The required shape is that of an oblate ellipsoid of rotation. To determine its parameters we substitute (96.13) in the condition of equilibrium, and eliminate $z^{2}$ by using equation (96.10); this gives:

$$
(x ^ {2} + y ^ {2}) \left[ \int_ {0} ^ {\infty} \frac {d s}{(a ^ {2} + s) ^ {2} \sqrt {c ^ {2} + s}} - \frac {\Omega^ {2}}{2 \pi \mu k a ^ {2} c} - \frac {c ^ {2}}{a ^ {2}} \int_ {0} ^ {\infty} \frac {d s}{(a ^ {2} + s) (c ^ {2} + s) ^ {3 / 2}} \right] = \text { const. },
$$

from which it follows that the expression in the square brackets must vanish. Performing the integration, we get the equation

$$
\frac {(a ^ {2} + 2 c ^ {2}) c}{(a ^ {2} - c ^ {2}) ^ {3 / 2}} \cos^ {- 1} \frac {c}{a} - \frac {3 c ^ {2}}{a ^ {2} - c ^ {2}} = \frac {\Omega^ {2}}{2 \pi k \mu} = \frac {2 5}{6} \left(\frac {4 \pi}{3}\right) ^ {1 / 3} \frac {M ^ {2} \mu^ {1 / 3}}{m ^ {1 0 / 3} k} \left(\frac {c}{a}\right) ^ {4 / 3}
$$

$(M=\frac{2}{5}ma^{2}\Omega$ is the angular momentum of the body around the z axis), which determines the

$$
\varphi = - 2 \pi k \mu \left(a ^ {2} - \frac {r ^ {2}}{3}\right).
$$

ratio of the semiaxes c/a for given $\Omega$ or M. The dependence of the ratio c/a on M is single-valued; c/a increases monotonically with increasing M.

However, it turns out that the symmetrical form which we have found is stable (with respect to small perturbations) only for not too large values of $M. \dagger$ The stability is lost for $M = 2.89 k^{1/2} m^{5/3} \mu^{-1/6}$ (when $c/a = 0.58$ ). With further increase of $M$ , the equilibrium shape becomes a general ellipsoid with gradually decreasing values of $b/a$ and $c/a$ (from 1 and from 0.58, respectively). This shape in turn becomes unstable for $M = 3.84 k^{1/2} m^{5/3} \mu^{-1/6}$ (when $a:b:c = 1:0.43:0.34$ ).

Original footnotes

† References to the literature concerning this question can be found in the book by H. Lamb, Hydrodynamics, chap. XII.

[Source: The Classical Theory of Fields, §96, Problem 1, English PDF pp. 293–294.]

---

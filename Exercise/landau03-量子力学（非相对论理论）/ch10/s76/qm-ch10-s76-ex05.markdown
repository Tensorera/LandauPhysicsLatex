## 题面

> [中文第 3 卷 · §76 · 第 5 题 · 原书 PDF 第 280 页 · TeX](../../../../ConvertedLatex%28CN%29/03Quantum%20Mechanics/chapters/ch10-ex-s76-problems.tex) / [英文第 3 卷 · §76 · 第 5 题 · 原书 PDF 第 302 页 · TeX](../../../../ConvertedLatex%28EN%29/03Quantum%20Mechanics/chapters/ch10-ex-s76-problems.tex)

计算力程为 $a$ 的势阱中一个束缚 $s$ 态电子的静电极化率。设无场时的束缚态能量为 $E_0<0$，满足

$$
a\kappa\ll 1,\qquad \kappa=\frac{\sqrt{2m|E_0|}}{\hbar},
$$

其中 $m$ 是电子质量。

## 解答

### 解题思路

用弱电场引起的二阶能移定义极化率。电场沿 $z$ 方向时，一阶波函数修正只有 $p$ 波的角向因子 $\cos\theta$；浅束缚态的主要贡献来自阱外，因此可以用指数尾部直接求出这一修正。

### 用一阶波函数修正计算二阶能移

记电子电荷为 $-q$，其中 $q=|e|$。沿 $+z$ 方向施加均匀电场 $\mathcal E$，电子的微扰势能为 $q\mathcal E z$。设无场哈密顿量和波函数分别为 $H_0$ 和 $\psi_0$。由于 $s$ 态具有偶宇称，$\langle z\rangle_0=0$。将一阶波函数修正写成 $-q\mathcal E u$，便有

$$
(H_0-E_0)u=z\psi_0.
$$

二阶能移和极化率由下式给出

$$
\Delta E^{(2)}
=-q^2\mathcal E^2\langle\psi_0|z|u\rangle
=-\frac12\alpha\mathcal E^2,
\qquad
\alpha=2q^2\langle\psi_0|z|u\rangle.
$$

### 求解阱外响应并积分

在题目采用的浅束缚近似中，归一化主要由尺度为 $\kappa^{-1}$ 的阱外尾部决定。把阱外波函数延拓到整个径向积分区间，得到

$$
\psi_0(r)\simeq \sqrt{\frac{\kappa}{2\pi}}\frac{e^{-\kappa r}}{r},
\qquad
4\pi r^2|\psi_0(r)|^2\,dr=2\kappa e^{-2\kappa r}\,dr.
$$

令 $u=g(r)\psi_0(r)\cos\theta$，其中 $\theta$ 为位置矢量与电场方向的夹角。$\cos\theta$ 是 $l=1$ 的角向本征函数，球面拉普拉斯算符作用于它给出 $-2\cos\theta$。利用阱外的 $(H_0-E_0)\psi_0=0$ 和 $\psi_0'/\psi_0=-\kappa-1/r$，径向方程化为

$$
-\frac{\hbar^2}{2m}
\left(g''-2\kappa g'-\frac{2g}{r^2}\right)=r.
$$

试取 $g=Cr^2$，则 $g''-2g/r^2=0$，剩下的一项给出

$$
g(r)=\frac{m r^2}{2\hbar^2\kappa}.
$$

这个解给出的 $u$ 在无穷远衰减，在延拓后的原点按 $r\cos\theta$ 趋于零。实际有限力程势阱中的响应还须在 $r\sim a$ 与阱内解匹配。这里取通常浅束缚极限的主项，假定阱外尾部主导归一化，而且没有与该 $s$ 态近简并、使偶极响应显著增强的 $p$ 态。若存在这样的近简并，则还需知道相应的能级间隔和偶极矩阵元。

对球对称概率分布，$\langle\cos^2\theta\rangle=1/3$，而径向三阶矩为

$$
\langle r^3\rangle_0
=2\kappa\int_0^\infty r^3e^{-2\kappa r}\,dr
=\frac{3}{4\kappa^3}.
$$

因此浅束缚极限下的极化率为

$$
\boxed{
\alpha\simeq
2q^2\frac{m}{2\hbar^2\kappa}\frac13\frac{3}{4\kappa^3}
=\frac{me^2}{4\hbar^2\kappa^4}
=\frac{e^2}{8|E_0|\kappa^2}
}.
$$

极化率为正，对应电场使此态的能量降低。最后一种写法也显示出极化率具有电荷平方乘长度平方再除以能量的量纲。

## 原始解答

> 英文版未辨出独立解答标记，保留该题原段。 公式和符号可对照上方原页链接核查。

PROBLEM 5. Calculate the polarizability of an electron in a bound $s$ state in a potential well with force range $a$ such that $a\kappa \ll 1$ , with $\kappa = \sqrt{(2m|E_0|) / h}$ and $E_0$ the electron binding energy.

SOLUTION From the condition $a_{K} \ll 1$ , in calculating the matrix element $(z\dot{b})_{00}$ we can neglect the region within the well, and use in all space the wave function

$$
\psi_ {0} = \sqrt [ 1 ]{\frac {\kappa}{2 \pi}} \frac {e ^ {- \kappa r}}{r},
$$

which relates to the region outside the well. (The normalization of this function also uses the condition $a\kappa \ll 1$ ; see §133.) Equation (2) in Problem 4 becomes

$$
\frac {1}{2} f ^ {\prime \prime} - \kappa f ^ {\prime} - \frac {f}{r ^ {2}} = i r,
$$

and its solution satisfying the boundary conditions is $f = -i^{-2}/2\kappa$ . A calculation using formula (1) gives

$$
\alpha = m \epsilon^ {2} / 4 \hbar^ {2} \kappa^ {4}.
$$

Original footnotes

† This result will be derived by a different method in §77.

[Source: Quantum Mechanics, §76, Problem 5, English PDF pp. 302–303.]

---

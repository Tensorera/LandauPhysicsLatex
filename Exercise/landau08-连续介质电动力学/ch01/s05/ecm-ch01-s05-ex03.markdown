## 题面

> [中文第 8 卷 · §5 · 第 3 题 · 原书 PDF 第 59 页 · TeX](../../../../ConvertedLatex%28CN%29/08Electrodynamics%20of%20Continuous%20Media/chapters/ch01-ex-s05-problems.tex) / [英文第 8 卷 · §5 · 第 3 题 · 原书 PDF 第 46 页 · TeX](../../../../ConvertedLatex%28EN%29/08Electrodynamics%20of%20Continuous%20Media/chapters/ch01-ex-s05-problems.tex)

一个半径为 $a$、总电荷为零的导体球被切成两个半球。两半球保持相同电势，并以宽度趋于零的狭缝分开。把它们置于垂直于分界面的均匀外电场 $\mathcal E\hat{\mathbf z}$ 中，求使两半球分离的力。采用高斯单位制。

## 解答

### 解题思路

先求中性导体球在外场中极化后的球面法向电场。这个场随极角变化，须先平方得到局部压力，再将压力的轴向分量在一个半球上积分。

### 求球面法向电场

在等势且缝宽趋于零的极限下，用完整导体球的外部解。以 $+z$ 方向为极轴，记球坐标为 $r,\theta$。均匀外场的电势为 $-\mathcal E r\cos\theta$，具有相同角分布的衰减解正比于 $\cos\theta/r^2$。由球面等势确定其系数，取球面电势为零，得
$$
\varphi(r,\theta)
=-\mathcal E\left(r-\frac{a^3}{r^2}\right)\cos\theta,
\qquad r\ge a.
$$
感应项为偶极项，符合球的总电荷为零。因此球面外侧的法向电场为
$$
E_n=-\left.\partial_r\varphi\right|_{r=a}
=3\mathcal E\cos\theta.
$$

### 求分离力

等势切面之间的电场在零缝宽极限下不给出有限的力。曲面上的静电压力沿外法线，大小为 $E_n^2/(8\pi)$。对上半球积分，
$$
\begin{aligned}
F_z
&=\frac{9\mathcal E^2}{8\pi}
\int_0^{2\pi}\mathrm d\phi
\int_0^{\pi/2}a^2\cos^3\theta\sin\theta\,\mathrm d\theta\\
&=\frac{9a^2\mathcal E^2}{4}\cdot\frac14
=\frac{9}{16}a^2\mathcal E^2.
\end{aligned}
$$
下半球的法向场符号相反，压力仍沿外法线，因而它受到同样大小、方向沿 $-z$ 的力。每个半球所受的分离力大小为
$$
\boxed{F=\frac{9}{16}a^2\mathcal E^2.}
$$

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. As in Problem 2, except that the field on the surface of the sphere is $E = 3\mathfrak{E}\cos \theta (\S 3,\text{Problem 1})$ . The required force is $F = 9a^{2}\mathfrak{E}^{2} / 16$ .

<!-- Source footnote, PDF p. 46 -->
$\dagger$ In Problems 2 and 3 we assume that the hemispheres are at the same potential.

---

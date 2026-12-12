## 题面

> [中文第 8 卷 · §5 · 第 2 题 · 原书 PDF 第 59 页 · TeX](../../../../ConvertedLatex%28CN%29/08Electrodynamics%20of%20Continuous%20Media/chapters/ch01-ex-s05-problems.tex) / [英文第 8 卷 · §5 · 第 2 题 · 原书 PDF 第 46 页 · TeX](../../../../ConvertedLatex%28EN%29/08Electrodynamics%20of%20Continuous%20Media/chapters/ch01-ex-s05-problems.tex)

一个带电导体球被切成两个半球。设球半径为 $a$，总电荷为 $e$，两半球保持相同电势，并以宽度趋于零的狭缝分开。求两半球间的相互斥力。采用高斯单位制。

## 解答

### 解题思路

静电场在导体表面产生沿外法线的压力 $E_n^2/(8\pi)$。对一个半球积分时，只需取压力在垂直于分界面的方向上的分量，并在等势的零缝宽极限下使用球面的电场。

### 积分求半球的轴向受力

取分界面为 $z=0$，对上半球计算。等势狭缝的宽度趋于零时，外部电场趋于完整导体球的电场，球外表面的法向场为 $E_n=e/a^2$。两切面等势，极限中狭缝内部场为零，切面不贡献有限的压力。缝口场的扰动局限在宽度趋于零的边缘区域，其积分贡献也趋于零。

设 $\theta$ 是球面外法线与 $+z$ 方向的夹角，则轴向压力分量为 $E_n^2\cos\theta/(8\pi)$。对上半球曲面作积分，得到
$$
F_z=\frac{e^2}{8\pi a^4}\,
2\pi a^2\int_0^{\pi/2}\cos\theta\sin\theta\,\mathrm d\theta
=\frac{e^2}{8a^2}.
$$
因此相互斥力的大小为
$$
\boxed{F=\frac{e^2}{8a^2}.}
$$
上半球受到沿 $+z$ 的力，下半球受到沿 $-z$ 的力。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. We imagine the hemispheres separated by an infinitely narrow slit, and determine the force F on each of them by integrating over the surface the force $(E^{2}/8\pi)\cos\theta$ , which is the component of (5.1) in a direction perpendicular to the plane of separation of the hemispheres. In the slit E=0, and on the outer surface $E=e/a^{2}$ , where a is the radius of the sphere and e the total charge on it. The result is $F=e^{2}/8a^{2}$ .

<!-- Source footnote, PDF p. 46 -->
$\dagger$ In Problems 2 and 3 we assume that the hemispheres are at the same potential.

---

## 题面

> [中文第 2 卷 · §78 · 第 1 题 · 原书 PDF 第 256 页 · TeX](../../../../ConvertedLatex%28CN%29/02The%20Classical%20Theory%20of%20Fields/chapters/ch09-ex-s78-problems.tex) / [英文第 2 卷 · §78 · 第 1 题 · 原书 PDF 第 229 页 · TeX](../../../../ConvertedLatex%28EN%29/02The%20Classical%20Theory%20of%20Fields/chapters/ch09-ex-s78-problems.tex)

一个椭圆偏振平面波被自由电荷散射，求散射的有效截面。采用高斯单位制和本节的经典弱波近似，在电荷平均静止的参考系中计算。可将电荷处的入射电场写成 $\boldsymbol E=\boldsymbol A\cos(\omega t+\alpha)+\boldsymbol B\sin(\omega t+\alpha)$，其中 $\boldsymbol A$ 和 $\boldsymbol B$ 沿偏振椭圆的两条主轴，相互垂直。

## 解答

### 解题思路

散射到某一方向的功率取决于电荷加速度垂直于该方向的分量。把偏振椭圆的两个正交分量分别投影，作周期平均，再除以入射波的平均能流。

### 求微分截面和总截面

设电荷和质量分别为 $e$、$m$，散射方向为单位矢量 $\boldsymbol n'$，立体角元为 $d\Omega$。在弱波的非相对论响应下，电荷的加速度为 $\boldsymbol w=e\boldsymbol E/m$，因此偶极辐射的平均角功率为

$$
\frac{dP}{d\Omega}
=\frac{e^2}{4\pi c^3}\left\langle|\boldsymbol w\times\boldsymbol n'|^2\right\rangle
=\frac{e^4}{8\pi m^2c^3}
\left(|\boldsymbol A\times\boldsymbol n'|^2+|\boldsymbol B\times\boldsymbol n'|^2\right).
$$

这里 $\langle\cos^2(\omega t+\alpha)\rangle=\langle\sin^2(\omega t+\alpha)\rangle=1/2$，混合项的平均为零。入射波的平均坡印廷能流为

$$
\langle S\rangle
=\frac{c}{4\pi}\langle|\boldsymbol E|^2\rangle
=\frac{c}{8\pi}(A^2+B^2),
$$

其中 $A=|\boldsymbol A|$、$B=|\boldsymbol B|$。两式相除得

$$
\boxed{
d\sigma=
\left(\frac{e^2}{mc^2}\right)^2
\frac{|\boldsymbol A\times\boldsymbol n'|^2
+|\boldsymbol B\times\boldsymbol n'|^2}{A^2+B^2}\,d\Omega.
}
$$

分母的加号来自入射能流中两分量均方值之和。令 $B=0$，即得线偏振的 $\sin^2\theta$ 角分布，其中 $\theta$ 是散射方向与 $\boldsymbol A$ 的夹角。对任意固定矢量 $\boldsymbol a$，都有 $\int|\boldsymbol a\times\boldsymbol n'|^2d\Omega=(8\pi/3)|\boldsymbol a|^2$，所以总截面为

$$
\boxed{\sigma=\frac{8\pi}{3}\left(\frac{e^2}{mc^2}\right)^2.}
$$

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

Solution: The field of the wave has the form $\mathbf{E} = \mathbf{A}\cos (\omega t + \alpha) + \mathbf{B}\sin (\omega t + \alpha)$ , where $\mathbf{A}$ and $\mathbf{B}$ are mutually perpendicular vectors (see § 48). By a derivation similar to the one in the text, we find

$$
d \sigma = \left(\frac {e ^ {2}}{m c ^ {2}}\right) ^ {2} \frac {(\mathbf {A} \times \mathbf {n}) ^ {2} + (\mathbf {B} \times \mathbf {n}) ^ {2}}{A ^ {2} + B ^ {2}} d o.
$$

[Source: The Classical Theory of Fields, §78, Problem 1, English PDF p. 229.]

---

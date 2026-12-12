## 题面

> [中文第 2 卷 · §76 · 第 1 题 · 原书 PDF 第 249 页 · TeX](../../../../ConvertedLatex%28CN%29/02The%20Classical%20Theory%20of%20Fields/chapters/ch09-ex-s76-problems.tex) / [英文第 2 卷 · §76 · 第 1 题 · 原书 PDF 第 223 页 · TeX](../../../../ConvertedLatex%28EN%29/02The%20Classical%20Theory%20of%20Fields/chapters/ch09-ex-s76-problems.tex)

一个质量为 $m$、电荷为 $e$ 的粒子经过磁偶极子 $\boldsymbol{\mathfrak m}$ 的磁场。粒子的飞越轨迹与磁偶极矩共面。求粒子通过磁场后所能具有的极限能量。采用高斯单位制，在本节的极端相对论、近似直线飞越条件下计算。

## 解答

### 解题思路

极端相对论粒子在磁场中的辐射损失率正比于能量的平方，所以沿轨迹累加的是能量倒数的增量。先求磁场垂直于运动方向的分量，再对它的平方作全程积分，就能取入射能量趋于无穷大的极限。

### 从辐射损失得到极限能量

取磁偶极子为原点，令粒子沿 $x$ 轴正向飞越，轨迹近似为 $y=0$、$z=\rho$，其中 $\rho>0$ 是碰撞参数。以 $\varphi$ 表示偶极矩与 $z$ 轴的夹角，写成

$$
\boldsymbol{\mathfrak m}
=\mathfrak m(\sin\varphi,0,\cos\varphi),
\qquad \mathfrak m=|\boldsymbol{\mathfrak m}|.
$$

设粒子能量为 $\mathcal E=\gamma mc^2$。在纯磁场中，横向洛伦兹力的大小为 $|e|vH_\perp/c$，横向加速度大小为 $|e|vH_\perp/(\gamma mc)$。代入相对论横向加速度的辐射功率公式，并取 $v\simeq c$，得到本节能损公式

$$
\frac{d\mathcal E}{dt}
\simeq -\frac{2e^4}{3m^2c^3}\gamma^2 H_\perp^2,
\qquad
\frac{d}{dx}\frac{1}{\mathcal E}
\simeq \frac{2e^4}{3m^4c^8}H_\perp^2.
$$

于是出射能量满足

$$
\frac{1}{\mathcal E_{\mathrm{out}}}
=\frac{1}{\mathcal E_{\mathrm{in}}}
+\frac{2e^4}{3m^4c^8}\int_{-\infty}^{\infty}H_\perp^2\,dx.
$$

令 $\mathcal E_{\mathrm{in}}\to\infty$，右边的积分项就是极限能量 $\mathcal E_{\mathrm{cr}}$ 的倒数。这个极限的计算以主要辐射区内仍可采用极端相对论和小偏转近似为前提。

### 计算沿轨迹的磁场积分

在偶极子外部，令 $\boldsymbol r=(x,0,\rho)$、$r=|\boldsymbol r|$，磁场为

$$
\boldsymbol H
=\frac{3(\boldsymbol{\mathfrak m}\cdot\boldsymbol r)\boldsymbol r
-r^2\boldsymbol{\mathfrak m}}{r^5}.
$$

因此 $H_y=0$，且

$$
H_z=\mathfrak m\,
\frac{(2\rho^2-x^2)\cos\varphi+3\rho x\sin\varphi}
{(\rho^2+x^2)^{5/2}},
\qquad H_\perp^2=H_z^2.
$$

第一项关于 $x$ 为偶函数，第二项为奇函数，平方后的交叉项在全程积分中消失。令 $s=x/\rho$，有

$$
\int_{-\infty}^{\infty}H_z^2\,dx
=\frac{\mathfrak m^2}{\rho^5}
\int_{-\infty}^{\infty}
\frac{(4-4s^2+s^4)\cos^2\varphi+9s^2\sin^2\varphi}
{(1+s^2)^5}\,ds.
$$

用 $s=\tan a$ 可将所需积分化为三角函数幂的积分，得到

$$
\int_{-\infty}^{\infty}
\frac{(1,s^2,s^4)}{(1+s^2)^5}\,ds
=\frac{\pi}{128}(35,5,3).
$$

故磁场平方的积分为 $\pi\mathfrak m^2(123\cos^2\varphi+45\sin^2\varphi)/(128\rho^5)$，最终得到

$$
\boxed{
\frac{1}{\mathcal E_{\mathrm{cr}}}
=\frac{\pi\mathfrak m^2}{64m^2c^4\rho^5}
\left(\frac{e^2}{mc^2}\right)^2
\bigl(15+26\cos^2\varphi\bigr).
}
$$

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

Solution: We choose the plane passing through the vector m and the direction of motion as the XZ plane, where the particle moves parallel to the X axis at a distance $\varrho$ from it. For the transverse components of the field of the magnetic dipole we have (see 44.4):

$$
\begin{array}{l} {H _ {y} = 0,} \\ {H _ {z} = \frac {3 (\mathfrak {m} \cdot \mathbf {r}) _ {z} - \mathfrak {m} _ {z} r ^ {2}}{r ^ {5}} = \frac {\mathfrak {m}}{(\varrho^ {2} + x ^ {2}) ^ {5 / 2}}   \{3 (\varrho \cos \phi + x \sin \phi) \varrho - (\varrho^ {2} + x ^ {2}) \cos \phi \}} \end{array}
$$

$(\phi$ is the angle between $\mathfrak{m}$ and the $Z$ axis). Substituting in (76.6) and performing the integration, we obtain

$$
\frac {1}{\mathcal {E} _ {\mathrm{crit}}} = \frac {\mathfrak {m} ^ {2} \pi}{6 4 \mathrm{m} ^ {2} c ^ {4} \varrho^ {5}} \left(\frac {e ^ {2}}{m c ^ {2}}\right) ^ {2} (1 5 + 2 6 \cos^ {2} \phi).
$$

[Source: The Classical Theory of Fields, §76, Problem 1, English PDF p. 223.]

---

## 题面

> [中文第 8 卷 · §41 · 第 1 题 · 原书 PDF 第 199 页 · TeX](../../../../ConvertedLatex%28CN%29/08Electrodynamics%20of%20Continuous%20Media/chapters/ch05-ex-s41-problems.tex) / [英文第 8 卷 · §41 · 第 1 题 · 原书 PDF 第 157 页 · TeX](../../../../ConvertedLatex%28EN%29/08Electrodynamics%20of%20Continuous%20Media/chapters/ch05-ex-s41-problems.tex)

一个单轴铁磁晶体呈旋转椭球形，易磁化轴与椭球的旋转轴重合。把它放在均匀外磁场 $\boldsymbol{\mathfrak H}$ 中。采用高斯单位制，求晶体具有磁畴结构时外场的取值范围。

## 解答

### 解题思路

外场的横向分量使两个磁畴的磁化朝同一横向倾斜，纵向分量则可以由两个磁畴改变体积分数来响应。先求外场所要求的平均磁化，再检验它能否由两个体积分数都为正的磁畴实现。

### 两种磁畴能够实现的平均磁化

取 $z$ 轴沿易磁化轴，$x$ 轴沿外场的横向分量。记 $M$ 为畴内自发磁化的大小，$\beta>0$ 为单轴各向异性系数，各向异性能密度取为 $\beta(M_x^2+M_y^2)/2$。在忽略畴壁能和畴尺度漏磁场的近似下，椭球体的宏观去磁能由平均磁化 $\overline{\boldsymbol M}$ 决定。记 $n$ 为沿 $z$ 轴的去磁因子，横向去磁因子为 $n_x=(1-n)/2$，这些因子按三轴之和为 $1$ 归一化。

对给定的 $\overline M_x$，各畴具有同一个 $M_x=\overline M_x$、$M_y=0$ 时，平均各向异性能达到下限 $\beta\overline M_x^{\,2}/2$，因为平方的平均值不小于平均值的平方。此时两种磁畴的纵向磁化为

$$
M_z^{(\pm)}=\pm\sqrt{M^2-\overline M_x^{\,2}}.
$$

改变两畴的体积分数，就可实现这两个值之间的任意平均纵向磁化。两种磁畴都存在时必须有

$$
|\overline M_z|<\sqrt{M^2-\overline M_x^{\,2}}.
$$

### 用外场表示共存条件

在能够由两畴实现的区域内，单位体积的能量可写成

$$
f=\frac{\beta}{2}\overline M_x^{\,2}
+2\pi n_x\overline M_x^{\,2}
+2\pi n\overline M_z^{\,2}
-\mathfrak H_x\overline M_x-\mathfrak H_z\overline M_z.
$$

对两个平均分量分别取驻值，得到

$$
\overline M_x=\frac{\mathfrak H_x}{\beta+2\pi(1-n)},
\qquad
\overline M_z=\frac{\mathfrak H_z}{4\pi n}.
$$

这等价于椭球内部平均场满足 $H_z=\mathfrak H_z-4\pi n\overline M_z=0$，且 $H_x=\beta\overline M_x$。前一个条件表示在两畴共存时，改变体积分数可使轴向内场为零。代入两畴共存的严格不等式，得到

$$
\boxed{
\frac{\mathfrak H_z^2}{(4\pi n)^2}
+\frac{\mathfrak H_x^2}{[\beta+2\pi(1-n)]^2}
<M^2.
}
$$

这里 $\mathfrak H_x$ 是外场垂直于旋转轴的分量大小。中间的共存条件必须限制 $|\overline M_z|$，因此也限制 $|\overline B_z|=4\pi|\overline M_z|$，以涵盖正、负两个外场方向。在等号处，一个磁畴的体积分数降为零，或在纯横场下两个磁化方向合为同一个。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. According to the general properties of an ellipsoid in a uniform external field (§8), the induction $\overline{\mathbf{B}}$ and field $\overline{\mathbf{H}} (= \mathbf{H})$ averaged over the domain structure are related to $\mathfrak{H}$ by

$$
n \overline {{B}} _ {z} + (1 - n) H _ {z} = \mathfrak {H} _ {z}, \frac {1}{2} (1 - n) \overline {{B}} _ {x} + \frac {1}{2} (1 + n) H _ {x} = \mathfrak {H} _ {x},
$$

where $n$ is the demagnetizing factor in the direction of the axis of revolution (taken as the $z$ -axis). Putting $H_{z} = 0$ and using formulae (41.7), we obtain

$$
H _ {x} = \frac {\mathfrak {H} _ {x}}{1 + 2 \pi (1 - n) / \beta}, \quad \overline {{B}} _ {z} = \frac {\mathfrak {H} _ {z}}{n} <   4 \pi \sqrt {\left(M ^ {2} - \frac {H _ {x} {} ^ {2}}{\beta^ {2}}\right)}.
$$

Elimination of $H_{x}$ gives the required inequality

$$
\frac {\mathfrak {H} _ {z} ^ {2}}{(4 \pi n) ^ {2}} + \frac {\mathfrak {H} _ {x} ^ {2}}{[ \beta + 2 \pi (1 - n) ] ^ {2}} <   M ^ {2}
$$

for the range in which there is a domain structure.

---

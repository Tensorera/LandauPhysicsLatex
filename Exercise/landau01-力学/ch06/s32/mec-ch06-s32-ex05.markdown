## 题面

> [中文第 1 卷 · §32 · 第 5 题 · 原书 PDF 第 119 页 · TeX](../../../../ConvertedLatex%28CN%29/01Mechanics/chapters/ch06-ex-s32-problems.tex) / [英文第 1 卷 · §32 · 第 5 题 · 原书 PDF 第 130 页 · TeX](../../../../ConvertedLatex%28EN%29/01Mechanics/chapters/ch06-ex-s32-problems.tex)

试求半径为 $R$ 的圆柱在平面上滚动时的动能。圆柱的质量分布使得一条惯量主轴与圆柱的几何轴平行，相距 $a$。圆柱对这条惯量主轴的转动惯量为 $I$。截面几何见图 40。

## 解答

### 解题思路

无滑动滚动时，接触线上的点瞬时静止。求出质心到接触线的距离，再用平行轴定理求圆柱对这条瞬时转轴的转动惯量。

### 接触线与质心的距离

在垂直于圆柱轴的截面内，记几何轴、过质心的惯量主轴和接触线的投影分别为 $C,G,P$。则 $|GC|=a$，$|PC|=R$。令 $\varphi$ 为从 $\overrightarrow{PC}$ 到 $\overrightarrow{GC}$ 的有向角。$\overrightarrow{PC}$ 沿平面法线，在水平面上即竖直向上。按此约定，$\varphi=0$ 时偏心质心位于几何轴下方。由于 $\overrightarrow{PG}=\overrightarrow{PC}-\overrightarrow{GC}$，有

$$
|PG|^2=R^2+a^2-2aR\cos\varphi.
$$

在固定平面上纯滚动时，圆柱瞬时绕接触线转动，角速率为 $|\dot\varphi|$。两条轴平行，由平行轴定理，圆柱对接触线的转动惯量为 $I+\mu|PG|^2$，其中 $\mu$ 为圆柱质量。因此

$$
\boxed{T=\frac12\left[I+\mu(R^2+a^2-2aR\cos\varphi)\right]\dot\varphi^2}.
$$

当 $a=0$ 时，可用任一随圆柱转动的截面标线定义转角。上式化为 $T=\tfrac12(I+\mu R^2)\dot\varphi^2$，其中质心速率为 $R|\dot\varphi|$。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. Let $\phi$ be the angle between the vertical and a line from the centre of mass perpendicular to the axis of the cylinder (Fig. 40). The motion of the cylinder at any instant

FIG. 40 [English PDF p. 130]

may be regarded as a pure rotation about an instantaneous axis which coincides with the line where the cylinder touches the plane. The angular velocity of this rotation is $\phi$ , since the angular velocity of rotation about all parallel axes is the same. The centre of mass is at a distance $\sqrt{(a^2 + R^2 - 2aR}\cos \phi$ from the instantaneous axis, and its velocity is therefore $V = \phi \sqrt{(a^2 + R^2 - 2aR}\cos \phi$ . The total kinetic energy is

$$
T = \frac {1}{2} \mu (a ^ {2} + R ^ {2} - 2 a R \cos \phi) \phi^ {2} + \frac {1}{2} I \phi^ {2}.
$$

[Source: Mechanics, §32, Problem 5, English PDF p. 130.]

---

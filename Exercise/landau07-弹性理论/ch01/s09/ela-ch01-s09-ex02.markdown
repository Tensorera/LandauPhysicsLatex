## 题面

> [中文第 7 卷 · §9 · 第 2 题 · 原书 PDF 第 48 页 · TeX](../../../../ConvertedLatex%28CN%29/07Theory%20of%20Elasticity/chapters/ch01-ex-s09-problems.tex) / [英文第 7 卷 · §9 · 第 2 题 · 原书 PDF 第 46 页 · TeX](../../../../ConvertedLatex%28EN%29/07Theory%20of%20Elasticity/chapters/ch01-ex-s09-problems.tex)

半径分别为 $R$ 和 $R'$ 的两个平行圆柱沿母线相互挤压。设每单位轴向长度上的挤压力为 $F$。试确定接触区域的大小以及接触压强的分布。

## 解答

### 解题思路

线接触可看成赫兹椭圆接触沿圆柱轴向无限拉长的极限。横向压强保留半椭圆形，按单位长度的总力即可确定其幅值。再令弹性位移恰好补偿两圆柱表面的横向间隙，就能求出接触带的宽度。

### 压强形状与总力

令 $y$ 沿圆柱轴线，$x$ 沿接触带的宽度方向，$x=0$ 为带的中心，$a$ 为接触带半宽。在远离端部的区域，取赫兹椭圆轴向半轴 $b$ 满足 $b/a\to\infty$，横向压强为

$$
P_z(x)=P_0\sqrt{1-\frac{x^2}{a^2}},\qquad |x|\le a.
$$

在接触带外 $P_z=0$。横截面上的压强积分应等于单位轴向长度上的挤压力，

$$
F=\int_{-a}^a P_z(x)\,\mathrm dx=\frac{\pi aP_0}{2}.
$$

因此

$$
\boxed{P_z(x)=\frac{2F}{\pi a}\sqrt{1-\frac{x^2}{a^2}}\qquad(|x|\le a).}
$$

### 由表面曲率和弹性位移求接触宽度

令

$$
D=\frac{3}{4}\left(\frac{1-\sigma^2}{E}+\frac{1-\sigma'^2}{E'}\right),
$$

其中 $E,E'$ 和 $\sigma,\sigma'$ 分别是两个圆柱的杨氏模量和泊松比。两未变形表面在接触线附近的间隙为 $Ax^2$，其中

$$
A=\frac12\left(\frac1R+\frac1{R'}\right).
$$

沿 $y$ 方向两表面的曲率均为零，所以间隙没有轴向的二次项。设 $w(x)$ 为两个表面因受压向各自材料内部退让的位移之和。在 $|x|<a$ 内相容条件为 $w(x)+Ax^2=\text{常数}$，即 $w'(x)=-2Ax$。

弹性半空间表面的法向点力位移核为 $(1-\sigma^2)/(\pi E)$ 乘以两点距离的倒数。将两圆柱的位移核相加，再沿轴向积分，可直接得到线接触的位移斜率。具体地，对横向坐标为 $s$ 的压力条，若先把轴向积分截在 $-L$ 到 $L$，积分因子为

$$
\int_{-L}^L\frac{\mathrm dy}{\sqrt{(x-s)^2+y^2}}
=2\operatorname{arsinh}\frac{L}{|x-s|}
\ \longrightarrow\ 2\ln(2L)-2\ln|x-s|.
$$

其中随 $L$ 增大的项与 $x$ 无关，求导后消失。用 $\operatorname{PV}$ 表示柯西主值，得到

$$
w'(x)=-\frac{8D}{3\pi}\operatorname{PV}\int_{-a}^a\frac{P_z(s)}{x-s}\,\mathrm ds.
$$

对 $|x|<a$，将半椭圆积分的被积函数拆为

$$
\frac{\sqrt{a^2-s^2}}{x-s}
=\frac{a^2-x^2}{(x-s)\sqrt{a^2-s^2}}
+\frac{x+s}{\sqrt{a^2-s^2}}.
$$

第一项的主值积分为零，可用 $s=a\cos\theta$ 将其化为 $\operatorname{PV}\int_0^\pi \mathrm d\theta/(x-a\cos\theta)=0$。第二项中的 $s$ 项为奇函数，剩下的积分为 $\pi x$。代入 $P_z(s)=2F\sqrt{a^2-s^2}/(\pi a^2)$，便有

$$
w'(x)=-\frac{16DF}{3\pi a^2}x,
\qquad
A=\frac{8DF}{3\pi a^2}.
$$

用椭圆接触极限计算同一个曲率系数时，中英文材料中的积分分母都把 $\sqrt{\xi}$ 写成了 $\xi$。正确的积分为

$$
A=\frac{4DF}{3\pi}\int_0^\infty
\frac{\mathrm d\xi}{(a^2+\xi)^{3/2}\sqrt{\xi}}
=\frac{4DF}{3\pi}\frac{2}{a^2}.
$$

这里用 $\xi=a^2t^2$ 即可积分。若分母使用 $\xi$，积分会在下限对数发散。

联立几何曲率和弹性位移给出的 $A$，得到接触带的半宽和全宽

$$
\boxed{
a=\sqrt{\frac{16DF}{3\pi}\frac{RR'}{R+R'}},
\qquad \text{全宽}=2a.
}
$$

这一结果适用于接触带远离圆柱端部、且 $a$ 远小于两圆柱半径的区域。压强在带中心达到 $2F/(\pi a)$，在两侧边缘降为零。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. In this case the region of contact is a narrow strip along the length of the cylinders. Its width 2a and the pressure distribution across it can be found from the formulae in the text by going to the limit $b/a \to \infty$ . The pressure distribution will be of the form $P_{2}(x) = \text{constant} \times \sqrt{(1 - x^{2}/a^{2})}$ , where x is the co-ordinate across the strip; normalising the pressure to give a force F per unit length, we obtain

$$
P _ {z} (x) = \frac {2 F}{\pi a} \sqrt {\left(1 - \frac {x ^ {2}}{a ^ {2}}\right)}.
$$

Substituting this expression in (9.7) and effecting the integration by means of (9.8), we have

$$
A = \frac {4 D F}{3 \pi} \int_ {0} ^ {\infty} \frac {\mathrm{d} \xi}{(a ^ {2} + \xi) ^ {3 / 2} \xi} = \frac {8 D F}{3 \pi a ^ {2}}.
$$

One of the radii of curvature of a cylindrical surface is infinite, and the other is the radius of the cylinder; in this case, therefore, $A = 1/2R + 1/2R'$ , B = 0. We have finally for the width of the region of contact

$$
a = \sqrt {\left(\frac {1 6 D F}{3 \pi} \cdot \frac {R R ^ {\prime}}{R + R ^ {\prime}}\right)}.
$$

---

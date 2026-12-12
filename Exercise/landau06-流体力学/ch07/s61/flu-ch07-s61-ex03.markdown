## 题面

> [中文第 6 卷 · §61 · 第 3 题 · 原书 PDF 第 285 页 · TeX](../../../../ConvertedLatex%28CN%29/06Fluid%20Mechanics/chapters/ch07-ex-s61-problems.tex) / [英文第 6 卷 · §61 · 第 3 题 · 原书 PDF 第 255 页 · TeX](../../../../ConvertedLatex%28EN%29/06Fluid%20Mechanics/chapters/ch07-ex-s61-problems.tex)

液体在重力作用下沿两块竖直平行平板之间的间隙上升。求液体自由面的形状（图 43）。两板间距为 $d$，液体与两板的接触角均为 $\theta$，从液体一侧量取。远离平板处的自由面是水平的。

![原书图 43](<../../../../ConvertedLatex(CN)/06Fluid Mechanics/images/p0285-2227.jpg>)

## 解答

### 解题思路

液面越高，液面下方的液体压强越低，因而可用拉普拉斯压强差把液面曲率写成高度的函数。先求这个曲率方程的一次积分，再用两板中央的水平切线和板面上的接触角确定板间液面。

### 平衡方程与边界条件

取两板正中央为 $x=0$，两板位于 $x=\pm d/2$。$z$ 轴竖直向上，远处的平液面为 $z=0$。沿板面水平方向 $y$ 没有变化，故自由面只有一个非零主曲率。设液体密度为 $\rho$，表面张力系数为 $\alpha$，重力加速度为 $g$，定义长度 $a=\sqrt{2\alpha/(\rho g)}$。

远处的平液面确定了静水压强的基准。设气相压强为 $p_{\mathrm a}$，则高度 $z$ 处的液体压强为 $p_{\mathrm a}-\rho gz$。取从液体指向气体的法线，拉普拉斯公式给出

$$
-\rho gz=-\alpha\frac{z''}{(1+z'^2)^{3/2}},
$$

其中撇号表示对 $x$ 求导。利用

$$
\frac{\mathrm d}{\mathrm dx}\frac{1}{\sqrt{1+z'^2}}
=-\frac{z'z''}{(1+z'^2)^{3/2}}
=-\frac{\rho g}{\alpha}zz',
$$

得到一次积分

$$
\frac{1}{\sqrt{1+z'^2}}=A-\frac{z^2}{a^2}.
$$

板间与板外的自由面分别止于板的不同侧面，因此可以有不同的壁面高度和积分常数 $A$。

### 两板之间的液面

题设为毛细上升，取 $0\leq\theta<\pi/2$。由对称性，在 $x=0$ 处有 $z'=0$。在右板内侧 $x=d/2$ 处，液面向壁上升，故 $z'=\cot\theta$。接触角规定的是切线斜率，英文对照中的 $z''=\cot\theta$ 应为 $z'=\cot\theta$。完全润湿时，壁面切线竖直，以下边界条件按 $\theta\to0$ 的极限理解。中央高度 $z_0$ 和壁面高度 $z_1$ 分别为

$$
z_0=a\sqrt{A-1},
\qquad
z_1=a\sqrt{A-\sin\theta}.
$$

令 $\xi$ 为右半段液面的切线与水平面的夹角，即 $z'=\tan\xi$。一次积分给出

$$
z=a\sqrt{A-\cos\xi},
\qquad
\frac{\mathrm dz}{\mathrm d\xi}
=\frac{a\sin\xi}{2\sqrt{A-\cos\xi}}.
$$

由 $\mathrm dx/\mathrm dz=\cot\xi$，从中央积分到任意一点，得到参数形式

$$
x(\xi)=\frac a2\int_0^\xi
\frac{\cos u}{\sqrt{A-\cos u}}\,\mathrm du,
\qquad
z(\xi)=a\sqrt{A-\cos\xi},
\qquad
0\leq\xi\leq\frac{\pi}{2}-\theta.
$$

左半段由 $z(-x)=z(x)$ 给出。这里积分上限是切线角 $\xi$，而给定材料中的 $a\sqrt{A-\cos\xi}$ 是高度。令右端 $x=d/2$，便得到决定 $A$ 的方程

$$
d=a\int_0^{\pi/2-\theta}
\frac{\cos u}{\sqrt{A-\cos u}}\,\mathrm du.
$$

这是椭圆积分。对固定的 $\theta<\pi/2$，右端随 $A>1$ 增大而严格减小，在 $A\to1^+$ 时趋于无穷，在 $A\to\infty$ 时趋于零。因此给定 $d>0$ 后，板间液面的 $A$ 唯一确定。若 $\theta=\pi/2$，水平液面 $z=0$ 已满足两侧的接触角条件。

### 板外液面与窄缝极限

在右板外侧，远场条件 $z,z'\to0$ 给出 $A=1$。液面从壁面向外下降，故壁面斜率为 $-\cot\theta$，板外壁面高度为 $h_{\mathrm{out}}=a\sqrt{1-\sin\theta}$。取一次积分的下降分支，得到板外轮廓

$$
x-\frac d2
=\int_z^{h_{\mathrm{out}}}
\frac{1-s^2/a^2}{\sqrt{1-(1-s^2/a^2)^2}}\,\mathrm ds,
\qquad x\geq\frac d2.
$$

当 $z\to0^+$ 时积分发散，所以液面在无穷远处趋于水平基准面。左板外侧由对称性得到。

对固定的 $\theta<\pi/2$，当 $d/a\to0$ 时，板间的 $A\to\infty$。在间距方程中以 $\sqrt A$ 近似分母，便有

$$
d\simeq \frac{a}{\sqrt A}\cos\theta,
\qquad
z_0\simeq z_1\simeq a\sqrt A
\simeq\frac{a^2}{d}\cos\theta
=\frac{2\alpha\cos\theta}{\rho gd}.
$$

也可直接对窄缝内的液柱作竖直受力平衡。按沿板方向的单位长度计，两条接触线的向上拉力共为 $2\alpha\cos\theta$，与高度近似均匀的上升液柱重量 $\rho gd\,z_0$ 平衡。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. We take the yz-plane half-way between the two plates, and the xy-plane to coincide with the fluid surface far from the plates. In equation (1) of Problem 2, which gives the condition of equilibrium and is therefore valid everywhere on the surface of the fluid (both between the plates and elsewhere), the conditions at $x = \infty$ again give the constant as zero. In the integral (2), the constant $A$ is now different according as $|x| > \frac{1}{2} d$ or $|x| < \frac{1}{2} d$ (the function $z(x)$ having a discontinuity for $|x| = \frac{1}{2} d$ ). For the space between the plates, the conditions are $z' = 0$ for $x = 0$ and $z'' = \cot \theta$ for $x = \frac{1}{2} d$ , where $\theta$ is the angle of contact. According to (2) we have for the heights $z_0 = z(0)$ and $z_1 = z(\frac{1}{2} d)$ : $z_0 = a\sqrt{(A - 1)}$ , $z_1 = a\sqrt{(A - \sin \theta)}$ . Integrating (2), we obtain

$$
x = \int_ {z _ {0}} ^ {z} \frac {(A - z ^ {2} / a ^ {2}) \mathrm{d} z}{\sqrt {[ 1 - (A - z ^ {2} / a ^ {2}) ^ {2} ]}} = \frac {1}{2} a \int_ {0} ^ {a \sqrt {(A - \cos \xi)}} \frac {\cos \xi \mathrm{d} \xi}{\sqrt {(A - \cos \xi)}},
$$

where $\xi$ is a new variable related to $z$ by $z = a\sqrt{(A - \cos\xi)}$ . This is an elliptic integral, and cannot be expressed in terms of elementary functions. The constant $A$ is found from the condition that $z = z_{1}$ for $x = \frac{1}{2} d$ , or

$$
d = a \int_ {0} ^ {\frac {1}{2} \pi - \theta} \frac {\cos \xi d \xi}{\sqrt {(A - \cos \xi)}}.
$$

The formulae obtained above give the shape of the fluid surface in the space between the plates. As $d \to 0$ , $A$ tends to infinity. Hence we have for $d \ll a$

$$
d \cong \frac {a}{\sqrt {A}} \int_ {0} ^ {\frac {1}{2} \pi - \theta} \cos \xi d \xi = \frac {a}{\sqrt {A}} \cos \theta ,
$$

or $A = (a^2 / d^2) \cos^2 \theta$ . The height to which the fluid rises is $z_0 \cong z_1 \cong (a^2 / d) \cos \theta$ ; this formula can also be obtained directly, of course.

---

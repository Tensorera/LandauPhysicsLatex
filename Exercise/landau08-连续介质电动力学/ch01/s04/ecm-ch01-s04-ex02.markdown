## 题面

> [中文第 8 卷 · §4 · 第 2 题 · 原书 PDF 第 50 页 · TeX](../../../../ConvertedLatex%28CN%29/08Electrodynamics%20of%20Continuous%20Media/chapters/ch01-ex-s04-problems.tex) / [英文第 8 卷 · §4 · 第 2 题 · 原书 PDF 第 39 页 · TeX](../../../../ConvertedLatex%28EN%29/08Electrodynamics%20of%20Continuous%20Media/chapters/ch01-ex-s04-problems.tex)

求带有总电荷 $e$ 的导电椭球的电四极矩。以椭球中心为原点，取三个半轴 $a,b,c$ 所在方向为 $x,y,z$ 轴。采用高斯静电单位制，四极矩张量定义为 $D_{ik}=\oint (3x_i x_k-r^2\delta_{ik})\sigma\,\mathrm dS$，其中 $r^2=x^2+y^2+z^2$。

## 解答

### 解题思路

四极矩只需要电荷分布的二阶矩。把椭球表面写成单位球面沿三个轴分别拉伸后的曲面，面电荷密度与面元的形状因子恰好相消，二阶矩便可由单位球面上的平均值求出。

### 椭球面上的电荷元

以 $a_i$ 表示三个半轴 $a,b,c$，以 $t$ 表示共焦椭球面参数，

$$
\sum_i\frac{x_i^2}{a_i^2+t}=1,\qquad
Q(t)=\sum_i\frac{x_i^2}{(a_i^2+t)^2},\qquad
\Delta(t)=\sqrt{(a^2+t)(b^2+t)(c^2+t)}.
$$

导体表面对应 $t=0$。隐式求导给出 $\partial_i t=2x_i/((a_i^2+t)Q)$，进而有 $|\nabla t|^2=4/Q$ 和 $\nabla^2t=(2/Q)\sum_i(a_i^2+t)^{-1}$。因而对只依赖 $t$ 的函数 $f$，

$$
\nabla^2 f=\frac{4}{Q\Delta}\frac{\mathrm d}{\mathrm dt}
\left(\Delta\frac{\mathrm df}{\mathrm dt}\right).
$$

由此可构造在椭球上为常数的电势，$\phi(t)=(e/2)\int_t^\infty\mathrm ds/\Delta(s)$。其系数由远场 $\phi\simeq e/r$ 决定，因为 $t\simeq r^2$ 且 $\Delta(t)\simeq t^{3/2}$。沿外法向有 $\partial_n t=2/\sqrt{Q(0)}$，所以

$$
\sigma=-\frac1{4\pi}\partial_n\phi
=\frac{e}{4\pi abc\sqrt{Q(0)}}.
$$

现在令 $(x,y,z)=(a u_x,b u_y,c u_z)$，其中 $\mathbf u$ 是单位球面上的单位向量。线性伸缩使面元乘以行列式 $abc$，再乘以逆转置作用在原单位法向量 $\mathbf u$ 上所得向量的长度。故

$$
\mathrm dS
=abc\sqrt{\frac{u_x^2}{a^2}+\frac{u_y^2}{b^2}
+\frac{u_z^2}{c^2}}\,\mathrm d\Omega
=abc\sqrt{Q(0)}\,\mathrm d\Omega,
\qquad
\sigma\,\mathrm dS=\frac{e}{4\pi}\,\mathrm d\Omega.
$$

这也说明若改用向 $xy$ 平面的投影来积分，上下半面的正面元都应使用 $\mathrm dx\,\mathrm dy/|\nu_z|$。

### 二阶矩与四极矩张量

球面反射对称性给出 $\int u_i u_k\,\mathrm d\Omega=0$（$i\ne k$）。三个 $\int u_i^2\,\mathrm d\Omega$ 相等，且其和为 $4\pi$。于是

$$
\frac1e\oint x_i x_k\,\sigma\,\mathrm dS
=\frac{a_i^2}{3}\delta_{ik}.
$$

故四极矩张量在椭球主轴坐标系中为

$$
\boxed{\displaystyle
D=\frac e3
\begin{pmatrix}
2a^2-b^2-c^2 & 0 & 0\\
0 & 2b^2-c^2-a^2 & 0\\
0 & 0 & 2c^2-a^2-b^2
\end{pmatrix}.
}
$$

张量的迹为零。球形极限 $a=b=c$ 下，各分量均为零。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. The quadrupole moment tensor of a charged conductor is defined as $D_{ik} = e(3x_i x_k - r^2 \delta_{tk})$ , where $e$ is the total charge, and the bar denotes an average such as

$$
\overline {{x _ {i} x _ {k}}} = \frac {1}{e} \oint x _ {i} x _ {k} \sigma d f.
$$

It is evident that the axes of the ellipsoid are also the principal axes of the tensor $D_{ik}$ . Using formula (4.16) for $\sigma$ , and for the element of surface of the ellipsoid the expression

$$
\mathrm{d} f = \frac {\mathrm{d} x \mathrm{d} y}{v _ {z}} = \frac {\mathrm{d} x \mathrm{d} y}{z / c ^ {2}} \sqrt {\left[ \begin{array}{c} x ^ {2} \\ a ^ {4} \end{array} + \frac {y ^ {2}}{b ^ {4}} + \frac {z ^ {2}}{c ^ {4}} \right]},
$$

<!-- Source PDF p. 40 -->

where v is a unit vector normal to the surface, we obtain

$$
\overline {{z ^ {2}}} = \frac {c}{4 \pi a b} \int z \mathrm{d} x \mathrm{d} y = \frac {1}{3} c ^ {2};
$$

the integration over $x$ and $y$ covers twice the area of the cross-section of the ellipsoid by the $xy$ -plane. Thus

$$
D _ {x x} = \frac {1}{3} e (2 a ^ {2} - b ^ {2} - c ^ {2}), D _ {y y} = \frac {1}{3} e (2 b ^ {2} - c ^ {2} - a ^ {2}), D _ {z z} = \frac {1}{3} e (2 c ^ {2} - a ^ {2} - b ^ {2}).
$$

---

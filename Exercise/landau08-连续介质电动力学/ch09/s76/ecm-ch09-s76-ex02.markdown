## 题面

> [中文第 8 卷 · §76 · 第 2 题 · 原书 PDF 第 345 页 · TeX](../../../../ConvertedLatex%28CN%29/08Electrodynamics%20of%20Continuous%20Media/chapters/ch09-ex-s76-problems.tex) / [英文第 8 卷 · §76 · 第 2 题 · 原书 PDF 第 278 页 · TeX](../../../../ConvertedLatex%28EN%29/08Electrodynamics%20of%20Continuous%20Media/chapters/ch09-ex-s76-problems.tex)

一半径为 $a$ 的均匀磁化球在真空中绕自身的轴匀速转动，转轴平行于磁化方向。采用高斯单位制，求球周围因转动而产生的电场，保留转速的一阶效应。

若磁化方向与转轴不共线，磁矩会随球转动并向周围空间辐射电磁波，问题的提法将发生变化。

## 解答

### 解题思路

先由给定的磁化强度 $\mathbf M$ 求出球内的 $\mathbf B$ 和 $\mathbf H$，因为运动本构关系分别含有这两个场。转轴和磁化方向共线时，球面运动项的法向分量正比于 $\sin^2\theta$，将它分解即可看出球外电场的角分布。

### 球内磁场与电位移

取磁化方向为 $z$ 轴，写成 $\mathbf M=M\hat{\mathbf z}$、$\boldsymbol{\Omega}=\Omega\hat{\mathbf z}$，其中 $\Omega$ 可带符号。均匀磁化球的球外磁场是偶极场。球内均匀磁场的标势正比于 $r\cos\theta$，球外偶极标势正比于 $\cos\theta/r^2$。令标势在球面连续，再取两侧的负径向导数，得到 $H_n^{(e)}=-2H_n^{(i)}$。真空中 $\mathbf B^{(e)}=\mathbf H^{(e)}$，由 $B_n$ 连续及球内 $\mathbf B^{(i)}-\mathbf H^{(i)}=4\pi\mathbf M$，得

$$
\mathbf B^{(i)}=-2\mathbf H^{(i)},\qquad
\mathbf H^{(i)}=-\frac{4\pi}{3}\mathbf M,\qquad
\mathbf B^{(i)}=\frac{8\pi}{3}\mathbf M.
$$

这里的磁化是预先给定的，故直接使用分别含 $\mathbf B$ 和 $\mathbf H$ 的一阶运动本构关系。设 $\varepsilon$ 为球的介电常数，$c$ 为光速，$\mathbf v=\boldsymbol{\Omega}\times\mathbf r$，则

$$
\begin{aligned}
\mathbf D^{(i)}
&=\varepsilon\mathbf E^{(i)}
+\frac{\varepsilon}{c}\mathbf v\times\mathbf B^{(i)}
-\frac{1}{c}\mathbf v\times\mathbf H^{(i)}\\
&=\varepsilon\mathbf E^{(i)}+K\,\mathbf v\times\mathbf M,
\qquad
K=\frac{4\pi(2\varepsilon+1)}{3c}.
\end{aligned}
$$

磁化在实验室中保持恒定，所求电场可写为 $\mathbf E=-\nabla\varphi$。球内无自由体电荷，且 $\nabla\cdot(\mathbf v\times\mathbf M)=2M\Omega$，所以

$$
\nabla^2\varphi^{(i)}=\frac{2KM\Omega}{\varepsilon},
\qquad
\nabla^2\varphi^{(e)}=0.
$$

### 球面匹配

设 $\theta$ 为 $\mathbf r$ 与 $z$ 轴的夹角。球面上 $(\mathbf v\times\mathbf M)\cdot\mathbf n=a\Omega M\sin^2\theta$，故对于无自由面电荷的介电球，

$$
-\varepsilon\left.\partial_r\varphi^{(i)}\right|_a
+Ka\Omega M\sin^2\theta
=-\left.\partial_r\varphi^{(e)}\right|_a .
$$

定义 $P_2(u)=(3u^2-1)/2$，则 $\sin^2\theta=\frac23[1-P_2(\cos\theta)]$。球外的单极项因总电荷为零而消失，剩下轴对称的四极项。令 $U$ 为球面电势中 $P_2$ 的系数。要求球心处电势有限、无穷远处电势为零，并使球面电势连续，得到

$$
\begin{aligned}
\varphi^{(e)}&=U\frac{a^3}{r^3}P_2(\cos\theta),\\
\varphi^{(i)}&=U\frac{r^2}{a^2}P_2(\cos\theta)
+\frac{KM\Omega}{3\varepsilon}(r^2-a^2).
\end{aligned}
$$

代入 $D_n$ 的连续条件，球内特解与运动项的角向常数部分相消。比较 $P_2$ 的系数，得到

$$
-\frac{2\varepsilon U}{a}-\frac23 Ka\Omega M
=\frac{3U}{a},
\qquad
U=-\frac{2Ka^2\Omega M}{3(2\varepsilon+3)}.
$$

按 $\varphi^{(e)}=D_{zz}(3\cos^2\theta-1)/(4r^3)$ 定义四极矩分量，则 $D_{zz}=2a^3U$。球的总磁矩沿 $z$ 轴，其大小为 $\mathcal M=4\pi a^3M/3$，因此

$$
\boxed{
D_{zz}=-\frac{4(2\varepsilon+1)}{3c(2\varepsilon+3)}
a^2\Omega\mathcal M,
\qquad
D_{xx}=D_{yy}=-\frac12D_{zz}.
}
$$

### 球外电场与金属球极限

由球外电势求导，得到球坐标下的场分量

$$
\boxed{
E_r=\frac{3D_{zz}}{4r^4}(3\cos^2\theta-1),\qquad
E_\theta=\frac{3D_{zz}}{2r^4}\sin\theta\cos\theta,\qquad
E_\phi=0,\qquad r>a.
}
$$

对于电中性的金属球，稳态体内的导电平衡条件为 $\mathbf E+\mathbf v\times\mathbf B/c=0$，它也可由上面的球内解取 $\varepsilon\to\infty$ 得到。外场仍由同一四极公式给出，此时

$$
\boxed{
D_{zz}=-\frac{4}{3c}a^2\Omega\mathcal M.
}
$$

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. The magnetic field inside the sphere is uniform, and is expressed in terms of the constant magnetization M by the equations $B^{(i)} + 2H^{(i)} = 0$ (cf. (8.1)) and $B^{(i)} - H^{(i)} = 4\pi M$ , whence $B^{(i)} = 8\pi M/3$ , $H^{(i)} = -4\pi M/3$ . The second of formulae (76.9) does not hold in this case, because the formula $B = \mu H$ is not valid for a ferromagnet at rest; from the first of (76.9) we have, inside the sphere,

$$
\begin{array}{r l} \mathbf {D} = \varepsilon \mathbf {E} + \varepsilon \mathbf {v} \times \mathbf {B} / c - \mathbf {v} \times \mathbf {H} / c & * \\ = \varepsilon \mathbf {E} + 4 \pi (2 \varepsilon + 1) \mathbf {v} \times \mathbf {M} / 3 c. \end{array}
$$

The potential of the resulting electric field outside the sphere satisfies the equation $\triangle \phi^{(e)} = 0$ , and that inside the sphere satisfies $\triangle \phi^{(i)} = 8\pi (2\varepsilon +1)M\Omega /3c\varepsilon$ .

The boundary condition that $D_{n}$ be continuous at the surface of the sphere gives

$$
- \varepsilon \left[ \frac {\partial \phi^ {(i)}}{\partial r} \right] _ {r = a} + \frac {4 \pi (2 \varepsilon + 1)}{3 c} a \Omega M \sin^ {2} \theta = - \left[ \frac {\partial \phi^ {(e)}}{\partial r} \right] _ {r = a}
$$

where $\theta$ is the angle between the normal n and the direction of $\Omega$ and M (the $z$ -axis). We seek $\phi^{(e)}$ and $\phi^{(i)}$ in the forms

$$
\phi^ {(e)} = \frac {D _ {u k} n _ {i} n _ {k}}{2 r ^ {3}} = \frac {D _ {z z}}{4 r ^ {3}} (3 \cos^ {2} \theta - 1),
$$

$$
\phi^ {(0)} = \frac {r ^ {2}}{4 a ^ {5}} D _ {z z} (3 \cos^ {2} \theta - 1) + \frac {4 \pi (2 \varepsilon + 1)}{9 c \varepsilon} M \Omega (r ^ {2} - a ^ {2}).
$$

From the boundary condition we obtain the following expressions for the electric quadrupole moment of the rotating sphere:

$$
D _ {z z} = - \frac {4 (2 \varepsilon + 1)}{3 c (2 \varepsilon + 3)} a ^ {2} \Omega \mathcal {M}, D _ {x x} = D _ {y y} = - \frac {1}{2} D _ {z z},
$$

where M is the total magnetic moment of the sphere. For a metal sphere we must take $\varepsilon \rightarrow \infty$ , giving

$$
D _ {z z} = - 4 \Omega \mathcal {M} a ^ {2} / 3 c.
$$

---

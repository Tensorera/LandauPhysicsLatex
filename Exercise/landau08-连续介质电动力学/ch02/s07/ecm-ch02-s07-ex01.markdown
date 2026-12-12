## 题面

> [中文第 8 卷 · §7 · 第 1 题 · 原书 PDF 第 66 页 · TeX](../../../../ConvertedLatex%28CN%29/08Electrodynamics%20of%20Continuous%20Media/chapters/ch02-ex-s07-problems.tex) / [英文第 8 卷 · §7 · 第 1 题 · 原书 PDF 第 51 页 · TeX](../../../../ConvertedLatex%28EN%29/08Electrodynamics%20of%20Continuous%20Media/chapters/ch02-ex-s07-problems.tex)

点电荷 $e$ 位于介电常量为 $\varepsilon_1$ 的均匀介质中，距它与另一种均匀介质的平面分界面为 $h$。介质 2 的介电常量为 $\varepsilon_2$。求两种介质中的电场。界面上没有自由面电荷，采用高斯单位制。图 11 中，$O$ 是电荷位置，$O'$ 是它关于分界面的镜像点。

## 解答

### 解题思路

镜像点与真实电荷到界面上任一点的距离相同，法向坐标的符号相反。利用这一几何关系，电势连续和法向电位移连续各给出一个关于虚电荷的方程。

### 镜像电荷和两侧电场

取界面为 $z=0$，介质 1 占 $z>0$，真电荷在 $\mathbf r_O=h\hat{\mathbf z}$，镜像点在 $\mathbf r_{O'}=-h\hat{\mathbf z}$。记 $\mathbf R=\mathbf r-\mathbf r_O$、$\mathbf R'=\mathbf r-\mathbf r_{O'}$，相应的距离为 $r=|\mathbf R|$、$r'=|\mathbf R'|$。试取

$$
\varphi_1=\frac{1}{\varepsilon_1}\left(\frac{e}{r}+\frac{e'}{r'}\right),
\qquad
\varphi_2=\frac{e''}{\varepsilon_2r}.
$$

介质 1 的虚电荷 $e'$ 放在 $O'$，介质 2 的虚电荷 $e''$ 放在 $O$。各自的虚电荷都在相应求解区域之外。

界面上 $r=r'$，电势连续给出 $(e+e')/\varepsilon_1=e''/\varepsilon_2$。又因 $-\partial_z(1/r)=-h/r^3$、$-\partial_z(1/r')=h/r^3$ 在界面上成立，$D_{1z}=D_{2z}$ 给出 $e-e'=e''$。联立两式得

$$
e'=e\frac{\varepsilon_1-\varepsilon_2}{\varepsilon_1+\varepsilon_2},
\qquad
e''=\frac{2\varepsilon_2e}{\varepsilon_1+\varepsilon_2}.
$$

其中 $\varepsilon_1+\varepsilon_2$ 是 $e''$ 表达式的分母。两侧电势满足各自的场方程、界面条件和远处边界条件，由静电解的唯一性，取负梯度即得到所求电场

$$
\boxed{
\mathbf E_1=\frac{1}{\varepsilon_1}
\left(e\frac{\mathbf R}{r^3}+e'\frac{\mathbf R'}{r'^3}\right),
\qquad
\mathbf E_2=\frac{e''}{\varepsilon_2}\frac{\mathbf R}{r^3}
}.
$$

当 $\varepsilon_1=\varepsilon_2$ 时，$e'=0$，电场退化为均匀介质中的库仑场。当 $\varepsilon_2\to\infty$ 时，$e'\to-e$，$\varphi_2\to0$，介质 1 中的解趋于零电势导电平面的镜像解。

### 电荷所受的力

去掉真实电荷的自场，$O$ 点的剩余场由相距 $2h$ 的虚电荷 $e'$ 给出。以离开界面为正方向，则

$$
\boxed{F_z=\frac{ee'}{\varepsilon_1(2h)^2}
=\frac{e^2(\varepsilon_1-\varepsilon_2)}
{4h^2\varepsilon_1(\varepsilon_1+\varepsilon_2)}}.
$$

$\varepsilon_1>\varepsilon_2$ 时电荷受到排斥，$\varepsilon_1<\varepsilon_2$ 时电荷被吸向界面。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. Let O be the position of the charge e in medium 1, and O' its image in the plane of separation, situated in medium 2 (Fig. 11, p. 38). We shall seek the field in medium 1 in the form of the field of two point charges, e and a fictitious charge e' at O' (cf. the method of images, §3): $\phi_{1} = e/e_{1}/r + e'/e''/r'$ , where r and r' are the distances from O and O' respectively. In medium 2 we seek the field as that of a fictitious charge $e''$ at O: $\phi_{2} = e''/t_{2}/r$ . On the boundary plane (r = r') the conditions (7.5) must hold, leading to the equations $e - e' = e''$ , $(e + e')/t_{1} = e''/t_{2}$ , whence

$$
e ^ {\prime} = e (\varepsilon_ {1} - \varepsilon_ {2}) / (\varepsilon_ {1} + \varepsilon_ {2}), \qquad e ^ {\prime \prime} = 2 \varepsilon_ {2} e (\varepsilon_ {1} + \varepsilon_ {2}).\tag{1}
$$

For $\varepsilon_{2}\rightarrow \infty$ we have $e^{\prime} = -e.\phi_{2} = 0$ , i.e. the result obtained in §3 for the field of a point charge near a conducting plane.

The force acting on the charge $e$ (the image force) is

$$
F = \frac {e e ^ {\prime}}{(2 h) ^ {2} \varepsilon_ {1}} = \left(\frac {e}{2 h}\right) ^ {2} \frac {\varepsilon_ {1} - \varepsilon_ {2}}{\varepsilon_ {1} (\varepsilon_ {1} + \varepsilon_ {2})};
$$

$F > 0$ corresponds to repulsion.

<!-- Source PDF p. 52 -->

<!-- Source figure: PDF p. 52, v08_0001_0160, block 802, bbox [377, 69, 637, 260] -->
FIG. 11

---

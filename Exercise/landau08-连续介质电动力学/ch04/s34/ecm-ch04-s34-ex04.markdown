## 题面

> [中文第 8 卷 · §34 · 第 4 题 · 原书 PDF 第 177 页 · TeX](../../../../ConvertedLatex%28CN%29/08Electrodynamics%20of%20Continuous%20Media/chapters/ch04-ex-s34-problems.tex) / [英文第 8 卷 · §34 · 第 4 题 · 原书 PDF 第 138 页 · TeX](../../../../ConvertedLatex%28EN%29/08Electrodynamics%20of%20Continuous%20Media/chapters/ch04-ex-s34-problems.tex)

两根平行直导线的横截面均为圆形，半径分别为 $a$ 和 $b$，轴线间距为 $h$。导线内流过大小均为 $J$、方向相反的电流（图19）。两根导线的磁导率均为 $\mu_i=1$，外部介质的磁导率为 $\mu_e=1$。在高斯单位制下，求这组双导线单位长度的自感。

![原书图 19](<../../../../ConvertedLatex(CN)/08Electrodynamics of Continuous Media/images/p0177-0292.jpg>)

## 解答

### 解题思路

两根导线的电流都沿轴向，因此可以把各自产生的轴向矢势直接相加，再用电流密度与矢势的积分求磁能。计算时需要分别求本导线矢势和另一根导线矢势在截面上的平均值，后者可利用对数函数的角平均来简化。

### 单根导线的矢势

取 $z$ 轴沿第一根导线的电流方向。设一根半径为 $s$ 的导线均匀地载有带符号的电流 $I$，$r$ 为到该导线轴线的距离，$c$ 为光速。由安培环路定律，

$$
B_\varphi(r)=
\begin{cases}
\dfrac{2Ir}{cs^2}, & r<s,\\[4pt]
\dfrac{2I}{cr}, & r>s.
\end{cases}
$$

取矢势为 $A_z(r)\boldsymbol e_z$，则 $B_\varphi=-\mathrm d A_z/\mathrm dr$。积分并使 $A_z$ 在导线表面连续，得到

$$
A_z(r)=\frac{I}{c}
\begin{cases}
1-r^2/s^2, & r\le s,\\[3pt]
-2\ln(r/s), & r\ge s.
\end{cases}
$$

这里把各自的矢势常数选为使其在本导线表面为零。总矢势若再加一个常数，由于两根导线的总电流为零，每单位长度的磁能也不会改变。

### 截面平均与自感

设 $r_1,r_2$ 分别为到两根导线轴线的距离，$\langle\cdot\rangle_1$、$\langle\cdot\rangle_2$ 分别表示在两根导线截面上的面积平均。以第一根导线的轴线为极点，极角 $\varphi$ 从两轴的连线方向量起，则

$$
r_2^2=h^2+r_1^2-2hr_1\cos\varphi.
$$

对固定的 $r_1<h$，令 $q=r_1/h$。利用
$\ln|1-qe^{i\varphi}|=-\sum_{m=1}^{\infty}q^m\cos(m\varphi)/m$，各余弦项在一周内的平均值都为零，所以

$$
\frac{1}{2\pi}\int_0^{2\pi}\ln\frac{r_2}{b}\,\mathrm d\varphi
=\ln\frac{h}{b}.
$$

若把被积函数写成 $\ln(r_2^2/b^2)$，对数内仍是无量纲的。英文材料中的 $b^3$ 会使对数带有量纲，应为 $b^2$。

因为 $\langle r_1^2\rangle_1=a^2/2$，第一根导线截面上的总矢势平均值为

$$
\langle A_z\rangle_1
=\frac{J}{c}\left(\frac12+2\ln\frac{h}{b}\right).
$$

在第二根导线截面上，本导线电流为 $-J$，且 $\langle r_2^2\rangle_2=b^2/2$。围绕第二根轴线作角平均，第一根导线的对数项满足 $\langle\ln(r_1/a)\rangle_2=\ln(h/a)$，因此

$$
\langle A_z\rangle_2
=-\frac{J}{c}\left(\frac12+2\ln\frac{h}{a}\right).
$$

单位长度磁能为 $W_\ell=J(\langle A_z\rangle_1-\langle A_z\rangle_2)/(2c)$。按 $W_\ell=L_\ell J^2/(2c^2)$ 定义单位长度自感，得到

$$
\boxed{L_\ell=1+2\ln\frac{h^2}{ab}}.
$$

常数项 $1$ 来自两根导线内部的磁场，每根各贡献 $1/2$。

## 原始解答

> 英文版未辨出独立解答标记，保留该题原段。 公式和符号可对照上方原页链接核查。

<!-- Source: Vol 8 - Landau, Lifshitz - Electrodynamics Of Continuous Media (2ed, 1984).pdf | §34, problem 4 | PDF p. 138 -->

PROBLEM 4. Determine the self-inductance per unit length of a system of two parallel straight wires (with $\mu_{s} = 1$ ) having circular cross-sections of radii $a$ and $b$ , with their axes a distance $h$ apart, and carrying equal currents $J$ in opposite directions (Fig. 19).

SOLUTION The vector potential of the magnetic field of each current is parallel to the axes of the wires, and so the two vector potentials can be added algebraically. For the magnetic field of wire 1, with a uniformly distributed

<!-- Source PDF p. 139 -->

<!-- Source figure: PDF p. 139, v08_0001_0160, block 2627, bbox [197, 66, 692, 240] -->
FIG. 19

current + J, we have in cylindrical polar coordinates

$$
A _ {z} = \frac {J}{c} \left(C - \frac {r ^ {2}}{a ^ {2}}\right) \text {   for   } r <   a,
$$

$$
A _ {z} = \frac {J}{c} \left(C - 1 - 2 \log \frac {r}{a}\right) \text { for } r > a,
$$

where $C$ is an arbitrary constant; $A_{\tau}$ is continuous at the surface of the wire. The formulae for wire 2 are obtained by substituting $b$ for $a$ and changing the sign of $J$ . Integration over the cross-section of wire 1 in formula (33.2) gives

$$
\begin{array}{l} \frac {J ^ {2}}{2 c ^ {2} \pi a ^ {2}} \int \left\{\left(C - \frac {r _ {1} ^ {2}}{a ^ {2}}\right) - \left(C - 1 - 2 \log \frac {r _ {2}}{b}\right) \right\} d f _ {1} \\ = \frac {J ^ {2}}{2 c ^ {2} \pi a ^ {2}} \int_ {0} ^ {a} \int_ {0} ^ {2 \pi} \left\{1 - \frac {r _ {1} ^ {2}}{a ^ {2}} + \log \frac {h ^ {2} + r _ {1} ^ {2} - 2 h r _ {1} \cos \phi}{b ^ {3}} \right\} r _ {1} d \phi d r _ {1} = \frac {J ^ {2}}{2 c ^ {2}} \left(\frac {1}{2} + 2 \log \frac {h}{b}\right). \end{array}
$$

The integration over the cross-section of wire 2 gives the same thing with $a$ in place of $b$ . The required self-inductance per unit length of the double wire is therefore

$$
L = 1 + 2 \log (h ^ {2} / a b).
$$

<!-- Source footnote, PDF p. 137 -->
$\dagger$ In Problems 1–6 we assume $\mu_{e}=1$ .

---

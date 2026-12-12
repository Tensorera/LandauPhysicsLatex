## 题面

> [中文第 8 卷 · §7 · 第 4 题 · 原书 PDF 第 68 页 · TeX](../../../../ConvertedLatex%28CN%29/08Electrodynamics%20of%20Continuous%20Media/chapters/ch02-ex-s07-problems.tex) / [英文第 8 卷 · §7 · 第 4 题 · 原书 PDF 第 53 页 · TeX](../../../../ConvertedLatex%28EN%29/08Electrodynamics%20of%20Continuous%20Media/chapters/ch02-ex-s07-problems.tex)

一根带电的无限长直导线穿过半径为 $a$ 的无限长介电圆柱内部，与圆柱轴平行，距轴为 $b<a$。圆柱的介电常量为 $\varepsilon_2$，外部均匀介质的介电常量为 $\varepsilon_1$。求两种介质中的电场。采用高斯单位制，界面上没有自由面电荷。图 13 是横截面，实际导线通过 $O$，圆柱轴通过圆心 $O'$。

## 解答

### 解题思路

圆内的电势必须包含实际导线的奇点，所以它的反演像要放在圆外。圆外的电势可由两条圆内虚导线构造，其线电荷之和由包围圆柱的高斯面确定，再用界面条件确定各自的大小。

### 建立内外电势

设导线的单位长度电荷为 $e$，先取 $0<b<a$。以圆心 $O'$ 为原点，沿射线 $O'O$ 取圆外反演点 $A$，使 $O'A=a^2/b$。记观察点到 $O,A,O'$ 的距离分别为 $r,r',s$，其极角 $\theta$ 从射线 $O'O$ 量起。在圆周 $s=a$ 上，直接由两段距离的平方得到

$$
r'^2=a^2+\frac{a^4}{b^2}-2a\frac{a^2}{b}\cos\theta
=\frac{a^2}{b^2}\bigl(a^2+b^2-2ab\cos\theta\bigr)
=\frac{a^2}{b^2}r^2.
$$

求法向导数时，应先对截面内的距离公式求导，再取 $s=a$。这样得到

$$
\left.\partial_s\ln r'\right|_a
=\frac{a-(a^2/b)\cos\theta}{r'^2}
=\frac1a-\left.\partial_s\ln r\right|_a.
$$

在圆内，用真实导线 $e$ 和过 $A$ 的虚导线 $e'$。在圆外，用过 $O$ 和 $O'$ 的虚导线，分别带线电荷 $e''$ 和 $e-e''$。圆外这两个系数之和为 $e$，从而在包围整个圆柱的大高斯面上给出正确的电位移通量。电势取为

$$
\begin{aligned}
\varphi_2&=-\frac{2}{\varepsilon_2}
\left[e\ln\frac r a+e'\ln\frac{r'}a\right]+c_2,\\
\varphi_1&=-\frac{2}{\varepsilon_1}
\left[e''\ln\frac r a+(e-e'')\ln\frac s a\right]+c_1.
\end{aligned}
$$

### 匹配边界并求电场

在圆周上，$\ln(r'/a)=\ln(r/a)+\ln(a/b)$，$\ln(s/a)=0$。调整加法常数，并令 $\ln(r/a)$ 的系数相同，电势连续给出

$$
\frac{e+e'}{\varepsilon_2}=\frac{e''}{\varepsilon_1}.
$$

利用法向导数关系，$D_s$ 连续给出

$$
(e-e')\partial_s\ln r+\frac{e'}a
=e''\partial_s\ln r+\frac{e-e''}a.
$$

将两边相减，得到 $(e-e'-e'')(\partial_s\ln r-1/a)=0$。当 $0<b<a$ 时，第二个因子在圆周上并非恒为零，因而 $e''=e-e'$。求得

$$
e'=e\frac{\varepsilon_2-\varepsilon_1}{\varepsilon_1+\varepsilon_2},
\qquad
e''=\frac{2\varepsilon_1e}{\varepsilon_1+\varepsilon_2}.
$$

这也确定了英文 OCR 中有歧义的两处系数。圆外通过 $O$ 的虚导线带线电荷 $e''$，而 $e'$ 的分子含有两个介电常量之差。记 $\mathbf R_O,\mathbf R_A,\mathbf R_{O'}$ 为从相应点指向观察点的横向位移，取电势的负梯度得到

$$
\boxed{
\begin{aligned}
\mathbf E_2&=\frac{2}{\varepsilon_2}
\left(e\frac{\mathbf R_O}{r^2}+e'\frac{\mathbf R_A}{r'^2}\right),\\
\mathbf E_1&=\frac{2}{\varepsilon_1}
\left(e''\frac{\mathbf R_O}{r^2}+(e-e'')\frac{\mathbf R_{O'}}{s^2}\right).
\end{aligned}}
$$

### 导线所受的力与同轴情形

在介质 2 中，过 $A$ 的虚导线给出作用在实际导线上的附加场。由于 $OA=a^2/b-b$，以从导线指向圆柱轴为力的正方向，单位长度上的力为

$$
\boxed{
F=\frac{2ee'}{\varepsilon_2\,OA}
=\frac{2e^2(\varepsilon_2-\varepsilon_1)b}
{\varepsilon_2(\varepsilon_1+\varepsilon_2)(a^2-b^2)}
}.
$$

若 $\varepsilon_2>\varepsilon_1$，力指向圆柱轴，导线受到邻近柱面的排斥。若 $\varepsilon_2<\varepsilon_1$，力指向邻近柱面。当 $b=0$ 时，圆柱对称性给出 $F=0$。用同轴圆柱形高斯面得到 $D_s=2e/s$，故圆内、圆外的径向电场分别为 $2e/(\varepsilon_2s)$ 和 $2e/(\varepsilon_1s)$。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. We seek the field in medium 2 as that due to the actual wire, with charge e per unit length (O in Fig. 13), and a fictitious wire with charge e' per unit length passing through A, which is now outside the cylinder. In medium 1 we seek the field as that of wires with charges $e'$ and $e - e''$ passing through O and O' respectively. By the same method as in the preceding problem we find $e' = -e(\varepsilon_{1} + \varepsilon_{2})/(\varepsilon_{1} + \varepsilon_{2})$ , $e'' = 2\varepsilon_{1}e/(\varepsilon_{1} + \varepsilon_{2})$ . For $\varepsilon_{2} > \varepsilon_{1}$ the wire is repelled from the surface of the cylinder by a force

$$
F = \frac {2 e e ^ {\prime} 1}{\varepsilon_ {2} O A} = \frac {2 e ^ {2} (\varepsilon_ {2} - \varepsilon_ {1}) b}{\varepsilon_ {2} (\varepsilon_ {1} + \varepsilon_ {2}) (a ^ {2} - b ^ {2})}.
$$

<!-- Source figure: PDF p. 53, v08_0001_0160, block 820, bbox [265, 408, 652, 558] -->
FIG. 13

---

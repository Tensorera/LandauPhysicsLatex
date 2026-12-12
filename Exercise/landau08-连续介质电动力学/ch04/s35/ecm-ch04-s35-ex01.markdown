## 题面

> [中文第 8 卷 · §35 · 第 1 题 · 原书 PDF 第 182 页 · TeX](../../../../ConvertedLatex%28CN%29/08Electrodynamics%20of%20Continuous%20Media/chapters/ch04-ex-s35-problems.tex) / [英文第 8 卷 · §35 · 第 1 题 · 原书 PDF 第 142 页 · TeX](../../../../ConvertedLatex%28EN%29/08Electrodynamics%20of%20Continuous%20Media/chapters/ch04-ex-s35-problems.tex)

一根载有恒定电流 $J$ 的直导线，在真空中平行于一个无限长圆柱。圆柱的半径为 $a$，磁导率为 $\mu$，导线到圆柱轴线的距离为 $l>a$。在高斯单位制下，求直导线单位长度所受的力及其方向。

## 解答

### 解题思路

电流沿圆柱轴线方向，因而可以用轴向矢势 $A_z$ 求解二维静磁边值问题。在圆柱外用一对镜像电流表示磁化导致的附加场，由圆柱表面的边界条件确定镜像电流，再计算它们对真实导线的力。

### 用圆柱表面的边界条件确定镜像电流

以圆柱轴线为 $z$ 轴，令真实导线位于横截面上的 $(l,0)$，电流沿 $+z$ 方向。设横截面的极坐标为 $(\rho,\varphi)$。真空中位于 $(l,0)$ 的线电流产生的轴向矢势可写为 $A_0=-(2J/c)\ln(d/l)$，其中 $d$ 为到该线电流的距离。在 $\rho<l$ 的区域，这个矢势可展开为

$$
A_0=\frac{2J}{c}\sum_{m=1}^\infty
\frac{1}{m}\left(\frac{\rho}{l}\right)^m\cos(m\varphi).
$$

在圆柱外的解中加入两根镜像电流，分别是在 $(a^2/l,0)$ 的 $+kJ$ 和在轴心的 $-kJ$。二者的对数远场相消，在 $\rho\ge a$ 的区域产生的矢势为

$$
A_{\mathrm{im}}=\frac{2kJ}{c}\sum_{m=1}^\infty
\frac{1}{m}\left(\frac{a^2}{l\rho}\right)^m\cos(m\varphi).
$$

在 $\rho=a$ 处，每个角谐波的径向因子都与 $A_0$ 中的对应因子相等，而径向导数反号。因此外部取 $A_z=A_0+A_{\mathrm{im}}$，内部取 $A_z=tA_0$，就可以逐个谐波匹配。由于 $B_\rho=(1/\rho)\partial_\varphi A_z$，法向 $B_\rho$ 连续给出 $t=1+k$。表面没有自由面电流，$H_\varphi=-(1/\mu)\partial_\rho A_z$ 连续，故 $1-k=t/\mu$。由此

$$
k=\frac{\mu-1}{\mu+1},
\qquad
t=\frac{2\mu}{\mu+1}.
$$

### 计算附加磁场对导线的力

令 $\boldsymbol e_x$ 从圆柱轴线指向真实导线。真实导线处只须计算两个镜像电流产生的附加磁场。它们离真实导线的距离分别为 $l-a^2/l$ 和 $l$，故

$$
\boldsymbol B_{\mathrm{im}}
=\frac{2kJ}{c}
\left(\frac{1}{l-a^2/l}-\frac{1}{l}\right)\boldsymbol e_y.
$$

由单位长度上的安培力 $\boldsymbol f=(J/c)\boldsymbol e_z\times\boldsymbol B_{\mathrm{im}}$，

$$
\boxed{
\boldsymbol f
=-\frac{2J^2a^2}{c^2l(l^2-a^2)}
\frac{\mu-1}{\mu+1}\,\boldsymbol e_x.
}
$$

这里统一用中文题面的 $l$ 表示导线到轴线的距离，英文题面和所附力公式用 $b$ 表示同一距离。当 $\mu>1$ 时，导线被吸向圆柱。当 $0<\mu<1$ 时，力指向远离圆柱的一侧。当 $\mu=1$ 时，力为零。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. On account of the relation, mentioned in the second footnote to §30, between two-dimensional problems of electrostatics and magnetostatics, the field of the current is obtained from the result in §7. Problem 3, by changing the notation. The field in the space round the cylinder is the same as that produced in a vacuum by the current J and currents $+J'$ and $-J'$ through A and O' (Fig. 12, §7) respectively, where $J^{\prime} = (\mu -1)J / (\mu +1)$ . The field within the cylinder is the same as that due to a current $J^{\prime \prime} = 2J / (\mu +1)$ through O. The force per unit

<!-- Source PDF p. 143 -->

length of the conductor is

$$
\begin{array}{r l} F = J B / c & = \frac {2 J J ^ {\prime}}{c ^ {2}} \left(\frac {1}{O A} - \frac {1}{O O ^ {\prime}}\right) \\ & = \frac {2 J ^ {2} a ^ {2} (\mu - 1)}{b (b ^ {2} - a ^ {2}) (\mu + 1) c ^ {2}}. \end{array}
$$

Similarly we find (see §7, Problem 4) that a linear conductor passing through a cylindrical hole in a magnetic medium is attracted to the nearest surface of the hole by a force

$$
F = 2 J ^ {2} b (\mu - 1) / (a ^ {2} - b ^ {2}) (\mu + 1) c ^ {2}.
$$

---

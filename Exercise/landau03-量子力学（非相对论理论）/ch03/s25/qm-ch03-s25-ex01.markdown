## 题面

> [中文第 3 卷 · §25 · 第 1 题 · 原书 PDF 第 85 页 · TeX](../../../../ConvertedLatex%28CN%29/03Quantum%20Mechanics/chapters/ch03-ex-s25-problems.tex) / [英文第 3 卷 · §25 · 第 1 题 · 原书 PDF 第 92 页 · TeX](../../../../ConvertedLatex%28EN%29/03Quantum%20Mechanics/chapters/ch03-ex-s25-problems.tex)

质量为 $m$ 的粒子从左侧射向图 6 所示的直角势壁。势能在 $x<0$ 时为 $0$，在 $x>0$ 时为 $U_0>0$。粒子的能量为 $E>U_0$，求反射系数。

![原书图 6](<../../../../ConvertedLatex(CN)/03Quantum Mechanics/images/p0085-1470.jpg>)

## 解答

### 解题思路

势壁两侧的势能各为常数，所以可分别写出平面波。右侧只有向右传播的透射波，在 $x=0$ 匹配波函数及其导数即可求出反射振幅。反射波与入射波位于同一区域，波数大小相同，因此反射系数就是振幅比的模平方。

### 台阶两侧的波函数与反射系数

记左右两侧波数为

$$
k_1=\frac{\sqrt{2mE}}{\hbar},
\qquad
k_2=\frac{\sqrt{2m(E-U_0)}}{\hbar}.
$$

省略共同的时间因子 $e^{-\mathrm{i}Et/\hbar}$，令入射振幅为 $1$，写成

$$
\psi(x)=
\begin{cases}
e^{\mathrm{i}k_1x}+r e^{-\mathrm{i}k_1x}, & x<0,\\
t e^{\mathrm{i}k_2x}, & x>0 .
\end{cases}
$$

势能只有有限跳变，故 $\psi$ 和 $\mathrm{d}\psi/\mathrm{d}x$ 在 $x=0$ 连续。这给出

$$
1+r=t,\qquad k_1(1-r)=k_2t.
$$

将第一式代入第二式，得 $(k_1+k_2)r=k_1-k_2$，且 $t=2k_1/(k_1+k_2)$。振幅为 $C$ 的平面波 $Ce^{\pm\mathrm{i}kx}$ 的概率流为 $\pm(\hbar k/m)|C|^2$。因此

$$
\boxed{
R=|r|^2
=\left(\frac{k_1-k_2}{k_1+k_2}\right)^2
=\left(\frac{p_1-p_2}{p_1+p_2}\right)^2,
\qquad p_j=\hbar k_j .
}
$$

### 阈值、高能和经典极限

当 $E\downarrow U_0$ 时，$k_2\to0$，因而 $R\to1$。当 $E\gg U_0$ 时，有

$$
\frac{k_1-k_2}{k_1+k_2}
=\frac{U_0}{\bigl(\sqrt E+\sqrt{E-U_0}\bigr)^2}
\sim\frac{U_0}{4E},
\qquad
R\sim\left(\frac{U_0}{4E}\right)^2.
$$

在固定 $E>U_0$ 时，改小 $\hbar$ 不会改变上式中的波数比。通常要用波长远小于势能显著变化的距离来取得经典近似，而理想台阶的变化距离为零。因此，固定能量下的陡峭台阶会保留量子反射，高能极限则使反射趋于零。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. Throughout the region x > 0, the wave function has the form (25.1), while in the region x < 0 its form is (25.2). The constants A and B are determined from the condition that $\psi$ and $d\psi/dx$ are continuous at x = 0:

whence

$$
\begin{array}{c} 1 + B = A, k _ {1} (1 - B) = k _ {2} A, \\ A = 2 k _ {1} / (k _ {1} + k _ {2}), B = (k _ {1} - k _ {2}) / (k _ {1} + k _ {2}). \end{array}
$$

The reflection coefficient† is (25.4)

$$
R = \left(\frac {k _ {1} - k _ {2}}{k _ {1} + k _ {2}}\right) ^ {2} = \left(\frac {p _ {1} - p _ {2}}{p _ {1} + p _ {2}}\right) ^ {2}.
$$

For $E = U_{0}(k_{2} = 0)$ , $R$ becomes unity, while for $E \to \infty$ it tends to zero as $(U_{0}/4E)^{2}$ .

Original footnotes

† In the limiting case of classical mechanics, the reflection coefficient must become zero. The expression obtained here, however, does not contain the quantum constant at all. This apparent contradiction is explained as follows. The classical limiting case is that in which

the de Broglie wavelength of the particle $\lambda\sim\hbar/p$ is small in comparison with the characteristic dimensions of the problem, i.e. the distances over which the field $U(x)$ changes noticeably. In the schematic example considered, however, this distance is zero (at the point $x=0$ ), so that the passage to the limit cannot be effected.

[Source: Quantum Mechanics, §25, Problem 1, English PDF p. 92.]

---

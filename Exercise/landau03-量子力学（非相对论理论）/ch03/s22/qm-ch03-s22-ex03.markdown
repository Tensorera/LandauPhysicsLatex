## 题面

> [中文第 3 卷 · §22 · 第 3 题 · 原书 PDF 第 73 页 · TeX](../../../../ConvertedLatex%28CN%29/03Quantum%20Mechanics/chapters/ch03-ex-s22-problems.tex) / [英文第 3 卷 · §22 · 第 3 题 · 原书 PDF 第 81 页 · TeX](../../../../ConvertedLatex%28EN%29/03Quantum%20Mechanics/chapters/ch03-ex-s22-problems.tex)

一粒子在直角势箱中运动。设箱内势能为零，箱壁为无限高势垒，沿 $x,y,z$ 三轴的箱长分别为 $a,b,c$。求粒子对各箱壁施加的平均压强。

## 解答

### 解题思路

让一面箱壁沿法线缓慢移动，定态能量随箱长的变化就给出了粒子对该壁所做的功。先求总推力，再除以该壁的面积。

### 推导

设粒子质量为 $m$，能量本征态的三个量子数为 $n_1,n_2,n_3=1,2,\ldots$。波函数在各面箱壁上为零，因此三个方向的波数分别为 $n_1\pi/a$、$n_2\pi/b$、$n_3\pi/c$。定态能量为

$$
E_{n_1n_2n_3}
=\frac{\pi^2\hbar^2}{2m}
\left(\frac{n_1^2}{a^2}+\frac{n_2^2}{b^2}+\frac{n_3^2}{c^2}\right).
$$

固定 $b,c$，让位于 $x=a$ 的箱壁向外移动 $\mathrm da$，并沿固定量子数的能量分支取能量变化。粒子对箱壁做功 $F_x\,\mathrm da$，因此 $\mathrm dE=-F_x\,\mathrm da$。这给出

$$
F_x=-\frac{\partial E}{\partial a}
=\frac{\pi^2\hbar^2n_1^2}{ma^3},
\qquad
p^{(x)}=\frac{F_x}{bc}
=\frac{\pi^2\hbar^2n_1^2}{ma^3bc}.
$$

沿 $y$ 方向移动箱壁时，只有能量中的 $n_2^2/b^2$ 项发生变化，壁面积为 $ac$。沿 $z$ 方向移动时，变化的是 $n_3^2/c^2$ 项，壁面积为 $ab$。所以

$$
\begin{aligned}
p^{(y)}
&=-\frac{1}{ac}\frac{\partial E}{\partial b}
=\frac{\pi^2\hbar^2n_2^2}{mab^3c},\\
p^{(z)}
&=-\frac{1}{ab}\frac{\partial E}{\partial c}
=\frac{\pi^2\hbar^2n_3^2}{mabc^3}.
\end{aligned}
$$

每对相对箱壁上的压强大小相同，推力分别沿各自的外法线。令 $E_j$ 为该方向对总能量的贡献，三个结果均可写成 $p^{(j)}=2E_j/(abc)$，量纲为能量除以体积。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. The force on the wall perpendicular to the x-axis is the mean value of the derivative $-\partial H/\partial a$ of the Hamilton's function of the particle with respect to the length of the box in the direction of the x-axis. The pressure is obtained by dividing this force by the area bc of the wall. According to the formula (11.16), the required mean value is found by differentiating the eigenvalue (22.9) of the energy. The result is

$$
p ^ {(x)} = \pi^ {2} \hbar^ {2} n _ {1} ^ {2} / m a ^ {3} o c.
$$

[Source: Quantum Mechanics, §22, Problem 3, English PDF p. 81.]

---

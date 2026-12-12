## 题面

> [中文第 8 卷 · §8 · 第 2 题 · 原书 PDF 第 73 页 · TeX](../../../../ConvertedLatex%28CN%29/08Electrodynamics%20of%20Continuous%20Media/chapters/ch02-ex-s08-problems.tex) / [英文第 8 卷 · §8 · 第 2 题 · 原书 PDF 第 56 页 · TeX](../../../../ConvertedLatex%28EN%29/08Electrodynamics%20of%20Continuous%20Media/chapters/ch02-ex-s08-problems.tex)

一个空心介电球壳置于真空中的均匀外电场 $\mathbf E_0$ 内。球壳的介电常量为 $\varepsilon$，内半径为 $b$，外半径为 $a$，球腔为真空。求球腔内的电场。

## 解答

### 解题思路

均匀外场的电势正比于 $r\cos\theta$，而两个界面都是同心球面，所以三个区域只需求解同一个 $\cos\theta$ 角向分量。先在内球面把介电层的两个系数写成腔内场的倍数，再用外球面条件确定这个倍数。

### 三个区域的电势

以球心为原点，取极轴沿 $\mathbf E_0$，记 $E_0=|\mathbf E_0|$。各区域内介电常量为常数，且没有自由电荷，所以电势满足拉普拉斯方程。写 $\varphi=f(r)\cos\theta$，径向方程为 $(r^2f')'-2f=0$，两个独立解为 $r$ 和 $r^{-2}$。球形界面的匹配条件保留这个角向分量。由无穷远处的外场条件和球心处的有限性，可取

$$
\begin{aligned}
\varphi_1&=-E_0\left(r-\frac{A}{r^2}\right)\cos\theta,
&&r>a,\\
\varphi_2&=-E_0\left(Cr+\frac{H}{r^2}\right)\cos\theta,
&&b<r<a,\\
\varphi_3&=-E_0Br\cos\theta,
&&r<b.
\end{aligned}
$$

这里区域 $1$ 和 $3$ 的介电常量为 $1$，区域 $2$ 的为 $\varepsilon$。由于 $r\cos\theta$ 是沿外场方向的坐标，球腔内的场均匀，且 $\mathbf E_3=B\mathbf E_0$。

### 匹配内外球面

两个界面均无自由面电荷，因此 $\varphi$ 和 $\varepsilon\,\partial\varphi/\partial r$ 连续。在 $r=b$ 处，

$$
C+\frac{H}{b^3}=B,\qquad
\varepsilon\left(C-2\frac{H}{b^3}\right)=B.
$$

联立可得

$$
C=\frac{2\varepsilon+1}{3\varepsilon}B,\qquad
\frac{H}{b^3}=\frac{\varepsilon-1}{3\varepsilon}B.
$$

在 $r=a$ 处，两条连续条件为

$$
1-\frac{A}{a^3}=C+\frac{H}{a^3},\qquad
1+2\frac{A}{a^3}=\varepsilon\left(C-2\frac{H}{a^3}\right).
$$

将第一式乘二再与第二式相加，消去 $A$。把内球面求出的 $C,H$ 代入，得

$$
3=(\varepsilon+2)C-2(\varepsilon-1)\frac{H}{a^3}
=\frac{B}{3\varepsilon}
\left[(\varepsilon+2)(2\varepsilon+1)-2(\varepsilon-1)^2(b/a)^3\right].
$$

所以

$$
\boxed{
\mathbf E_3=\frac{9\varepsilon}
{(\varepsilon+2)(2\varepsilon+1)-2(\varepsilon-1)^2(b/a)^3}\,\mathbf E_0.
}
$$

当 $\varepsilon=1$ 或 $b/a\to1$ 且 $\varepsilon$ 有限时，球腔内的场趋于 $\mathbf E_0$。固定 $b/a<1$ 后取 $\varepsilon\to\infty$，腔内场趋于零。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. As above in the problem of a solid sphere, we seek the field potentials in the vacuum outside the sphere (region 1) and in the cavity (region 3) in the forms $\phi_{3} = -\mathfrak{C}\cos \theta (r - A / r^{2})$ , $\phi_{3} = -BE\cos \theta$ , and that in the dielectric (region 2) as $\phi_{2} = -CE\cos \theta (r - D / r^{2})$ , where $A, B, C, D$ are constants determined from the conditions of continuity of $\phi$ and $\varepsilon \partial \phi / \partial r$ at the boundaries 1-2 and 2-3. Thus the field $\mathbf{E}_3 = BE$ in the cavity is uniform, but the field $\mathbf{E}_2$ in the sphere is not. A calculation of the constants gives the result

$$
\mathbf {E} _ {3} = 9 \varepsilon \mathfrak {C} / [ (\varepsilon + 2) (2 \varepsilon + 1) - 2 (\varepsilon - 1) ^ {2} (b / a) ^ {3} ].
$$

---

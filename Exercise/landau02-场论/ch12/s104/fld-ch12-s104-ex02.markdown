## 题面

> [中文第 2 卷 · §104 · 第 2 题 · 原书 PDF 第 379 页 · TeX](../../../../ConvertedLatex%28CN%29/02The%20Classical%20Theory%20of%20Fields/chapters/ch12-ex-s104-problems.tex)

在极限克尔场 $a\to r_{\mathrm g}/2$ 中，求赤道面内有质量粒子的最内稳定圆轨道半径，分别讨论顺转和逆转。$r_{\mathrm g}$ 为中心天体的引力半径，$a$ 为克尔转动参数。采用 $c=1$。（R. Ruffini 和 J. A. Wheeler，1969）

## 解答

### 解题思路

从上一题的赤道径向方程出发。圆轨道要求径向多项式有二重根，稳定性刚好消失时还要令其二阶导数为零。把这三个条件写成多项式的三重根条件，可以直接比较系数，求出临界半径、能量和角动量。

### 最内稳定圆轨道的代数条件

取 $a>0$，设 $\mu=r_{\mathrm g}/2$，并定义

$$
x=\frac r\mu,\qquad j=\frac a\mu,\qquad
e=\frac{\mathcal E_0}{m},\qquad
\ell=\frac{L}{m\mu},\qquad D=\ell-je.
$$

由上一题，在固定 $e,\ell$ 下，径向方程右边的无量纲分子为

$$
\begin{aligned}
\mathscr R(x)
&=(ex^2-jD)^2-(x^2-2x+j^2)(x^2+D^2)
=x\,C(x),\\
C(x)&=(e^2-1)x^3+2x^2
+\bigl[j^2(e^2-1)-\ell^2\bigr]x+2D^2.
\end{aligned}
$$

圆轨道要求 $\mathscr R=\mathscr R'=0$。在固定守恒量下，由径向方程求导，径向加速度的线性恢复项与 $\mathscr R''$ 同号。因此 $\mathscr R''<0$ 对应径向稳定，最内稳定圆轨道处为 $\mathscr R''=0$。由于 $x>0$，这时 $C$ 也有三重根。若三重根为 $x_*$，将 $C(x)$ 与 $(e^2-1)(x-x_*)^3$ 比较，得到

$$
e^2=1-\frac{2}{3x_*},\qquad
D^2=\frac{x_*^2}{3},\qquad
\ell^2+j^2(1-e^2)=2x_*.
$$

令 $D=sx_*/\sqrt3$，其中 $s=+1$ 对应顺转支，$s=-1$ 对应逆转支。这两个符号在 $j=0$ 时就是角动量的符号，再沿对应圆轨道支延拓。把 $\ell=je+D$ 代入最后一个条件并配方，得

$$
\left(j+\frac{s e x_*}{\sqrt3}\right)^2
=\frac{16x_*}{9}.
$$

对 $0\le j\le1$，取从 $j=0,\ x_*=6$ 连续延伸的两支，得到

$$
s j=\frac{\sqrt{x_*}}{3}\left(4-\sqrt{3x_*-2}\right).
$$

右边在 $x_*>1$ 单调递减，因而每一支只有一个这样的临界半径。两支圆轨道在大半径处都具有牛顿圆轨道的径向稳定性，临界半径就是从外向内到达的稳定性边界。

### 逆转极限

令 $j=1$、$s=-1$，上式给出 $x_*=9$。代回能量和角动量条件，

$$
\boxed{
\frac{r_{\min}}{r_{\mathrm g}}=\frac92,\qquad
\frac{\mathcal E_0}{m}=\frac{5}{3\sqrt3},\qquad
\frac{L}{m r_{\mathrm g}}=-\frac{11}{3\sqrt3}.
}
$$

逆转时 $L<0$，因此材料中列出的正值只能解释为 $|L|/(m r_{\mathrm g})$。

### 顺转极限与外视界

从有外视界的次极限黑洞一侧趋近极限，写成 $j=1-\delta$，其中 $\delta>0$。材料中的 $1+\delta$ 若令 $\delta>0$ 会给出 $a>\mu$，此时 $\Delta=0$ 无实根。外视界半径由 $\Delta=0$ 给出

$$
\frac{r_{\mathrm{hor}}}{r_{\mathrm g}}
=\frac12\left(1+\sqrt{2\delta-\delta^2}\right).
$$

对顺转支令 $x_*=1+w$，在 $w=0$ 附近展开半径方程，

$$
1-\delta
=\frac{\sqrt{1+w}}{3}\left(4-\sqrt{1+3w}\right)
=1-\frac{w^3}{4}+O(w^4).
$$

因此 $w=(4\delta)^{1/3}+O(\delta^{2/3})$。再由 $e=\sqrt{1-2/(3x_*)}$ 和 $\ell=je+x_*/\sqrt3$，得到

$$
\begin{aligned}
\frac{r_{\min}}{r_{\mathrm g}}
&=\frac12\left[1+(4\delta)^{1/3}+O(\delta^{2/3})\right],\\
\frac{\mathcal E_0}{m}
&=\frac{1}{\sqrt3}\left[1+(4\delta)^{1/3}+O(\delta^{2/3})\right],\\
\frac{L}{m r_{\mathrm g}}
&=\frac{1}{\sqrt3}\left[1+(4\delta)^{1/3}+O(\delta^{2/3})\right].
\end{aligned}
$$

对充分小的 $\delta>0$，$\delta^{1/3}$ 大于同阶系数下的 $\delta^{1/2}$，所以顺转的最内稳定圆轨道仍在外视界之外。它的极限半径为 $r_{\mathrm g}/2$。极限半径与视界重合是从外部类时圆轨道得到的极限。视界是类光超曲面，有质量粒子的世界线可以穿过视界，但无法作为类时圆轨道留在视界上。

## 原始解答

> 本题按中文版收录，以下为中文原解的扫描识别文本。 公式和符号可对照上方原页链接核查。

解：同 §102 习题 1 一样处理，引入由

$$
[ (r ^ {2} + a ^ {2}) U (r) - a L ] ^ {2} - \Delta [ (a U (r) - L) ^ {2} + r ^ {2} m ^ {2} ] = 0
$$

定义的有效势能 $U(r)$ （对于 $\mathcal{E}_0 = U$ ，方程(9）的右边变为零）。稳定轨道的半径由函数 $U(r)$ 的极小值，即方程 $U(r) = \mathcal{E}_0, U'(r) = 0$ 在 $U''(r) > 0$ 条件下的联立解确定。最接近中心的轨道相应于 $U''(r_{\min}) = 0$ ；对于 $r < r_{\min}$ ，函数 $U(r)$ 没有极小值。结果我们得到如下的运动参数值：

(a) 对 L < 0 (运动与坍缩星转动方向相反)

$$
\frac {r _ {\min}}{r _ {\mathrm{g}}} = \frac {9}{2}, \quad \frac {\mathcal {E} _ {0}}{m} = \frac {5}{3 \sqrt {3}}, \quad \frac {L}{m r _ {\mathrm{g}}} = \frac {1 1}{3 \sqrt {3}}.
$$

(b) 对 $L > 0$ （运动沿着坍缩星转动方向）当 $a \to \frac{r_{\mathrm{g}}}{2}$ 时半径 $r_{\mathrm{min}}$ 趋向视界半径. 令 $a = \frac{r_{\mathrm{g}}}{2}(1 + \delta)$ ，当 $\delta \to 0$ 时我们得到：

$$
\frac {r _ {\mathrm{hor}}}{r _ {\mathrm{g}}} = \frac {1}{2} (1 + \sqrt {2 \delta}), \quad \frac {r _ {\min}}{r _ {\mathrm{g}}} = \frac {1}{2} [ 1 + (4 \delta) ^ {1 / 3} ].
$$

于是

$$
\frac {\mathcal {E} _ {0}}{m} = \frac {L}{m r _ {\mathrm{g}}} = \frac {1}{\sqrt {3}} [ 1 + (4 \delta) ^ {1 / 3} ].
$$

我们注意到， $r_{\min}/r_{hor}$ 总是大于1，即轨道不会处于视界以内。这本该如此：视界是类光超曲面，运动粒子的类时世界线是不可能置身其上的。

---

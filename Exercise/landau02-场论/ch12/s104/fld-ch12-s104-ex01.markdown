## 题面

> [中文第 2 卷 · §104 · 第 1 题 · 原书 PDF 第 378 页 · TeX](../../../../ConvertedLatex%28CN%29/02The%20Classical%20Theory%20of%20Fields/chapters/ch12-ex-s104-problems.tex)

对在克尔场中运动的粒子，在哈密顿–雅可比方程中进行变量分离。（B. Carter，1968）

## 解答

### 解题思路

先利用平稳性和轴对称性，把作用量中依赖 $t$ 和 $\varphi$ 的部分写成线性项。剩下的关键是将哈密顿–雅可比方程乘以克尔度规中的 $\rho^2$，再把能量与轴向角动量项配成平方，从而把径向项与极角项分开。

### 分离哈密顿–雅可比方程

取 $c=1$ 和度规号型 $(+,-,-,-)$。使用博耶–林德奎斯特坐标 $(t,r,\theta,\varphi)$，记

$$
\rho^2=r^2+a^2\cos^2\theta,\qquad
\Delta=r^2-r_{\mathrm g}r+a^2,\qquad
B=r^2+a^2.
$$

其中 $a$ 是带符号的转动参数，$r_{\mathrm g}$ 由中心天体的质量决定，$m$ 是粒子质量。由于 $t,\varphi$ 是循环坐标，设

$$
S=-\mathcal E_0 t+L\varphi+S_r(r)+S_\theta(\theta),
$$

其中 $\mathcal E_0$ 是守恒能量，$L$ 是角动量沿对称轴的分量。逆度规中所需的分量是

$$
\begin{aligned}
\rho^2g^{tt}&=\frac{B^2}{\Delta}-a^2\sin^2\theta,
&
\rho^2g^{t\varphi}&=a\left(\frac{B}{\Delta}-1\right),\\
\rho^2g^{\varphi\varphi}&=\frac{a^2}{\Delta}-\frac{1}{\sin^2\theta},
&
\rho^2g^{rr}&=-\Delta,\qquad
\rho^2g^{\theta\theta}=-1.
\end{aligned}
$$

代入 $g^{ik}\partial_iS\,\partial_kS=m^2$。其中 $t,\varphi$ 部分乘以 $\rho^2$ 后合并成两个平方

$$
\frac{(B\mathcal E_0-aL)^2}{\Delta}
-\left(a\mathcal E_0\sin\theta-\frac{L}{\sin\theta}\right)^2.
$$

再将 $m^2\rho^2$ 拆成 $m^2r^2$ 和 $m^2a^2\cos^2\theta$，整个方程成为一个纯 $r$ 表达式与一个纯 $\theta$ 表达式之和等于零。取分离常数为 $K$，得

$$
\boxed{
\left(\frac{\mathrm dS_\theta}{\mathrm d\theta}\right)^2
+\left(a\mathcal E_0\sin\theta-\frac{L}{\sin\theta}\right)^2
+a^2m^2\cos^2\theta=K,
}
$$

$$
\boxed{
\Delta\left(\frac{\mathrm dS_r}{\mathrm dr}\right)^2
-\frac{(B\mathcal E_0-aL)^2}{\Delta}
+m^2r^2=-K.
}
$$

材料中的径向方程在 $(\mathrm dS_r/\mathrm dr)^2$ 前漏写了 $\Delta$，这一因子来自 $\rho^2 g^{rr}=-\Delta$。定义

$$
\begin{aligned}
P(r)&=B\mathcal E_0-aL,\\
\mathcal R(r)&=P^2-\Delta(K+m^2r^2),\\
\Theta(\theta)&=K-a^2m^2\cos^2\theta
-\left(a\mathcal E_0\sin\theta-\frac{L}{\sin\theta}\right)^2,
\end{aligned}
$$

则 $S_r=\pm\int\sqrt{\mathcal R}\,\mathrm dr/\Delta$，$S_\theta=\pm\int\sqrt{\Theta}\,\mathrm d\theta$。积分符号按各段运动的方向选取，并在相应的转向点换支。

### 测地线初积分与赤道运动

按照所取的作用量符号，$p^i=-g^{ik}\partial_kS=m\,\mathrm dx^i/\mathrm ds$，其中 $s$ 是有质量粒子的固有时。代入上面的逆度规和分离方程可得

$$
\begin{aligned}
m\rho^2\frac{\mathrm dt}{\mathrm ds}
&=\frac{BP}{\Delta}+a(L-a\mathcal E_0\sin^2\theta),\\
m\rho^2\frac{\mathrm d\varphi}{\mathrm ds}
&=\frac{aP}{\Delta}+\frac{L}{\sin^2\theta}-a\mathcal E_0,\\
m^2\rho^4\left(\frac{\mathrm dr}{\mathrm ds}\right)^2
&=\mathcal R(r),\\
m^2\rho^4\left(\frac{\mathrm d\theta}{\mathrm ds}\right)^2
&=\Theta(\theta).
\end{aligned}
$$

也可通过令 $\partial S/\partial\mathcal E_0$、$\partial S/\partial L$ 和 $\partial S/\partial K$ 各为常数来确定轨道。对光线，在右端取 $m=0$，以守恒频率 $\omega_0$ 代替 $\mathcal E_0$，并以 $\mathrm d/\mathrm d\lambda$ 代替左端的 $m\,\mathrm d/\mathrm ds$，其中 $\lambda$ 是按光线动量归一化的仿射参数。

赤道面是反射对称面。从 $\theta=\pi/2$ 出发且极角速度为零的粒子留在该面内。此时 $K=(L-a\mathcal E_0)^2$，方程化为

$$
\begin{aligned}
m\frac{\mathrm dt}{\mathrm ds}
&=\frac{\mathcal E_0}{\Delta}\left(r^2+a^2+\frac{r_{\mathrm g}a^2}{r}\right)
-\frac{r_{\mathrm g}aL}{r\Delta},\\
m\frac{\mathrm d\varphi}{\mathrm ds}
&=\frac{L}{\Delta}\left(1-\frac{r_{\mathrm g}}{r}\right)
+\frac{r_{\mathrm g}a\mathcal E_0}{r\Delta},\\
m^2r^4\left(\frac{\mathrm dr}{\mathrm ds}\right)^2
&=\bigl[(r^2+a^2)\mathcal E_0-aL\bigr]^2
-\Delta\bigl[(L-a\mathcal E_0)^2+m^2r^2\bigr].
\end{aligned}
$$

方位方程中的角动量应为全文定义的 $L$。对 $a\ne0$ 的克尔场，若要在轴外保持两个角坐标都不变而使 $r$ 连续变化，方位方程要求 $L(\Delta-a^2\sin^2\theta)+a r_{\mathrm g}r\mathcal E_0\sin^2\theta$ 在一段径向区间内恒为零。比较 $r^2$ 项和 $r$ 项可知，这对 $\mathcal E_0>0$ 的粒子无法成立。转轴本身是轴对称变换的不动集，允许沿轴的径向运动。

## 原始解答

> 本题按中文版收录，以下为中文原解的扫描识别文本。 公式和符号可对照上方原页链接核查。

解：在哈密顿-雅可比方程

$$
g ^ {i k} \frac {\partial S}{\partial x ^ {i}} \frac {\partial S}{\partial x ^ {k}} - m ^ {2} = 0
$$

中（ $m$ 是粒子的质量，不要与中心物体的质量混淆），度规 $g^{ik}$ 来自（104.6），时间 $t$ 和角 $\varphi$ 是循环变量；因此它们以 $-\mathcal{E}_0 t + L \varphi$ 的形式进入作用量 $S$ ，这里 $\mathcal{E}_0$ 是守恒的能量， $L$ 表示角动量沿场对称轴的分量。显然，变量 $r$ 和 $\theta$ 也可以分离。把 $S$ 写为形式

$$
S = - \mathcal {E} _ {0} t + L \varphi + S _ {r} (r) + S _ {\theta} (\theta),\tag{1}
$$

我们把哈密顿-雅可比方程化为两个常微分方程（参见本教程第一卷 §48）：

$$
\left(\frac {\mathrm{d} S _ {\theta}}{\mathrm{d} \theta}\right) ^ {2} + \left(a \mathcal {E} _ {0} \sin \theta - \frac {L}{\sin \theta}\right) ^ {2} + a ^ {2} m ^ {2} \cos^ {2} \theta = K,\tag{2}
$$

$$
\left(\frac {\mathrm{d} S _ {r}}{\mathrm{d} r}\right) ^ {2} - \frac {1}{\varDelta} [ (r ^ {2} + a ^ {2}) \mathcal {E} _ {0} - a L ] ^ {2} + m ^ {2} r ^ {2} = - K,
$$

式中 $K$ （分离参数）是一个新的任意常数. 于是函数 $S_{\theta}$ 和 $S_r$ 可以通过简单求积分决定.

粒子的四维动量是

$$
p ^ {i} = m \frac {\mathrm{d} x ^ {i}}{\mathrm{d} s} = g ^ {i k} p _ {k} = - g ^ {i k} \frac {\partial S}{\partial x ^ {k}}.
$$

用（1）和（2）计算这个方程的右边，我们得到下列方程：

$$
m \frac {\mathrm{d} t}{\mathrm{d} s} = - \frac {r _ {\mathrm{g}} r a}{\rho^ {2} \varDelta} L + \frac {\mathcal {E} _ {0}}{\varDelta} \left(r ^ {2} + a ^ {2} + \frac {r _ {\mathrm{g}} r a ^ {2}}{\rho^ {2}} \sin^ {2} \theta\right),\tag{3}
$$

$$
m \frac {\mathrm{d} \varphi}{\mathrm{d} s} = \frac {L}{\varDelta \sin^ {2} \theta} \left(1 - \frac {r _ {\mathrm{g}} r}{\rho^ {2}}\right) + \frac {r _ {\mathrm{g}} r a}{\rho^ {2} \varDelta} \mathcal {E} _ {0},\tag{4}
$$

$$
m ^ {2} \left(\frac {\mathrm{d} r}{\mathrm{d} s}\right) ^ {2} = \frac {1}{\rho^ {4}} [ (r ^ {2} + a ^ {2}) \mathcal {E} _ {0} - a L ] ^ {2} - \frac {\varDelta}{\rho^ {4}} (K + m ^ {2} r ^ {2}),\tag{5}
$$

$$
m ^ {2} \left(\frac {\mathrm{d} \theta}{\mathrm{d} s}\right) ^ {2} = \frac {1}{\rho^ {4}} (K - a ^ {2} m ^ {2} \cos^ {2} \theta) - \frac {1}{\rho^ {4}} \left(a \mathcal {E} _ {0} \sin \theta - \frac {L}{\sin \theta}\right) ^ {2}.\tag{6}
$$

这些积分是运动方程（测地方程）的初积分。轨道方程和沿轨道坐标对时间的依赖关系可以从(3)—(6)或者直接从方程

$$
\frac {\partial S}{\partial \mathcal {E} _ {0}} = \mathrm{const}, \quad \frac {\partial S}{\partial L} = \mathrm{const}, \quad \frac {\partial S}{\partial K} = \mathrm{const}
$$

求得.

对于光线的情况，我们必须在方程(3)—(6)右边令 $m = 0$ ，并用 $\omega_0$ 代替 $\mathcal{E}_0$ （参见 §101），而左边的导数 $\mathrm{dm} / \mathrm{ds}$ 必须代之以对（沿光线变化的）参数 $\lambda$ 的导数 $\mathrm{d} / \mathrm{d}\lambda$ （参见 §87 末）.

如从对称性论据已经清楚的那样，方程（4）—（6）只容许沿物体转动轴的纯径向运动。由与此相同的考虑显见，运动可能在一个“平面”上进行的必要条件是该平面是赤道面。在该情形下，令 $\theta = \pi / 2$ ，从条件 $\mathrm{d}\theta / \mathrm{d}s = 0$ 用 $\mathcal{E}_0$ 和 $L$ 表示 $K$ ，我们得到如下形式的运动方程

$$
m \frac {\mathrm{d} t}{\mathrm{d} s} = - \frac {r _ {\mathrm{g}} a}{r \varDelta} L + \frac {\mathcal {E} _ {0}}{\varDelta} \left(r ^ {2} + a ^ {2} + \frac {r _ {\mathrm{g}} a ^ {2}}{r}\right)\tag{7}
$$

$$
m \frac {\mathrm{d} \varphi}{\mathrm{d} s} = \frac {M}{\varDelta} \left(1 - \frac {r _ {\mathrm{g}}}{r}\right) + \frac {r _ {\mathrm{g}} a}{r \varDelta} \mathcal {E} _ {0},\tag{8}
$$

$$
m ^ {2} \left(\frac {\mathrm{d} r}{\mathrm{d} s}\right) ^ {2} = \frac {1}{r ^ {4}} [ (r ^ {2} + a ^ {2}) \mathcal {E} _ {0} - a L ] ^ {2} - \frac {\varDelta}{r ^ {4}} [ (a \mathcal {E} _ {0} - L) ^ {2} + m ^ {2} r ^ {2} ]\tag{9}
$$

---

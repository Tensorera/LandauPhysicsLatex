## 题面

> [中文第 6 卷 · §134 · 第 1 题 · 原书 PDF 第 584 页 · TeX](../../../../ConvertedLatex%28CN%29/06Fluid%20Mechanics/chapters/ch15-ex-s134-problems.tex) / [英文第 6 卷 · §134 · 第 1 题 · 原书 PDF 第 522 页 · TeX](../../../../ConvertedLatex%28EN%29/06Fluid%20Mechanics/chapters/ch15-ex-s134-problems.tex)

求描述一维非定常简单波的相对论流体动力学方程的解。简单波中，各流体量可用同一个状态变量表示，参见 §101。

## 解答

### 解题思路

把能量和动量守恒式都写成同一个状态变量的方程。两式要允许同一个非恒定波形，其系数行列式必须为零。这个条件在流体瞬时静止系中最容易计算，随后可由任一守恒式求出等状态线的速度。

### 能量和流速之间的关系

取度规号差 $(+,-,-,-)$，$x^0=ct$。设 $e$、$p$ 和 $w=e+p$ 分别是流体静止系中的能量密度、压强和焓密度，$v$ 是沿 $x$ 方向的流速。用快度 $\eta=\operatorname{artanh}(v/c)$ 表示四速度的下标分量，即 $u_0=\cosh\eta$、$u_1=-\sinh\eta$。定义

$$
E=T_{00}=w\cosh^2\eta-p,\qquad
F=-T_{01}=w\cosh\eta\sinh\eta,\qquad
S=T_{11}=w\sinh^2\eta+p.
$$

因此沿正 $x$ 方向的能流是 $cF$。两条守恒式为

$$
\frac{1}{c}\partial_t E+\partial_x F=0,\qquad
\frac{1}{c}\partial_t F+\partial_x S=0.
$$

设 $E,F,S$ 都是状态参数 $\lambda(x,t)$ 的函数。代入链式法则，若 $\lambda$ 的时空导数并非同时为零，系数行列式就必须为零，即 $\mathrm dE\,\mathrm dS-(\mathrm dF)^2=0$。在某一状态处，以固定的洛伦兹变换把该状态变到静止系，再比较相邻状态。在这个系中

$$
\mathrm dE=\mathrm de,\qquad
\mathrm dF=w\,\mathrm d\eta,\qquad
\mathrm dS=\mathrm dp.
$$

上述二阶行列式在沿 $x$ 的洛伦兹变换下不变，所以 $\mathrm de\,\mathrm dp=w^2(\mathrm d\eta)^2$。对声学简单波，压强与能量密度沿绝热状态曲线变化。若介质有守恒粒子数，比熵随流体运动，而声学特征线与流体轨迹的速度不同，因此非恒定声学简单波上的每粒子熵为常量。记静止系声速为 $u$，则 $\mathrm dp=(u^2/c^2)\mathrm de$，从而

$$
\boxed{
\operatorname{artanh}\frac{v}{c}
=\operatorname{artanh}\frac{v_*}{c}
\ \pm\frac{1}{c}\int_{e_*}^{e}\frac{u(\tilde e)}{w(\tilde e)}\,\mathrm d\tilde e
}.
$$

这里 $(e_*,v_*)$ 为参考状态。若在上述度规下把 $u_1$ 写成 $+\sinh\eta$，该符号应理解为上标分量 $u^1$，或同时反转快度的定义。使用下标分量时，特征速度从 $-c\,\mathrm dT_{01}/\mathrm dT_{00}$ 求得。

### 特征线和任意波形

能量守恒给出等状态线的速度 $\mathrm dx/\mathrm dt=c\,\mathrm dF/\mathrm dE$。令 $\beta=v/c$、$a=u/c$。在实验室系中，用 $\mathrm d\eta=\pm a\,\mathrm de/w$ 和 $\mathrm dp=a^2\,\mathrm de$ 求得

$$
\begin{aligned}
\mathrm dE&=\cosh^2\eta\,(1\pm a\beta)^2\,\mathrm de,\\
\mathrm dF&=\cosh^2\eta\,(\beta\pm a)(1\pm a\beta)\,\mathrm de.
\end{aligned}
$$

因此，特征速度就是流体速度 $v$ 与静止系声速 $\pm u$ 的相对论合成。沿一条特征线，$v$ 和由状态决定的 $u$ 都是常量，故积分得

$$
\boxed{
x=\frac{v\pm u}{1\pm vu/c^2}\,t+f(v)
}.
$$

两式取相同的符号。任意函数 $f$ 由初始波形确定，在初始波形可局部反解为 $x=f(v)$ 的区间内直接适用。也可以用初始位置标记特征线，这样无需反解初始波形。光滑简单波解适用到同族特征线相交之前。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. In a simple wave, all quantities can be expressed as functions of any one of them (see §101). Writing the equations of motion in the form

$$
\frac {\partial T _ {0 0}}{c \partial t} - \frac {\partial T _ {0 1}}{\partial x} = 0, \quad \frac {\partial T _ {0 1}}{c \partial t} - \frac {\partial T _ {1 1}}{\partial x} = 0,\tag{1}
$$

and supposing $T_{00}, T_{01}, T_{11}$ to be functions of one another, we obtain $\mathrm{d}T_{00}\mathrm{d}T_{11} = (\mathrm{d}T_{01})^2$ . Here we must substitute $T_{00} = eu_0^2 + pu_1^2$ , $T_{01} = wu_0u_1$ , $T_{11} = eu_1^2 + pu_0^2$ , using the fact that $u_1^2 - u_0^2 = -1$ ; it is convenient to introduce a parameter $\eta$ such that $u_0 = \cosh \eta$ , $u_1 = \sinh \eta$ . The result is

$$
\tanh ^ {- 1} (v / c) = \pm (1 / c) \int (u / w) d e,\tag{2}
$$

where $u$ is the velocity of sound. Next, from (1) we find $\partial x / \partial t = c\mathrm{d}T_{01} / \mathrm{d}T_{00}$ , and a calculation of the derivative gives

$$
x = \frac {t (v \pm u)}{1 \pm u v / c ^ {2}} + f (v).\tag{3}
$$

Formulae (2) and (3) give the required solution.

---

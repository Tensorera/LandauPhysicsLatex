## 题面

> [中文第 6 卷 · §132 · 第 1 题 · 原书 PDF 第 577 页 · TeX](../../../../ConvertedLatex%28CN%29/06Fluid%20Mechanics/chapters/ch14-ex-s132-problems.tex) / [英文第 6 卷 · §132 · 第 1 题 · 原书 PDF 第 516 页 · TeX](../../../../ConvertedLatex%28EN%29/06Fluid%20Mechanics/chapters/ch14-ex-s132-problems.tex)

设凝结间断前后的状态分别用下标 $1$ 和 $2$ 表示，$q$ 为单位质量的凝结放热量，$c_1$ 为间断前的声速。假定 $q/c_1^2\ll 1$，求图 136 中凝结绝热线的 $A'O'$ 段和 $AO$ 段上压强比 $p_2/p_1$ 的极限值。

## 解答

### 解题思路

固定上游状态，用质量、动量和能量守恒把下游压强和比容联系起来。两段各有一个端点可以直接由等压或等比容条件求出，另外两个端点则由动量直线与凝结绝热线相切的条件确定。

### 凝结绝热线和两个切点

令 $V_i=1/\rho_i$ 为比容，$j$ 为间断面静止系中单位面积的质量流率。采用本题凝结绝热线所用的定比热比模型，热焓为 $\gamma pV/(\gamma-1)$，凝结使下游的焓基准降低 $q>0$，且 $c_1^2=\gamma p_1V_1$。由动量守恒和能量守恒得

$$
p_2-p_1=j^2(V_1-V_2),\qquad
\frac{\gamma}{\gamma-1}(p_2V_2-p_1V_1)
+\frac{j^2}{2}(V_2^2-V_1^2)=q.
$$

消去 $j^2$，能量式化为

$$
\frac{p_2V_2-p_1V_1}{\gamma-1}
+\frac{p_2+p_1}{2}(V_2-V_1)=q.
$$

引入无量纲变量

$$
x=\frac{p_2}{p_1}-1,\qquad
y=\frac{V_2}{V_1}-1,\qquad
Q=\frac{\gamma(\gamma-1)q}{c_1^2},\qquad
b=\frac{\gamma+1}{2}.
$$

绝热线及对应的质量流率于是为

$$
x+\gamma y+bxy=Q,\qquad
y=\frac{Q-x}{\gamma+bx},\qquad
\frac{j^2V_1}{p_1}=\frac{x(\gamma+bx)}{x-Q}.
$$

在 $p$–$V$ 图上，过上游状态和下游状态的动量直线斜率为 $-j^2$。在切点 $O'$、$O$，该直线的斜率沿绝热线取驻值，因此

$$
\frac{\mathrm d}{\mathrm dx}
\frac{x(\gamma+bx)}{x-Q}
=\frac{bx^2-2bQx-\gamma Q}{(x-Q)^2}=0.
$$

取负根对应 $O'$，正根对应 $O$。在小放热量近似下，

$$
x_{O',O}=Q\mp\sqrt{Q^2+\frac{\gamma Q}{b}}
=\mp\gamma\sqrt{\frac{2(\gamma-1)q}{(\gamma+1)c_1^2}}
+O\!\left(\frac{q}{c_1^2}\right).
$$

### 两段上的压强范围

$A'$ 点满足 $p_2=p_1$，即 $x=0$。沿膨胀段从 $O'$ 到 $A'$，比容减小而压强增大，因为 $\mathrm dy/\mathrm dx=-(\gamma+bQ)/(\gamma+bx)^2<0$。保留切点偏离 $1$ 的首项，得到

$$
\boxed{
1-\gamma\sqrt{\frac{2(\gamma-1)q}{(\gamma+1)c_1^2}}
\le \frac{p_2}{p_1}\le 1
\qquad (A'O')
}.
$$

$A$ 点满足 $V_2=V_1$，即 $x=Q$，是压缩段上 $j^2\to\infty$ 的极限。从 $A$ 到 $O$，比容进一步减小，压强增大，因此

$$
\boxed{
1+\frac{\gamma(\gamma-1)q}{c_1^2}
\le \frac{p_2}{p_1}\le
1+\gamma\sqrt{\frac{2(\gamma-1)q}{(\gamma+1)c_1^2}}
\qquad (AO)
}.
$$

等比容端点的压强偏移是一阶小量，而切点的偏移从平方根阶开始，所以两类端点保留的最低阶不同。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. On the section $A'O'$ of the condensation adiabatic (Fig. 136), the ratio $p_{2}/p_{1}$ increases monotonically from $O'$ to $A'$ , taking values in the range

$$
1 - \gamma \sqrt {[ 2 (\gamma - 1) q / (\gamma + 1) c _ {1} {} ^ {2} ]} \leqslant p _ {2} / p _ {1} \leqslant 1.
$$

On the section AO, this ratio increases from A to O, taking values in the range

$$
1 + \gamma (\gamma - 1) q / c _ {1} ^ {2} \leqslant p _ {2} / p _ {1} \leqslant 1 + \gamma \sqrt {[ 2 (\gamma - 1) q / (\gamma + 1) c _ {1} ^ {2} ]}.
$$

---

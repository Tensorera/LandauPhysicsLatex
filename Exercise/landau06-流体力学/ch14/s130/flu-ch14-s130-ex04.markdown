## 题面

> [中文第 6 卷 · §130 · 第 4 题 · 原书 PDF 第 572 页 · TeX](../../../../ConvertedLatex%28CN%29/06Fluid%20Mechanics/chapters/ch14-ex-s130-problems.tex) / [英文第 6 卷 · §130 · 第 4 题 · 原书 PDF 第 512 页 · TeX](../../../../ConvertedLatex%28EN%29/06Fluid%20Mechanics/chapters/ch14-ex-s130-problems.tex)

一列平面强爆轰波垂直入射到完全刚性的壁面并发生反射。求壁面上的压强（K. P. 斯坦纽科维奇，1946）。

## 解答

### 解题思路

入射爆轰后的产物向壁面运动，反射激波必须把它减速到零。分别用入射波和反射激波的跃变条件表示这同一个速度差，再用产物的普通激波绝热线消去压缩后的比体积。

### 用速度跃变联系入射波和反射波

设状态 1 为入射爆轰前的静止未燃气体，状态 2 为入射波后向壁面运动的产物，状态 3 为反射激波后相对于壁面静止的产物。以 $p_i,V_i$ 表示各态的压强和比体积，令 $\gamma=\gamma_2$ 为产物的比热比。壁面压强就是 $p_3$。

对任一平面间断面，质量和动量守恒给出 $j^2=(p_{\rm 后}-p_{\rm 前})/(V_{\rm 前}-V_{\rm 后})$，而两侧速度差的大小为 $|j|(V_{\rm 前}-V_{\rm 后})$。所以入射波后产物流速 $u_2$ 的平方可分别写成

$$
u_2^2=(p_2-p_1)(V_1-V_2)
     =(p_3-p_2)(V_2-V_3).
$$

入射波按本节的强查普曼–儒盖爆轰处理，取 $p_1\ll p_2$。由 $j^2V_2=\gamma p_2$ 和 $p_2\simeq j^2(V_1-V_2)$ 得 $V_2/V_1\simeq\gamma/(\gamma+1)$，于是

$$
p_2(V_1-V_2)\simeq\frac{p_2V_2}{\gamma}.
$$

### 求反射后的壁面压强

反射激波在已燃产物中传播，其前后气体的成分相同。定比热理想气体的激波绝热线给出

$$
\frac{V_3}{V_2}
=\frac{(\gamma+1)p_2+(\gamma-1)p_3}
       {(\gamma-1)p_2+(\gamma+1)p_3}.
$$

令 $r=p_3/p_2$。则 $1-V_3/V_2=2(r-1)/[(\gamma-1)+(\gamma+1)r]$。代入速度跃变关系并约去 $p_2V_2$，得到

$$
\frac{1}{\gamma}
=\frac{2(r-1)^2}{(\gamma-1)+(\gamma+1)r},
\qquad
2\gamma r^2-(5\gamma+1)r+\gamma+1=0.
$$

反射波是压缩激波，要求 $r>1$，故取较大的根。壁面压强为

$$
\boxed{
p_{\rm 壁}\simeq
p_2\,\frac{5\gamma_2+1+\sqrt{17\gamma_2^2+2\gamma_2+1}}{4\gamma_2}
}.
$$

所给中文式在根号内把一次项写成了 $3\gamma_2$。由上述二次方程，判别式为 $(5\gamma_2+1)^2-8\gamma_2(\gamma_2+1)=17\gamma_2^2+2\gamma_2+1$，与英文对照一致。形式上令 $\gamma_2$ 从 $1$ 增至无穷大，$p_{\rm 壁}/p_2$ 从约 $2.62$ 降至约 $2.28$。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. When a detonation wave is incident on a wall, a reflected shock wave is formed and propagated in the opposite direction, through the combustion products. The calculations are entirely similar to those in §100, Problem 1. With the same notation, we obtain the three relations

$$
\begin{array}{c} p _ {2} (V _ {1} - V _ {2}) = (p _ {3} - p _ {2}) (V _ {2} - V _ {3}), \qquad V _ {2} / V _ {1} = \gamma_ {2} / (\gamma_ {2} + 1), \\ \frac {V _ {3}}{V _ {2}} = \frac {(\gamma_ {2} + 1) p _ {2} + (\gamma_ {2} - 1) p _ {3}}{(\gamma_ {2} - 1) p _ {2} + (\gamma_ {2} + 1) p _ {3}}; \end{array}
$$

here we have neglected $p_{1}$ in comparison with $p_{2}$ , but $p_{2}$ and $p_{3}$ are of the same order of magnitude. Eliminating the volumes, we obtain a quadratic equation for $p_{3}$ , and must take the root which is greater than $p_{2}$ :

$$
\frac {p _ {3}}{p _ {2}} = \frac {5 \gamma_ {2} + 1 + \sqrt {\left(1 7 \gamma_ {2} ^ {2} + 2 \gamma_ {2} + 1\right)}}{4 \gamma_ {2}}.
$$

It should be noted that this quantity is almost independent of $\gamma_{2}$ , varying from 2·6 to 2·3 as $\gamma_{2}$ varies from 1 to $\infty$ .

---

## 题面

> [英文第 2 卷 · §113 · 第 2 题 · 原书 PDF 第 378 页 · TeX](../../../../ConvertedLatex%28EN%29/02The%20Classical%20Theory%20of%20Fields/chapters/ch12-ex-s113-problems.tex)

设均匀分布的物质处在英文版式（113.25）的度规中。沿用[前一题](../../ch14/s117/fld-ch14-s117-ex03.markdown)的条件，求接近奇点时物质的能量密度如何随时间变化，以及在一个振荡时代内增长多少倍。记时代的两个端点为 $t_0>t_1$，朝奇点演化时 $t$ 减小。

## 解答

### 解题思路

前一题已经把密度写成两个横向尺度因子乘积的函数。先把 $a$ 和 $b$ 相乘，振荡项在一阶会相互抵消。这样只需要跟踪它们共同的缓慢变化，再用式（113.26）把参数换成时间。

### 从守恒关系消去速度

记静止系能量密度为 $\varepsilon$，超相对论物质的压强为 $p=\varepsilon/3$。在前一题的近似下，流体对度规的反作用可以忽略，第三主轴的物理速度分量占优。前一题的两个守恒关系给出

$$
abc\,u_0\varepsilon^{3/4}=\text{常数},
\qquad |u_3|\varepsilon^{1/4}=\text{常数}.
$$

这里的 $c$ 是第三个尺度因子。用四速度的归一化条件 $u_0\simeq |u_3|/c$，消去 $u_0$ 和 $u_3$，就得到 $ab\sqrt{\varepsilon}\simeq\text{常数}$，即前一题的式（3）：

$$
\varepsilon\propto (ab)^{-2}.
$$

### 换回时间变量

式（113.25）给出

$$
a,b \simeq a_0\sqrt{\frac{\xi}{\xi_0}}
\left[1\pm\frac{A}{\sqrt{\xi}}\sin(\xi-\xi_0)\right].
$$

两个括号相乘，一阶项抵消。在原式保留的精度内，$ab\simeq a_0^2\xi/\xi_0$。再由 $t/t_0=\exp[-A^2(\xi_0-\xi)]$ 得

$$
\frac{\varepsilon(t)}{\varepsilon(t_0)}
\simeq\left(\frac{\xi_0}{\xi}\right)^2
=\left[1-\frac{\ln(t_0/t)}{A^2\xi_0}\right]^{-2}.
$$

一个长振荡时代内，$\xi$ 从 $\xi_0\gg1$ 减到 $\xi_1\sim1$。靠近末端时只能估计量级。由于 $\ln(t_0/t_1)=A^2(\xi_0-\xi_1)$，固定振幅参数 $A$ 时，增长倍数满足

$$
\boxed{\frac{\varepsilon(t_1)}{\varepsilon(t_0)}
\sim\xi_0^2\sim\ln^2(t_0/t_1).}
$$

这里的 $\sim$ 表示主阶标度，比例常数取决于振幅及端点的选择。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

Solution: With the functions a and b from (113.25), we find from (3): $\varepsilon \sim \xi^{-2}$ . Through the whole time when $\xi$ varies from $\xi_{0}$ to $\xi \sim 1$ , the density increases by a factor $\xi_{0}^{2}$ . Considering the connection (113.26) between $\xi$ and t, this means an increase by the factor $\ln^{2}(t_{0}/t_{1})$ , where $t_{0}$ and $t_{1}$ are the upper and lower limits of the era in terms of the time t.

[Source: The Classical Theory of Fields, §113, Problem 2, English PDF p. 378.]

---

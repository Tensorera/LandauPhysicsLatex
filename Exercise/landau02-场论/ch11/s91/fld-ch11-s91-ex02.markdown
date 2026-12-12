## 题面

> [中文第 2 卷 · §91 · 第 2 题 · 原书 PDF 第 305 页 · TeX](../../../../ConvertedLatex%28CN%29/02The%20Classical%20Theory%20of%20Fields/chapters/ch11-ex-s91-problems.tex)

在四维电流为零的区域内，采用洛伦兹规范，写出四维电磁势 $A_i$ 所满足的麦克斯韦方程。

## 解答

### 解题思路

把 $F_{ik}$ 写成四维势的反对称导数，再代入无源方程 $\nabla^kF_{ik}=0$。洛伦兹规范令势的散度为零，要用上这一条件，需要交换一项中的两个协变导数，由此产生里奇曲率项。

### 四维势的波动方程

洛伦兹规范为 $\nabla_i A^i=0$。无挠性使联络项在反对称组合中抵消，因此

$$
F_{ik}=\partial_i A_k-\partial_k A_i
      =\nabla_i A_k-\nabla_k A_i.
$$

这样写出的 $F_{ik}$ 自动满足齐次麦克斯韦方程。有源方程在四维电流为零时给出

$$
0=\nabla^k F_{ik}
 =\nabla^k\nabla_i A_k-\nabla^k\nabla_k A_i.
$$

取里奇张量为 $R_{ik}=R^l{}_{ilk}$。协变导数的对易子作用在协变矢量上时有 $([\nabla_l,\nabla_i]A)_k=-R^m{}_{kli}A_m$。利用度规相容性和曲率张量第一对指标的反对称性，

$$
\begin{aligned}
\nabla^k\nabla_i A_k-\nabla_i(\nabla^k A_k)
&=-g^{kl}R^m{}_{kli}A_m\\
&=g^{kl}R_{kpli}A^p
=R_{pi}A^p.
\end{aligned}
$$

因此所求方程组为

$$
\boxed{
\nabla^k\nabla_k A_i-R_{ik}A^k=0,\qquad
\nabla_i A^i=0.
}
$$

在平直时空的惯性直角坐标中，曲率与联络系数均为零，第一式回到通常的四维势波动方程。

## 原始解答

> 本题按中文版收录，以下为中文原解的扫描识别文本。 公式和符号可对照上方原页链接核查。

解：条件（46.9）的协变推广具有如下形式：

$$
A ^ {i} _ {; i} = 0.\tag{1}
$$

使用公式（91.7），麦克斯韦方程组可以写成

$$
F _ {i k} ^ {; k} = A _ {k; i} ^ {; k} - A _ {i; k} ^ {; k} = {A_{k}}{}^{;k}{}_{;i} + A ^ {m} R _ {i m} - A _ {i; k} ^ {; k} = 0,
$$

其中包含的 $R_{ik}$ 来自（92.6）．于是按照（1）式：

$$
A _ {i; k} ^ {; k} - R _ {i k} A ^ {k} = 0.\tag{2}
$$

---

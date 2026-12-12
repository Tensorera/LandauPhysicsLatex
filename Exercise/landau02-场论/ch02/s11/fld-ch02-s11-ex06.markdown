## 题面

> [中文第 2 卷 · §11 · 第 6 题 · 原书 PDF 第 51 页 · TeX](../../../../ConvertedLatex%28CN%29/02The%20Classical%20Theory%20of%20Fields/chapters/ch02-ex-s11-problems.tex) / [英文第 2 卷 · §11 · 第 6 题 · 原书 PDF 第 45 页 · TeX](../../../../ConvertedLatex%28EN%29/02The%20Classical%20Theory%20of%20Fields/chapters/ch02-ex-s11-problems.tex)

一个质量为 $M$ 的静止粒子衰变为三个粒子，质量分别为 $m_1,m_2,m_3$。求其中任意一个指定的子粒子能够带走的最大能量。取 $c=1$。

## 解答

### 解题思路

把另外两个子粒子作为整体处理，指定粒子的能量就由这个整体的不变质量决定。要使指定粒子带走最多能量，需要找出反冲整体的不变质量下限。

### 反冲系统的不变质量与能量上限

以粒子 1 为所考察的粒子。记母粒子和三个子粒子的四动量分别为 $P$、$p_1,p_2,p_3$，令 $Q=p_2+p_3=P-p_1$。在母粒子静止系中，$P=(M,\boldsymbol 0)$，粒子 1 的能量为 $\mathcal E_1$，所以

$$
Q^2=(P-p_1)^2=M^2+m_1^2-2M\mathcal E_1,
\qquad
\mathcal E_1=\frac{M^2+m_1^2-Q^2}{2M}.
$$

若反冲系统具有静止系，在该系中两粒子的动量分别为 $\boldsymbol k$ 和 $-\boldsymbol k$。它们的总能量就是反冲系统的不变质量，因而

$$
\sqrt{Q^2}
=\sqrt{m_2^2+|\boldsymbol k|^2}
 +\sqrt{m_3^2+|\boldsymbol k|^2}
\ge m_2+m_3.
$$

当 $m_2,m_3>0$ 时，$\boldsymbol k=0$ 取到等号。这表示两粒子在反冲系统中都静止，在母粒子静止系中以同一速度共同反冲。代入最小的 $Q^2$，得到

$$
\boxed{\mathcal E_{1,\max}
=\frac{M^2+m_1^2-(m_2+m_3)^2}{2M}.}
$$

一般地，对指定粒子 $i$，把 $m_1$ 换成 $m_i$，括号中取另外两个粒子的质量之和即可。若反冲对中恰有一个零质量粒子，在两者能量都为正的条件下，等号只能在零质量粒子能量趋于零的极限中逼近，此时公式给出能量上确界。若反冲对均为零质量粒子，则两者同向传播时 $Q^2=0$，可以取到端点。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

Solution: The particle $m_{1}$ has its maximum energy if the system of the other two particles $m_{2}$ and $m_{3}$ has the least possible mass; the latter is equal to the sum $m_{2} + m_{3}$ (and corresponds to the case where the two particles move together with the same velocity). Having thus reduced the problem to the decay of a body into two parts, we obtain from (11.3):

$$
\mathcal {E} _ {1 \max} = \frac {M ^ {2} + m _ {1} ^ {2} - (m _ {2} + m _ {3}) ^ {2}}{2 M}.
$$

[Source: The Classical Theory of Fields, §11, Problem 6, English PDF p. 45.]

---

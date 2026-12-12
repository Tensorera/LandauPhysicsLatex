## 题面

> [中文第 3 卷 · §62 · 第 2 题 · 原书 PDF 第 228 页 · TeX](../../../../ConvertedLatex%28CN%29/03Quantum%20Mechanics/chapters/ch09-ex-s62-problems.tex) / [英文第 3 卷 · §62 · 第 2 题 · 原书 PDF 第 247 页 · TeX](../../../../ConvertedLatex%28EN%29/03Quantum%20Mechanics/chapters/ch09-ex-s62-problems.tex)

与上一题相同，把电子间相互作用视为微扰，求三个电子的一阶交换分裂。设三个电子分别占据三个归一且相互正交的轨道，只考虑这一固定轨道占据。每对轨道 $ab$ 的直接积分给出公共位移，交换积分 $J_{ab}$ 给出自旋相关项 $-J_{ab}(\tfrac12\mathbb 1+2\hat{\mathbf s}_a\cdot\hat{\mathbf s}_b)$。自旋算符以 $\hbar$ 为单位。

## 解答

### 解题思路

在三个自旋全向上的态中，每个成对交换算符都容易求值，直接给出 $S=\tfrac32$ 的能量。再到只有一个自旋向下的三维子空间，利用同一多重态已经占据其中一个方向，把剩余两个能级化成二次方程。

### 四重态的能量和单个向下自旋的矩阵

略去公共的直接位移，交换微扰为

$$
\hat V_{\mathrm{ex}}=-J_{12}\hat P_{12}^{(\mathrm{spin})}
-J_{13}\hat P_{13}^{(\mathrm{spin})}
-J_{23}\hat P_{23}^{(\mathrm{spin})}.
$$

在 $M_S=\tfrac32$ 的态 $|\uparrow\uparrow\uparrow\rangle$ 中，任意一对自旋交换后状态都不变。因为 $\hat V_{\mathrm{ex}}$ 对整体自旋旋转不变，$S=\tfrac32$ 四重态的所有分量共享同一位移

$$
\Delta E_{3/2}=-K,\qquad K=J_{12}+J_{13}+J_{23}.
$$

在 $M_S=\tfrac12$ 子空间，令 $|1\rangle,|2\rangle,|3\rangle$ 分别表示第 $1,2,3$ 个轨道的自旋向下，其余两个自旋向上。$\hat P_{ab}^{(\mathrm{spin})}$ 互换 $|a\rangle$ 与 $|b\rangle$，并保持第三个基矢不动。因此

$$
V=
-\begin{pmatrix}
J_{23}&J_{12}&J_{13}\\
J_{12}&J_{13}&J_{23}\\
J_{13}&J_{23}&J_{12}
\end{pmatrix}.
$$

每一行的和都是 $-K$，所以对称组合 $(|1\rangle+|2\rangle+|3\rangle)/\sqrt3$ 的本征值为 $-K$。将总自旋降算符作用于全向上的态也会得到这一组合，故它是 $S=\tfrac32$ 的 $M_S=\tfrac12$ 分量。与它正交的两个方向属于 $S=\tfrac12$。

### 两个双重态的能量

记正交子空间的两个本征值为 $\lambda_+$ 和 $\lambda_-$。由 $\operatorname{tr}V=-K$，扣除四重态已知的本征值，得到 $\lambda_++\lambda_-=0$。矩阵为实对称矩阵，因此 $\operatorname{tr}V^2$ 是全部矩阵元的平方和，

$$
\operatorname{tr}V^2=3(J_{12}^2+J_{13}^2+J_{23}^2).
$$

扣除已知本征值的平方，再利用 $\lambda_-=-\lambda_+$，得

$$
2\lambda_+^2
=3(J_{12}^2+J_{13}^2+J_{23}^2)-K^2.
$$

于是两个 $S=\tfrac12$ 双重态的一阶交换位移为

$$
\boxed{\displaystyle
\Delta E_{1/2,\pm}
=\pm\sqrt{J_{12}^2+J_{13}^2+J_{23}^2
-J_{12}J_{13}-J_{12}J_{23}-J_{13}J_{23}}.
}
$$

根号内等于三个成对交换积分之差的平方和的一半，因而非负。三个 $J_{ab}$ 相等时，两个双重态重合在零交换位移处，四重态的交换位移为 $-3J_{12}$。一般情形下有一个四重态和两个双重态，共八个自旋态，给出至多三个不同能级。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. Using formula (1), Problem 1, we can write the operator of pairwise exchange interaction in a system of three electrons as

$$
\hat {V} _ {\text { exch }} = - \Sigma J _ {a b} (\frac {1}{2} + 2 \hat {s} _ {a}, \hat {s} _ {b}),\tag{1}
$$

where the summation is over pairs of particles 12, 13 and 23. The matrix elements of the operators $\hat{\mathbf{s}}_a$ . $\hat{\mathbf{s}}_b$ between states with different values of the pair of numbers $\sigma_a$ , $\sigma_b$ are given by formulae (55.6) as

$$
\langle \frac {1}{2}, \frac {1}{2} | s _ {a}. s _ {b} | \frac {1}{2}, \frac {1}{2} \rangle = \frac {1}{4}, \quad \langle \frac {1}{2}, - \frac {1}{2} | s _ {a}. s _ {b} | \frac {1}{2}, - \frac {1}{2} \rangle = - \frac {1}{4}, \quad \langle \frac {1}{2}, - \frac {1}{2} | s _ {a}. s _ {b} | - \frac {1}{2}, \frac {1}{2} \rangle = \frac {1}{2}.
$$

We first determine the energy corresponding to the greatest possible value of the total-spin component $M_S = o_1 + o_2 + o_3$ , viz. $M_S = 3/2$ . This gives the energy of the state with total spin $S = 3/2$ . On calculating the corresponding diagonal matrix element of the operator (1), we find

$$
\Delta E _ {3 / 2} = - (J _ {1 2} + J _ {1 3} + J _ {2 3}).
$$

Next we take states with $M_S = \frac{1}{2}$ . This value can occur in three ways, depending on which of the numbers $a_1, a_2, a_3$ is $-\frac{1}{2}$ (the other two being 1). Thus for these states we should have a secular equation of the third degree. The calculation can, however, be simplified immediately by noting that one of the roots of this equation must correspond to the energy already found for the state with $S = \frac{1}{2}$ , and the secular equation must therefore have the factor $\Delta S - \Delta E_{3/2}$ . In this way the calculation of the free term in the cubic equation can be avoided.†

The leading terms of the equation are found to be

$$
\begin{array}{r} (\Delta E) ^ {3} + (J _ {1 2} + J _ {1 3} + J _ {2 3}) (\Delta E) ^ {2} + [ J _ {1 2} J _ {1 3} + J _ {1 2} J _ {2 3} + J _ {1 3} J _ {2 3} - \\ - (J _ {1 2} ^ {2} + J _ {1 3} ^ {2} + J _ {2 3} ^ {2}) ] \Delta E + \ldots = 0. \end{array}
$$

Dividing by $\Delta E + J_{12} + J_{13} + J_{23}$ , we find the two energy levels corresponding to states with spins $S = \frac{1}{2}$ :

$$
\Delta E _ {1 / 2} = \pm [ (J _ {1 2} ^ {2} + J _ {1 3} ^ {2} + J _ {2 3} ^ {2}) - J _ {1 2} J _ {1 3} - J _ {1 2} J _ {2 3} - J _ {1 3} J _ {2 3} ] ^ {1 / 2}.
$$

Thus there are three energy levels, in accordance with the calculation in §63. Problem 1.

Original footnotes

† This device is particularly useful in similar calculations for systems with a larger number of particles.

[Source: Quantum Mechanics, §62, Problem 2, English PDF pp. 247–248.]

---

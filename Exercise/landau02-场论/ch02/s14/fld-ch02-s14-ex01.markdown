## 题面

> [中文第 2 卷 · §14 · 第 1 题 · 原书 PDF 第 60 页 · TeX](../../../../ConvertedLatex%28CN%29/02The%20Classical%20Theory%20of%20Fields/chapters/ch02-ex-s14-problems.tex) / [英文第 2 卷 · §14 · 第 1 题 · 原书 PDF 第 53 页 · TeX](../../../../ConvertedLatex%28EN%29/02The%20Classical%20Theory%20of%20Fields/chapters/ch02-ex-s14-problems.tex)

一个物体（粒子系统）在参考系 $K$ 中以速度 $\mathbf V$ 运动，角动量为 $\mathbf M$；在物体整体静止的参考系 $K_0$ 中，角动量为 $\mathbf M^{(0)}$。求两者之间的关系。两种角动量都相对于同一个参考点定义，即物体在 $K_0$ 系中的惯性中心。

提示：在 $K_0$ 系中，总动量为零，角动量与参考点的选择无关。在物体运动的 $K$ 系中，总动量非零，角动量随参考点的选择而变。

## 解答

### 解题思路

三维角动量是四维角动量张量的空间分量。先用静止系中的零总动量和惯性中心条件求出时间—空间分量，再看沿 $\mathbf V$ 方向的洛伦兹变换如何作用于空间分量。

### 惯性中心处的角动量张量

设 $x^\mu=(ct,\mathbf r)$、$p^\mu=(\mathcal E/c,\mathbf p)$。对于题中作为整体处理的孤立系统，角动量张量取为
$$
M^{\mu\nu}=\sum_a(x_a^\mu p_a^\nu-x_a^\nu p_a^\mu).
$$
这里使用的是系统的守恒总角动量。若内部相互作用的场也携带能量和动量，总量应计入相应的场贡献。取惯性中心在 $K_0$ 中的位置为原点，两系坐标原点重合的事件取在该中心的世界线上。在 $K_0$ 中，总动量为零，且按惯性中心的定义，$\sum_a\mathcal E_a^{(0)}\mathbf r_a^{(0)}=0$。于是
$$
M^{(0)0i}=ct_0\sum_a p_a^{(0)i}
-\frac{1}{c}\sum_a\mathcal E_a^{(0)}r_a^{(0)i}=0.
$$

### 变换到物体运动的参考系

令 $x$ 轴沿 $\mathbf V$，记 $\beta=|\mathbf V|/c$、$\gamma_V=1/\sqrt{1-\beta^2}$。从 $K_0$ 到 $K$ 的变换混合指标 $0$ 与 $1$，而指标 $2$ 与 $3$ 对应的方向保持原样。因此
$$
\begin{aligned}
M^{12}&=\gamma_V(M^{(0)12}+\beta M^{(0)02})=\gamma_V M^{(0)12},\\
M^{13}&=\gamma_V(M^{(0)13}+\beta M^{(0)03})=\gamma_V M^{(0)13},\\
M^{23}&=M^{(0)23}.
\end{aligned}
$$
按 $\mathbf M=\sum_a\mathbf r_a\times\mathbf p_a$ 的分量对应关系，$(M_x,M_y,M_z)=(M^{23},M^{31},M^{12})$。所以
$$
\boxed{\mathbf M_\parallel=\mathbf M^{(0)}_\parallel,\qquad
\mathbf M_\perp=\gamma_V\mathbf M^{(0)}_\perp},
$$
其中平行和垂直均相对于 $\mathbf V$。中文材料结果的首项把左端误写成了 $M_z$。由 $M^{23}$ 对应 $x$ 分量可知，首项应为 $M_x=M_x^{(0)}$。

若把参考点平移 $\mathbf a$，角动量变为 $\mathbf M-\mathbf a\times\mathbf P_{\mathrm{tot}}$。因此 $K_0$ 系中平移参考点没有影响，而 $K$ 系中的关系式须使用题设指定的参考点。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

Solution: The $K_{0}$ system moves relative to the $K$ system with velocity $\mathbf{V}$ ; we choose its direction for the $x$ axis. The components of $M^{ik}$ that we want transform according to the formulas (see problem 2 in § 6):

$$
M ^ {1 2} = \frac {M ^ {(0) 1 2} + \frac {V}{c} M ^ {(0) 0 2}}{\sqrt {1 - \frac {V ^ {2}}{c ^ {2}}}}, \quad M ^ {1 3} = \frac {M ^ {(0) 1 3} + \frac {V}{c} M ^ {(0) 0 3}}{\sqrt {1 - \frac {V ^ {2}}{c ^ {2}}}}, \quad M ^ {2 3} = M ^ {(0) 2 3}.
$$

Since the origin of coordinates was chosen at the center of inertia of the body (in the $K_{0}$ system), in that system $\Sigma E r = 0$ , and since in that system $\Sigma p = 0$ , $M^{(0)02} = M^{(0)03} = 0$ . Using the connection between the components of $M^{ik}$ and the vector M, we find for the latter:

$$
M _ {x} = M _ {x} ^ {(0)}, \quad M _ {y} = \frac {M _ {y} ^ {(0)}}{\sqrt {1 - \frac {V ^ {2}}{c ^ {2}}}}, \quad M _ {z} = \frac {M _ {z} ^ {(0)}}{\sqrt {1 - \frac {V ^ {2}}{c ^ {2}}}}.
$$

† We remind the reader that although in the system $K_0$ (in which $\Sigma \mathbf{p} = 0$ ) the angular momentum is independent of the choice of the point with respect to which it is defined, in the $K$ system (in which $\Sigma \mathbf{p} \neq 0$ ) the angular momentum does depend on this choice (see Mechanics, § 9).

[Source: The Classical Theory of Fields, §14, Problem 1, English PDF pp. 53–54.]

---

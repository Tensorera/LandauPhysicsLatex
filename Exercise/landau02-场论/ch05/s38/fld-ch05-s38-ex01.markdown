## 题面

> [中文第 2 卷 · §38 · 第 1 题 · 原书 PDF 第 117 页 · TeX](../../../../ConvertedLatex%28CN%29/02The%20Classical%20Theory%20of%20Fields/chapters/ch05-ex-s38-problems.tex) / [英文第 2 卷 · §38 · 第 1 题 · 原书 PDF 第 105 页 · TeX](../../../../ConvertedLatex%28EN%29/02The%20Classical%20Theory%20of%20Fields/chapters/ch05-ex-s38-problems.tex)

在参考系 $K$ 中，两个电荷以相同的恒定速度 $\boldsymbol V$ 运动。求它们之间的力在 $K$ 系中的表达式。

## 解答

### 解题思路

先在两电荷的共同静止系中写出电荷 $e_2$ 的库仑场，再把场变换回 $K$ 系。代入洛伦兹力后，磁力只修正垂直于运动方向的分量。

### 运动电荷产生的场

采用高斯单位制。记 $\boldsymbol R$ 为 $K$ 系同一时刻从 $e_2$ 指向 $e_1$ 的位移，$R=|\boldsymbol R|$，$\theta$ 为 $\boldsymbol R$ 与 $\boldsymbol V$ 的夹角。以 $\boldsymbol V$ 为 $x$ 轴，令 $\boldsymbol R$ 位于 $xy$ 平面。记 $\beta=V/c$、$\gamma=(1-\beta^2)^{-1/2}$。在两电荷的共同静止系中，它们的间距分量为

$$
R_x'=\gamma R\cos\theta,\qquad R_y'=R\sin\theta.
$$

两电荷在该系中的位置固定，因此可以直接用这两个分量计算静电场 $\boldsymbol E_2'=e_2\boldsymbol R'/R'^3$，且 $\boldsymbol H_2'=0$。变回 $K$ 系时，$E_{2x}=E_{2x}'$、$E_{2y}=\gamma E_{2y}'$。再代入 $R'^2=\gamma^2 R^2(1-\beta^2\sin^2\theta)$，得到

$$
\boldsymbol E_2=
\frac{e_2(1-\beta^2)}{R^3(1-\beta^2\sin^2\theta)^{3/2}}\boldsymbol R,
\qquad
\boldsymbol H_2=\frac{\boldsymbol V}{c}\times\boldsymbol E_2.
$$

### 洛伦兹力的纵向和横向分量

电荷 $e_1$ 所受的力为

$$
\begin{aligned}
\boldsymbol F
&=e_1\left(\boldsymbol E_2+\frac{\boldsymbol V}{c}\times\boldsymbol H_2\right)\\
&=e_1(1-\beta^2)\boldsymbol E_2
+\frac{e_1}{c^2}\boldsymbol V(\boldsymbol V\cdot\boldsymbol E_2).
\end{aligned}
$$

第二项补回了纵向电力中的 $\beta^2$ 部分，因此 $F_x=e_1E_{2x}$，而 $F_y=e_1(1-\beta^2)E_{2y}$。代入电场得

$$
\boxed{
\begin{aligned}
F_x&=\frac{e_1e_2}{R^2}\,
\frac{(1-\beta^2)\cos\theta}{(1-\beta^2\sin^2\theta)^{3/2}},\\
F_y&=\frac{e_1e_2}{R^2}\,
\frac{(1-\beta^2)^2\sin\theta}{(1-\beta^2\sin^2\theta)^{3/2}},\\
F_z&=0.
\end{aligned}
}
$$

交换两个电荷时，$\boldsymbol R$ 反向，力也反向。$V\to0$ 时恢复库仑力。这里的场由给定的匀速轨迹产生，所得力是该运动条件下的相互作用力。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

Solution: We shall determine the force F by computing the force acting on one of the charges $(e_{1})$ in the field produced by the other $(e_{2})$ . Using (38.9), we have

$$
\mathbf {F} = e _ {1} \mathbf {E} _ {2} + \frac {e _ {1}}{c} \mathbf {V} \times \mathbf {H} _ {2} = e _ {1} \left(1 - \frac {V ^ {2}}{c ^ {2}}\right) \mathbf {E} _ {2} + \frac {e _ {1}}{c ^ {2}} \mathbf {V} (\mathbf {V} \cdot \mathbf {E} _ {2}).
$$

Substituting for $E_{2}$ from (38.8), we get for the components of the force in the direction of motion $(F_{x})$ and perpendicular to it $(F_{y})$ :

$$
F _ {x} = \frac {e _ {1} e _ {2}}{R ^ {2}} \frac {\left(1 - \frac {V ^ {2}}{c ^ {2}}\right) \cos \theta}{\left(1 - \frac {V ^ {2}}{c ^ {2}} \sin^ {2} \theta\right) ^ {3 / 2}}, \quad F _ {y} = \frac {e _ {1} e _ {2}}{R ^ {2}} \frac {\left(1 - \frac {V ^ {2}}{c ^ {2}}\right) ^ {2} \sin \theta}{\left(1 - \frac {V ^ {2}}{c ^ {2}} \sin^ {2} \theta\right) ^ {3 / 2}},
$$

where R is the radius vector from $e_{2}$ to $e_{1}$ , and $\theta$ is the angle between R and V.

[Source: The Classical Theory of Fields, §38, Problem 1, English PDF p. 105.]

---

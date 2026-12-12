## 题面

> [中文第 8 卷 · §41 · 第 3 题 · 原书 PDF 第 200 页 · TeX](../../../../ConvertedLatex%28CN%29/08Electrodynamics%20of%20Continuous%20Media/chapters/ch05-ex-s41-problems.tex) / [英文第 8 卷 · §41 · 第 3 题 · 原书 PDF 第 158 页 · TeX](../../../../ConvertedLatex%28EN%29/08Electrodynamics%20of%20Continuous%20Media/chapters/ch05-ex-s41-problems.tex)

一个多晶铁磁体由具有立方对称性的微晶组成，各微晶的晶轴在空间中均匀随机取向。采用高斯单位制，把它置于强磁场 $H\gg 4\pi M$ 中，其中 $M$ 为微晶的饱和磁化强度。求对微晶平均后的磁化强度。

## 解答

### 解题思路

在各微晶的立方晶轴坐标中，先求各向异性造成的磁化横向分量。纵向磁化的损失正比于偏角平方，因此只需把磁化方向求到各向异性的第一阶，再对磁场在晶轴坐标中的方向作球面平均。

### 求立方各向异性引起的偏角

取 $x,y,z$ 轴为微晶的立方晶轴。用 $\beta$ 表示四次立方各向异性的系数，方向相关的能量密度为

$$
f=-\frac{\beta}{4}(M_x^4+M_y^4+M_z^4)
-\boldsymbol H\cdot\boldsymbol M.
$$

若以 $K$ 表示方向余弦形式 $K(m_x^2m_y^2+m_y^2m_z^2+m_z^2m_x^2)$ 的系数，其中 $m_i=M_i/M$，则由 $(m_x^2+m_y^2+m_z^2)^2=1$ 可知，两种能量形式在相差一个常数的意义下等价，且 $K=\beta M^4/2$。英文材料中的 $M^2$ 与这一能量表达式及 $K$ 的能量密度量纲不符。

记 $\boldsymbol u=\boldsymbol H/H$，用拉格朗日乘子 $\lambda$ 处理 $\boldsymbol M^2=M^2$ 的约束，得

$$
\lambda M_i=H_i+\beta M_i^3,\qquad i=x,y,z.
$$

当 $\epsilon=|\beta|M^3/H\ll1$ 时，零阶解为 $\boldsymbol M=M\boldsymbol u$、$\lambda=H/M$。将驻值方程投影到垂直于 $\boldsymbol u$ 的平面，记 $\boldsymbol v=(u_x^3,u_y^3,u_z^3)$，得到一阶横向分量

$$
\frac{\boldsymbol M_\perp}{M}
=\frac{\beta M^3}{H}
\bigl[\boldsymbol v-\boldsymbol u(\boldsymbol u\cdot\boldsymbol v)\bigr]
+O(\epsilon^2).
$$

设 $\vartheta$ 为 $\boldsymbol M$ 与 $\boldsymbol H$ 的夹角。由 $\sin\vartheta=|\boldsymbol M_\perp|/M$，也可用叉积求偏角平方，

$$
\vartheta^2
=\frac{\beta^2M^6}{H^2}|\boldsymbol v\times\boldsymbol u|^2
+O(\epsilon^3)
=\frac{\beta^2M^6}{H^2}
\sum_{\mathrm{cyc}}u_x^2u_y^2(u_x^2-u_y^2)^2
+O(\epsilon^3),
$$

其中求和遍及 $(x,y)$、$(y,z)$、$(z,x)$ 三对指标。

### 球面平均与趋近饱和的规律

晶轴均匀随机取向，等价于在晶轴坐标中对 $\boldsymbol u$ 作球面平均。为求所需的两个矩，可取 $u_z=t$、$u_x=\sqrt{1-t^2}\cos\phi$、$u_y=\sqrt{1-t^2}\sin\phi$，球面平均的测度为 $\mathrm dt\,\mathrm d\phi/(4\pi)$。径向公共因子和两个方位角平均分别为

$$
\frac12\int_{-1}^1(1-t^2)^4\,\mathrm dt=\frac{128}{315},
\qquad
\overline{\cos^6\phi\sin^2\phi}^{\,\phi}=\frac{5}{128},
\qquad
\overline{\cos^4\phi\sin^4\phi}^{\,\phi}=\frac{3}{128},
$$

其中上标 $\phi$ 表示只在 $\phi$ 上取均匀平均。因此 $\overline{u_x^6u_y^2}=1/63$、$\overline{u_x^4u_y^4}=1/105$。展开偏角平方中的每一项，利用三个循环项的平均值相等，得到

$$
\overline{\sum_{\mathrm{cyc}}u_x^2u_y^2(u_x^2-u_y^2)^2}
=3\left(\frac{2}{63}-\frac{2}{105}\right)=\frac{4}{105}.
$$

平均磁化沿外场方向，其大小为 $M\overline{\cos\vartheta}$。保留偏角平方项，

$$
\boxed{
\overline{\boldsymbol M}
=M\left[1-\frac{2\beta^2M^6}{105H^2}
+O(\epsilon^3)\right]\frac{\boldsymbol H}{H}.
}
$$

立方对称微晶的平均磁化也从低于饱和值的一侧按 $H^{-2}$ 的规律趋于饱和。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. The conditions for a minimum of the expression

$$
- \frac {1}{4} \beta (M _ {x} ^ {4} + M _ {y} ^ {4} + M _ {z} ^ {4}) - (H _ {x} M _ {x} + H _ {y} M _ {y} + H _ {z} M _ {z}),
$$

with $K = \frac{1}{2}\beta M^2$ in (40.7) and the subsidiary condition $M_x^2 + M_y^2 + M_z^2 =$ constant, are

$$
\beta M _ {x} ^ {3} + H _ {x} = \lambda M _ {x}, \beta M _ {y} ^ {3} + H _ {y} = \lambda M _ {y}, \beta M _ {z} ^ {3} + H _ {z} = \lambda M _ {z},
$$

where $\lambda$ is an undetermined Lagrange multiplier. For large $H$ , we therefore have

$$
M _ {x} \cong \frac {1}{\lambda} H _ {x} + \frac {1}{\lambda^ {4}} \beta H _ {x} ^ {3} + \dots . \text { etc. }.
$$

adding the squares of the three equations, we obtain $M^2 \cong H^2 / \lambda^2$ , i.e. $\lambda \cong H / M$ . The angle $\vartheta$ between $M$ and $H$ is found from

$$
\begin{array}{r l} \vartheta^ {2} & \cong \sin^ {2} \vartheta = \frac {(\mathbf {M} \times \mathbf {H}) ^ {2}}{M ^ {2} H ^ {2}} \\ & = \frac {\beta^ {2} M ^ {6}}{H ^ {1 0}} \sum H _ {x} ^ {2} H _ {y} ^ {2} (H _ {x} ^ {2} - H _ {y} ^ {2}) ^ {2}, \end{array}
$$

where the summation is over cyclic permutations of the suffixes $x, y, z$ . Averaging this expression over the orientations of the crystallites is equivalent to averaging over directions of the vector $\mathbf{H}$ . The latter averaging is effected by integrating over the angles which specify the direction of $\mathbf{H}$ , and the result is

$$
\bar {M} = M (1 - \overline {{\frac {1}{2}}} \vartheta^ {2}) = M \left(1 - \frac {2 \beta^ {2} M ^ {6}}{1 0 5 H ^ {2}}\right).
$$

---

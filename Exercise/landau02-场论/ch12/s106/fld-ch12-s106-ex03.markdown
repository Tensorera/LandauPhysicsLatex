## 题面

> [中文第 2 卷 · §106 · 第 3 题 · 原书 PDF 第 393 页 · TeX](../../../../ConvertedLatex%28CN%29/02The%20Classical%20Theory%20of%20Fields/chapters/ch12-ex-s106-problems.tex) / [英文第 2 卷 · §106 · 第 3 题 · 原书 PDF 第 342 页 · TeX](../../../../ConvertedLatex%28EN%29/02The%20Classical%20Theory%20of%20Fields/chapters/ch11-ex-s106-problems.tex)

求质量相当的两个引力物体的轨道近日点长期移动。（H. Robertson，1938）

## 解答

### 解题思路

在总动量为零的参考系中，把两体运动化为相对运动，再由能量方程求径向正则动量 $p_r(r)$。对径向作用量按角动量求导可得相邻两次近日点之间的方位角，因此只需找出相对论修正如何改变决定这一角度的离心项。

### 两体哈密顿函数与径向方程

设两物体的质量为 $m_1$、$m_2$，总质量为 $m_{\mathrm t}=m_1+m_2$，约化质量为 $m_{\mathrm r}=m_1m_2/m_{\mathrm t}$。再记 $\eta=m_{\mathrm r}/m_{\mathrm t}$，$\kappa=km_{\mathrm t}$，$\mathbf r=\mathbf r_1-\mathbf r_2$，$r=|\mathbf r|$，$\mathbf n=\mathbf r/r$。二级近似的两体拉格朗日函数略去静质量常数后为

$$
\begin{aligned}
L={}&\frac{m_1v_1^2}{2}+\frac{m_2v_2^2}{2}
+\frac{km_1m_2}{r}
+\frac{m_1v_1^4+m_2v_2^4}{8c^2}\\
&+\frac{km_1m_2}{2c^2r}
\bigl[3(v_1^2+v_2^2)-7\mathbf v_1\cdot\mathbf v_2
-(\mathbf n\cdot\mathbf v_1)(\mathbf n\cdot\mathbf v_2)\bigr]
-\frac{k^2m_1m_2m_{\mathrm t}}{2c^2r^2}.
\end{aligned}
$$

平移对称性给出守恒的总正则动量。在总动量为零的参考系中，$\mathbf p_1=\mathbf p$、$\mathbf p_2=-\mathbf p$，其中 $\mathbf p$ 是相对坐标的正则动量。勒让德变换的一阶修正等于拉格朗日修正取负号，并在其中使用零级速度 $\mathbf v_1=\mathbf p/m_1$、$\mathbf v_2=-\mathbf p/m_2$。令 $\mathbf q=\mathbf p/m_{\mathrm r}$，$q_r=\mathbf q\cdot\mathbf n$，所得相对运动哈密顿函数为

$$
\frac{\mathcal H}{m_{\mathrm r}}
=\frac{q^2}{2}-\frac{\kappa}{r}
+\frac{1}{c^2}\left[
\frac{3\eta-1}{8}\,q^4
-\frac{\kappa}{2r}\bigl((3+\eta)q^2+\eta q_r^2\bigr)
+\frac{\kappa^2}{2r^2}
\right].
$$

这里用到了 $m_{\mathrm r}^3(m_1^{-3}+m_2^{-3})=1-3\eta$ 和 $\eta[3(m_2/m_1+m_1/m_2)+7]=3+\eta$。哈密顿函数具有旋转对称性，轨道角动量的大小 $M=|\mathbf r\times\mathbf p|$ 守恒，运动在固定平面内。记单位约化质量的能量与角动量为 $\varepsilon=\mathcal E/m_{\mathrm r}$、$j=M/m_{\mathrm r}$，则 $q^2=q_r^2+j^2/r^2$。

由 $\mathcal H=\mathcal E$ 求 $q_r^2$。令 $X=\varepsilon+\kappa/r$，在已经乘有 $1/c^2$ 的项中代入零级值 $q^2=2X$、$q_r^2=2X-j^2/r^2$，得到

$$
q_r^2=2X-\frac{j^2}{r^2}
+\frac{1}{c^2}\left[
(1-3\eta)X^2
+\frac{2(3+2\eta)\kappa X}{r}
-\frac{\kappa^2}{r^2}
-\frac{\eta\kappa j^2}{r^3}
\right].
$$

### 化简径向作用量

径向作用量的被积式是 $p_r\,\mathrm dr$。上式中正比于 $j^2/r^3$ 的修正可用常量平移消去。取

$$
r=\rho+\frac{\eta\kappa}{2c^2},
\qquad
\mathrm dr=\mathrm d\rho.
$$

展开后，$-j^2/r^2$ 产生 $+\eta\kappa j^2/(c^2\rho^3)$，恰好抵消显式的 $r^{-3}$ 项。同时，零级项 $2\kappa/r$ 产生 $-\eta\kappa^2/(c^2\rho^2)$。方括号内前三项展开所得的 $r^{-2}$ 系数合计为 $(6+\eta)\kappa^2$，加上这个平移贡献后剩下 $6\kappa^2$。因此在保留阶数内，外行支的径向作用量化为

$$
S_r=m_{\mathrm r}\int
\sqrt{A+\frac{B}{\rho}-\frac{D}{\rho^2}}\,\mathrm d\rho,
$$

其中

$$
A=2\varepsilon+\frac{(1-3\eta)\varepsilon^2}{c^2},
\qquad
B=2\kappa+\frac{(8-2\eta)\varepsilon\kappa}{c^2},
\qquad
D=j^2-\frac{6\kappa^2}{c^2}.
$$

固定能量时，$A$ 和 $B$ 与 $j$ 无关，因此角动量依赖全部集中在 $D$ 中。

### 求相邻两次近日点的夹角

在轨道平面内，以 $\phi$ 为方位角。哈密顿–雅可比作用量具有形式 $-\mathcal E t+M\phi+S_r$，故沿轨道有 $\phi+\partial S_r/\partial M=\text{常量}$。从一个近日点到下一个近日点，径向运动包括外行和内行两段，方位角总增量为

$$
\Delta\phi
=-2\frac{\partial}{\partial M}
 \int_{\rho_{\min}}^{\rho_{\max}}p_r\,\mathrm d\rho
=2j\int_{\rho_{\min}}^{\rho_{\max}}
\frac{\mathrm d\rho}{\rho^2\sqrt{A+B/\rho-D/\rho^2}}.
$$

端点处 $p_r=0$，所以对积分求导时没有端点贡献。令 $u=1/\rho$，并记 $u_-<u_+$ 为二次式 $A+Bu-Du^2$ 的两个根。在所考虑的弱场束缚椭圆上，$D>0$，故

$$
\Delta\phi
=\frac{2j}{\sqrt D}
\int_{u_-}^{u_+}
\frac{\mathrm du}{\sqrt{(u_+-u)(u-u_-)}}
=\frac{2\pi j}{\sqrt D}.
$$

积分的最后一步可由 $u=(u_++u_-)/2+(u_+-u_-)\cos\theta/2$ 得到。将 $D$ 代入并展开到 $1/c^2$ 阶，相邻两次近日点之间超出 $2\pi$ 的角度为

$$
\delta\phi=\Delta\phi-2\pi
=\frac{6\pi\kappa^2}{c^2j^2}
=\frac{6\pi k^2m_1^2m_2^2}{c^2M^2}.
$$

这项修正为正，表示近日点沿轨道运动方向前进。设 $a$、$e$ 为相对运动零级椭圆的半长轴和偏心率，牛顿关系 $j^2=\kappa a(1-e^2)$ 给出每个径向周期的近日点进动量

$$
\boxed{
\delta\phi=\frac{6\pi k(m_1+m_2)}{c^2a(1-e^2)}
}.
$$

进动式本身已经是一阶相对论修正，代入 $a$、$e$ 时用牛顿轨道值即可。对于大小和偏心率给定的相对轨道，这个结果与试验粒子绕质量为 $m_1+m_2$ 的固定中心运动时的近日点进动相同。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

Solution: The Lagrangian of the system of two bodies is

$$
\begin{array}{r l} L = \frac {m _ {1} v _ {1} ^ {2}}{2} + \frac {m _ {2} v _ {2} ^ {2}}{2} + \frac {k m _ {1} m _ {2}}{r} + \frac {1}{8 c ^ {2}} (m _ {1} v _ {1} ^ {4} + m _ {2} v _ {2} ^ {4}) + & \\ & + \frac {k m _ {1} m _ {2}}{2 c ^ {2} r} [ 3 (v _ {1} ^ {2} + v _ {2} ^ {2}) - 7 \mathbf {v} _ {1} \cdot \mathbf {v} _ {2} - (\mathbf {v} _ {1} \cdot \mathbf {n}) (\mathbf {v} _ {2} \cdot \mathbf {n}) ] - \frac {k ^ {2} m _ {1} m _ {2} (m _ {1} + m _ {2})}{2 c ^ {2} r ^ {2}}. \end{array}
$$

Going over to the Hamiltonian function and eliminating from it the motion of the center of inertia (see problem 2 in § 65), we get:

$$
\begin{array}{r l} \mathcal {X} = & \frac {p ^ {2}}{2} \left(\frac {1}{m _ {1}} + \frac {1}{m _ {2}}\right) - \frac {k m _ {1} m _ {2}}{r} - \frac {p ^ {4}}{8 c ^ {2}} \left(\frac {1}{m _ {1} ^ {3}} + \frac {1}{m _ {2} ^ {3}}\right) - \\ & - \frac {k}{2 c ^ {2} r} \left[ 3 p ^ {2} \left(\frac {m _ {2}}{m _ {1}} + \frac {m _ {1}}{m _ {2}}\right) + 7 p ^ {2} + (\mathbf {p} \cdot \mathbf {n}) ^ {2} \right] + \frac {k ^ {2} m _ {1} m _ {2} (m _ {1} + m _ {2})}{2 c ^ {2} r ^ {2}}, \end{array}\tag{1}
$$

where p is the momentum of the relative motion.

We determine the radial component of momentum $p_r$ as a function of the variable $r$ and the parameters $M$ (the angular momentum) and $\mathcal{E}$ (the energy). This function is determined from the equation $\mathcal{H} = \mathcal{E}$ (in which, in the second-order terms, we must replace $p^2$ by its expression from the zero'th approximation):

$$
\begin{array}{l} \mathcal {E} = \frac {1}{2} \left(\frac {1}{m _ {1}} + \frac {1}{m _ {2}}\right) \left(p _ {r} ^ {2} + \frac {M ^ {2}}{r ^ {2}}\right) - \frac {k m _ {1} m _ {2}}{r} - \frac {1}{8 c ^ {2}} \left(\frac {1}{m _ {1} ^ {3}} + \frac {1}{m _ {2} ^ {3}}\right) \left(\frac {2 m _ {1} m _ {2}}{m _ {1} + m _ {2}}\right) ^ {2} \left(\mathcal {E} + \frac {k m _ {1} m _ {2}}{r}\right) ^ {2} - \\ \quad - \frac {k}{2 c ^ {2} r} \left[ 3 \left(\frac {m _ {2}}{m _ {1}} + \frac {m _ {1}}{m _ {2}}\right) + 7 \right] \frac {2 m _ {1} m _ {2}}{m _ {1} + m _ {2}} \left(\mathcal {E} + \frac {k m _ {1} m _ {2}}{r}\right) - \frac {k}{2 c ^ {2} r} p _ {r} ^ {2} + \frac {k ^ {2} m _ {1} m _ {2} (m _ {1} + m _ {2})}{2 c ^ {2} r ^ {2}}. \end{array}
$$

The further course of the computations is analogous to that used in § 98. Having determined $p_r$ from the algebraic equation given above, we make a transformation of the variable $r$ in the integral

$$
S _ {r} = \int p _ {r} d r,
$$

so that the term containing $M^2$ is brought to the form $M^2 / r^2$ . Then expanding the expression under the square root in terms of the small relativistic corrections, we obtain:

$$
S _ {r} = \int \sqrt {A + \frac {B}{r} - \left(M ^ {2} - \frac {6 k ^ {2} m _ {1} ^ {2} m _ {2} ^ {2}}{c ^ {2}}\right) \frac {1}{r ^ {2}}} d r
$$

[see (98.6)], where $A$ and $B$ are constant coefficients whose explicit computation is not necessary. As a result we find for the shift in the perihelion of the orbit of the relative motion:

$$
\delta \varphi = \frac {6 \pi k ^ {2} m _ {1} ^ {2} m _ {2} ^ {2}}{c ^ {2} M ^ {2}} = \frac {6 \pi k (m _ {1} + m _ {2})}{c ^ {2} a (1 - e ^ {2})}.
$$

Comparing with (98.7) we see that for given dimensions and shape of the orbit, the shift in the perihelion will be the same as it would be for the motion of one body in the field of a fixed center of mass $m_1 + m_2$ .

[Source: The Classical Theory of Fields, §106, Problem 3, English PDF pp. 342–343.]

---

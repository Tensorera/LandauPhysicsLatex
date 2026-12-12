## 题面

> [英文第 2 卷 · §75 · 第 2 题 · 原书 PDF 第 219 页 · TeX](../../../../ConvertedLatex%28EN%29/02The%20Classical%20Theory%20of%20Fields/chapters/ch09-ex-s75-problems.tex)

在高斯单位制中，求由两个完全相同的带电粒子组成的系统的拉格朗日量，保留到 $1/c^4$ 阶。（Ya. A. Smorodinskii 和 V. N. Golubenkov，1956）

原题注指出，本题中 $1/c^3$ 阶的电偶极辐射项自动消失。计算中略去各粒子的发散自场项，相应的质量修正并入粒子的质量。

## 解答

### 解题思路

先用麦克斯韦方程消去场自由度，把相互作用写成每个粒子与另一粒子的势之间的耦合。将势展开到 $1/c^4$ 阶后，先用规范变换和分部积分去掉高阶时间导数，再用最低阶库仑方程对加速度降阶。

### 消去场并展开势

设两粒子的电荷均为 $e$，质量均为 $m$。粒子与场的拉格朗日量为
$$
L=-\sum_{a=1}^2mc^2\sqrt{1-v_a^2/c^2}
+\int\left[\frac{\mathbf E^2-\mathbf H^2}{8\pi}
+\frac{\mathbf j\cdot\mathbf A}{c}-\rho\phi\right]dV.
$$
用 $\mathbf E=-\nabla\phi-\partial_t\mathbf A/c$、$\mathbf H=\nabla\times\mathbf A$，对场能项分部积分。再代入 $\nabla\cdot\mathbf E=4\pi\rho$ 和 $\nabla\times\mathbf H=(\partial_t\mathbf E+4\pi\mathbf j)/c$，得
$$
\begin{aligned}
\frac{1}{8\pi}\int(\mathbf E^2-\mathbf H^2)dV
={}&-\frac12\int\left(\frac{\mathbf j\cdot\mathbf A}{c}-\rho\phi\right)dV\\
&-\frac{1}{8\pi c}\frac{d}{dt}\int\mathbf E\cdot\mathbf A\,dV
-\frac{1}{8\pi}\oint(\phi\mathbf E+\mathbf A\times\mathbf H)\cdot d\mathbf S.
\end{aligned}
$$
全时间导数可从作用量中略去。在所求的保守阶次，可用时间对称的场解消去场，取对应的变分边界条件。对两个相同粒子，最低阶总动量守恒使电偶极矩 $\mathbf D=e(\mathbf r_1+\mathbf r_2)$ 满足 $\ddot{\mathbf D}=0$，所以迟滞势中的 $1/c^3$ 阶偶极场消失。偶极辐射边界项也不给出本题所求的 $1/c^4$ 阶贡献。剔除自场后，有效拉格朗日量的相互作用为
$$
L_{\mathrm{int}}=\frac e2
\left[
\frac{\mathbf v_2\cdot\mathbf A_1(2)+\mathbf v_1\cdot\mathbf A_2(1)}{c}
-\phi_1(2)-\phi_2(1)
\right].
$$

展开源粒子 $1$ 的势时，先固定场点 $\mathbf r$，令 $R=|\mathbf r-\mathbf r_1(t)|$、$\mathbf n=(\mathbf r-\mathbf r_1)/R$。计算完成后才取 $\mathbf r=\mathbf r_2(t)$。洛伦兹规范势的时间对称展开来自
$$
\phi_1(\mathbf r,t)=
e\sum_{\ell\ \mathrm{为偶数}}
\frac{\partial_t^\ell R^{\ell-1}}{\ell!\,c^\ell},
\qquad
\frac{\mathbf A_1(\mathbf r,t)}{c}=
e\sum_{\ell\ \mathrm{为偶数}}
\frac{\partial_t^\ell(R^{\ell-1}\mathbf v_1)}{\ell!\,c^{\ell+2}}.
$$
这里的 $\partial_t$ 均固定场点。在迟滞势中，标势的一阶项是常数的时间导数。三阶矢势正比于 $\ddot{\mathbf D}$，三阶标势的空间梯度正比于 $\mathbf D$ 的三阶导数，因此三阶项至多余下可作规范消去的均匀标势。

四阶势由上面两式直接给出
$$
\phi_1^{(4)}=\frac{e}{24c^4}\partial_t^4R^3,\qquad
\frac{\mathbf A_1^{(4)}}{c}=\frac{e}{2c^4}\partial_t^2(R\mathbf v_1).
$$
作规范变换 $\phi\mapsto\phi-\partial_t f/c$、$\mathbf A\mapsto\mathbf A+\nabla f$，取 $f=e\,\partial_t^3 R^3/(24c^3)$。变换后 $\phi_1^{(4)}=0$。利用 $\nabla R^3=3R^2\mathbf n$ 和
$$
\partial_t(\nabla R^3)=-3R\bigl[\mathbf v_1+\mathbf n(\mathbf n\cdot\mathbf v_1)\bigr],
$$
可将四阶矢势写成
$$
\frac{\mathbf A_1^{(4)}}{c}
=\frac{e}{8c^4}\partial_t\mathbf F_1,\qquad
\mathbf F_1=\partial_t\bigl[3R\mathbf v_1-R\mathbf n(\mathbf n\cdot\mathbf v_1)\bigr].
$$
二阶势可用同样的规范变换处理。取 $f=e\,\partial_t R/(2c)$ 消去 $\phi_1^{(2)}$ 后，$\mathbf A_1^{(2)}/c=e[\mathbf v_1+\mathbf n(\mathbf n\cdot\mathbf v_1)]/(2Rc^2)$，由此得到二阶的达尔文相互作用。

### 分部积分并降低加速度的阶数

把 $\mathbf F_1$ 在粒子 $2$ 的位置取值后，其全时间导数还包含 $\mathbf v_2\cdot\nabla$。因此在拉格朗日量中，略去全时间导数后可用
$$
\mathbf v_2\cdot\partial_t\mathbf F_1
\ \longmapsto\
-(\mathbf v_2\cdot\nabla)(\mathbf v_2\cdot\mathbf F_1)
-\dot{\mathbf v}_2\cdot\mathbf F_1.
$$
此时最高只含加速度。用最低阶库仑方程
$$
\dot{\mathbf v}_1=-\frac{e^2}{mR^2}\mathbf n,\qquad
\dot{\mathbf v}_2=\frac{e^2}{mR^2}\mathbf n
$$
可得到一个只含坐标与速度的等效拉格朗日量。这里的代换是微扰降阶。将加速度与最低阶库仑加速度之差写成最低阶欧拉–拉格朗日表达式后，这些差项可由 $1/c^4$ 阶的微小粒子坐标变换吸收。所得普通拉格朗日量在这样的坐标选择下给出所需精度。

为展示代入过程，记
$$
U=v_1^2,\quad V=v_2^2,\quad D=\mathbf v_1\cdot\mathbf v_2,\quad
s_1=\mathbf n\cdot\mathbf v_1,\quad s_2=\mathbf n\cdot\mathbf v_2,\quad
k=\frac{e^2}{mR^2}.
$$
使用 $\partial_t R=-s_1$ 和 $\partial_t\mathbf n=(-\mathbf v_1+s_1\mathbf n)/R$，得到
$$
\mathbf F_1=
R\bigl[3\dot{\mathbf v}_1-\mathbf n(\mathbf n\cdot\dot{\mathbf v}_1)\bigr]
-2s_1\mathbf v_1+\mathbf n(U-s_1^2).
$$
求场点梯度时，源粒子的速度与加速度固定。用 $(\mathbf v_2\cdot\nabla)R=s_2$、$(\mathbf v_2\cdot\nabla)\mathbf n=(\mathbf v_2-s_2\mathbf n)/R$ 求导，然后才代入库仑加速度，得
$$
\begin{aligned}
(\mathbf v_2\cdot\nabla)(\mathbf v_2\cdot\mathbf F_1)
&=\frac{UV-2D^2-s_1^2V-s_2^2U+3s_1^2s_2^2}{R}
+k(V-3s_2^2),\\
\dot{\mathbf v}_2\cdot\mathbf F_1
&=k(U-3s_1^2)-2Rk^2.
\end{aligned}
$$
交换粒子 $1,2$ 时 $\mathbf n$ 反向，上述两式之和保持不变，因此两份相互作用贡献相等。

### 写出拉格朗日量及其质心系形式

略去常数静能，将结果按 $1/c$ 的阶次写为 $L=L^{(0)}+L^{(2)}+L^{(4)}$。低阶部分是
$$
\begin{aligned}
L^{(0)}&=\frac m2(v_1^2+v_2^2)-\frac{e^2}{R},\\
L^{(2)}&=\frac{m}{8c^2}(v_1^4+v_2^4)
+\frac{e^2}{2Rc^2}(D+s_1s_2).
\end{aligned}
$$
将上面的分部积分结果乘以相互作用因子，再加上自由粒子动能展开的四阶项，得
$$
\boxed{
\begin{aligned}
L^{(4)}={}&\frac{m}{16c^4}(v_1^6+v_2^6)\\
&+\frac{e^2}{8c^4R}\left[
-UV+2D^2-3s_1^2s_2^2+s_1^2V+s_2^2U
+\frac{e^2}{mR}\bigl(-U-V+3s_1^2+3s_2^2\bigr)
+\frac{2e^4}{m^2R^2}
\right].
\end{aligned}
}
$$
高斯单位制下 $e^2/R$ 有能量量纲，方括号内的每项均有速度四次方的量纲。

在两粒子的质心静止系中，由交换对称性可取 $\mathbf v_2=-\mathbf v_1=\mathbf v/2$，其中 $\mathbf v=\mathbf v_2-\mathbf v_1$。令 $s=\mathbf n\cdot\mathbf v$，则 $U=V=v^2/4$、$D=-v^2/4$、$s_2=-s_1=s/2$。四阶部分化为
$$
\boxed{
L_{\mathrm{cm}}^{(4)}=
\frac{mv^6}{512c^4}
+\frac{e^2}{8c^4R}\left[
\frac{v^4-3s^4+2s^2v^2}{16}
+\frac{e^2}{2mR}(3s^2-v^2)
+\frac{2e^4}{m^2R^2}
\right].
}
$$

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

Solution: The computation is conveniently done by a scheme which is somewhat different from the one used in § 65. We start from the expression for the Lagrangian of the particles and the field produced by them,

$$
L = \int \left\{\frac {1}{8 \pi} \left(\mathbf {E} ^ {2} - \mathbf {H} ^ {2}\right) + \frac {1}{c} \mathbf {j} \cdot \mathbf {A} - \varrho \phi \right\} d V - \sum_ {a} m _ {a} c ^ {2} \sqrt {1 - \frac {v _ {a} ^ {2}}{c ^ {2}}}.
$$

Writing

$$
\mathbf {E} ^ {2} - \mathbf {H} ^ {2} = \mathbf {E} \cdot \left(- \frac {1}{c} \frac {\partial \mathbf {A}}{\partial t} - \nabla \phi\right) - \mathbf {H} \cdot \operatorname{curl} \mathbf {A},
$$

and carrying out an integration by parts, we get:

$$
\frac {1}{8 \pi} \int (\mathbf {E} ^ {2} - \mathbf {H} ^ {2}) d V = - \frac {1}{8 \pi} \oint \{\mathbf {E} \phi + \mathbf {A} \times \mathbf {H} \} \cdot d \mathbf {f} - \frac {1}{8 \pi c} \frac {d}{d t} \int \mathbf {E} \cdot \mathbf {A} d V - \frac {1}{2} \int \left(\frac {1}{c} \mathbf {j} \cdot \mathbf {A} - \varrho \phi\right) d V.
$$

For a system which does not emit dipole radiation, the integral over the infinitely distant surface gives no contribution to the terms of order $1/c^{4}$ . The term with the total time derivative can be dropped from the Lagrangian. Thus the required fourth order terms in the Lagrangian are contained in the expression

$$
L = \frac {1}{2} \int \left(\frac {1}{c} \mathbf {j} \cdot \mathbf {A} - \varrho \phi\right) d V - \sum_ {a} m _ {a} c ^ {2} \sqrt {1 - \frac {v _ {a} ^ {2}}{c ^ {2}}}.
$$

Continuing the expansion which was done in § 65, we find the terms of fourth order in the potentials ( $\phi$ and A/c) of the field produced by charge 1 at the position of charge 2:

$$
\phi_ {1} (2) = \frac {e}{2 4 c ^ {4}} \frac {\partial^ {4} R ^ {3}}{\partial t ^ {4}}, \quad \frac {1}{c} \mathbf {A} _ {1} (2) = \frac {e}{2 c ^ {4}} \frac {\partial^ {2}}{\partial t ^ {2}} (R \mathbf {v} _ {1}).
$$

† See the footnote on p. 166. The third order terms in the Lagrangian drop out automatically: the terms of this order in the field produced by the particles are determined by the time derivative of the dipole moment [see (75.3)], which is conserved in the present case.

By the transformation (18.3) with the appropriate function $f$ , we can bring these potentials to the equivalent form

$$
\phi_ {1} (2) = 0, \quad \frac {1}{c} \mathbf {A} _ {1} (2) = \frac {e}{2 c ^ {4}} \left[ \frac {\partial^ {2}}{\partial t ^ {2}} \left(R \mathbf {v} _ {1}\right) + \frac {1}{1 2} \frac {\partial^ {3}}{\partial t ^ {3}} \left(\nabla R ^ {3}\right) \right]\tag{1}
$$

(the differentiation $\partial/\partial t$ is done for a fixed position of the field point, i.e. of charge 2; the differentiation $\nabla$ is with respect to the coordinates of the field point).

The second-order terms in the Lagrangian now give the expression†

$$
L ^ {(4)} = \frac {e}{2 c} [ \mathbf {A} _ {1} (2) \cdot \mathbf {v} _ {2} + \mathbf {A} _ {2} (1) \cdot \mathbf {v} _ {1} ] + \frac {m}{1 6 c ^ {4}} (v _ {1} ^ {6} + v _ {2} ^ {6}).\tag{2}
$$

After performing some of the differentiations in (1), we can represent $\mathbf{A}_1(2)$ as

$$
\frac {1}{c} \mathbf {A} _ {1} (2) = \frac {e}{8 c ^ {4}} \frac {\partial \mathbf {F} _ {1}}{\partial t}, \quad \mathbf {F} _ {1} = \frac {\partial}{\partial t} [ 3 R \mathbf {v} _ {1} - R \mathbf {n} (\mathbf {n} \cdot \mathbf {v} _ {1}) ]
$$

(where n is a unit vector in the direction from point 1 to point 2). Before making any further calculations, it is convenient to eliminate from $L^{(4)}$ those terms which contain time derivatives of the velocity which are higher than first order; for this purpose we note that

$$
\frac {1}{c} \mathbf {A} _ {1} (2) \cdot \mathbf {v} _ {2} = \frac {e}{8 c ^ {4}} \mathbf {v} _ {2} \cdot \frac {\partial \mathbf {F} _ {1}}{\partial t} = \frac {e}{8 c ^ {4}} \left\{\frac {d}{d t} (\mathbf {v} _ {2} \cdot \mathbf {F} _ {1}) - (\mathbf {v} _ {2} \cdot \nabla) (\mathbf {v} _ {2} \cdot \mathbf {F} _ {1}) - \mathbf {F} _ {1} \cdot \dot {\mathbf {v}} _ {2} \right\},
$$

where

$$
\frac {d}{d t} (\mathbf {v} _ {2} \cdot \mathbf {F} _ {1}) = \frac {\partial}{\partial t} (\mathbf {v} _ {2} \cdot \mathbf {F} _ {1}) + (\mathbf {v} _ {2} \cdot \nabla) (\mathbf {v} _ {2} \cdot \mathbf {F} _ {1})
$$

is the total time derivative (differentiation with respect to both ends of the vector R!) and can be dropped from the Lagrangian. The accelerations are eliminated from the resulting expression by using the equation of motion of the first approximation: $m\dot{v}_{1} = -e^{2}\mathbf{n}/R^{2}$ , $m\dot{v}_{2} = e^{2}\mathbf{n}/R^{2}$ . After a rather long computation, we finally get:

$$
\begin{array}{r l} L ^ {(4)} = \frac {e ^ {2}}{8 c ^ {4} R} \left\{[ - v _ {1} ^ {2} v _ {2} ^ {2} + 2 (\mathbf {v} _ {1} \cdot \mathbf {v} _ {2}) ^ {2} - 3 (\mathbf {n} \cdot \mathbf {v} _ {1}) ^ {2} (\mathbf {n} \cdot \mathbf {v} _ {2}) ^ {2} + (\mathbf {n} \cdot \mathbf {v} _ {1}) ^ {2} v _ {2} ^ {2} + (\mathbf {n} \cdot \mathbf {v} _ {2}) ^ {2} v _ {1} ^ {2} ] + \right. \\ & \left. + \frac {e ^ {2}}{m R} [ - v _ {1} ^ {2} - v _ {2} ^ {2} + 3 (\mathbf {n} \cdot \mathbf {v} _ {1}) ^ {2} + 3 (\mathbf {n} \cdot \mathbf {v} _ {2}) ^ {2} ] + \frac {2 e ^ {4}}{m ^ {2} R ^ {2}} \right\} + \frac {m}{1 6 c ^ {4}} (v _ {1} ^ {6} + v _ {2} ^ {6}). \end{array}
$$

From the symmetry in the two identical particles, it was clear beforehand that $v_{1} = -v_{2}$ in the system of reference in which their center of inertia is at rest. Then the fourth-order terms in the Lagrangian are:

$$
L ^ {(4)} = \frac {e ^ {2}}{8 c ^ {4} R} \left\{\frac {1}{1 6} [ v ^ {4} - 3 (\mathbf {n} \cdot \mathbf {v}) ^ {4} + 2 (\mathbf {n} \cdot \mathbf {v}) ^ {2} v ^ {2} ] + \frac {e ^ {2}}{2 m R} [ 3 (\mathbf {n} \cdot \mathbf {v}) ^ {2} - v ^ {2} ] + \frac {2 e ^ {4}}{m ^ {2} R ^ {2}} \right\} + \frac {m v ^ {6}}{2 ^ {9} c ^ {4}},
$$

where $\mathbf{v} = \mathbf{v}_2 - \mathbf{v}_1$ .

† Here we omit the infinite terms associated with the action on the particles of their “self” fields. This operation corresponds to a “renormalization” of the masses appearing in the Lagrangian (see the footnote on p. 90).

[Source: The Classical Theory of Fields, §75, Problem 2, English PDF pp. 219–220.]

---

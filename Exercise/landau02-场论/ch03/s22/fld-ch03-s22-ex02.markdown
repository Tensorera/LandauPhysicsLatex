## 题面

> [中文第 2 卷 · §22 · 第 2 题 · 原书 PDF 第 79 页 · TeX](../../../../ConvertedLatex%28CN%29/02The%20Classical%20Theory%20of%20Fields/chapters/ch03-ex-s22-problems.tex) / [英文第 2 卷 · §22 · 第 2 题 · 原书 PDF 第 70 页 · TeX](../../../../ConvertedLatex%28EN%29/02The%20Classical%20Theory%20of%20Fields/chapters/ch03-ex-s22-problems.tex)

求质量为 $m$、电荷为 $e$ 的粒子在均匀恒定、相互垂直且大小相等的电场和磁场中的相对论运动。采用高斯单位制。

提示：若相互垂直的电场和磁场大小不等，可通过适当的参考系变换，把运动化为纯电场或纯磁场中的运动，见 §25。

## 解答

### 解题思路

选轴后，电场做功率恰好等于 $cp_x$ 的变化率，因此 $\mathcal E_{\mathrm{kin}}-cp_x$ 守恒。用这个守恒量把能量和 $p_x$ 都写成 $p_y$ 的函数，再将 $p_y$ 用作运动参数。

### 求守恒量和动量

取 $\mathbf E=E\hat{\mathbf y}$、$\mathbf H=E\hat{\mathbf z}$，其中 $E>0$，并记 $\mathcal E_{\mathrm{kin}}=\sqrt{m^2c^4+c^2\mathbf p^2}$。洛伦兹力和能量方程为
$$
\dot p_x=\frac{eE}{c}v_y,\qquad
\dot p_y=eE\left(1-\frac{v_x}{c}\right),\qquad
\dot p_z=0,\qquad
\dot{\mathcal E}_{\mathrm{kin}}=eEv_y.
$$
因此 $p_z$ 为常量，$\alpha=\mathcal E_{\mathrm{kin}}-cp_x$ 也为常量。对有质量的粒子，$\mathcal E_{\mathrm{kin}}>c|p_x|$，故 $\alpha>0$。定义 $\varepsilon^2=m^2c^4+c^2p_z^2$，把质量壳关系因式分解，
$$
\alpha(\mathcal E_{\mathrm{kin}}+cp_x)=c^2p_y^2+\varepsilon^2.
$$
结合 $\mathcal E_{\mathrm{kin}}-cp_x=\alpha$，解得
$$
\mathcal E_{\mathrm{kin}}
=\frac{\alpha}{2}+\frac{c^2p_y^2+\varepsilon^2}{2\alpha},\qquad
p_x=-\frac{\alpha}{2c}+\frac{c^2p_y^2+\varepsilon^2}{2\alpha c}.
$$

### 以 $p_y$ 为参数积分

由 $v_x=c^2p_x/\mathcal E_{\mathrm{kin}}$，横向动量方程可改写成
$$
\dot p_y=\frac{eE\alpha}{\mathcal E_{\mathrm{kin}}}.
$$
对于非零电荷，右端的符号固定，故 $p_y$ 随时间严格单调。把 $\mathrm dt=\mathcal E_{\mathrm{kin}}\,\mathrm dp_y/(eE\alpha)$ 代入时间和位置的微分方程，得到
$$
\frac{\mathrm dt}{\mathrm dp_y}
=\frac{1}{2eE}\left(1+\frac{\varepsilon^2+c^2p_y^2}{\alpha^2}\right),
\qquad
\frac{\mathrm d\mathbf r}{\mathrm dp_y}
=\frac{c^2}{eE\alpha}(p_x,p_y,p_z).
$$
设在 $t=t_i$ 时有 $p_y=q_i$、位置为 $(x_i,y_i,z_i)$，并记当前参数 $q=p_y$。积分得
$$
\boxed{
\begin{aligned}
2eE(t-t_i)
&=\left(1+\frac{\varepsilon^2}{\alpha^2}\right)(q-q_i)
+\frac{c^2}{3\alpha^2}(q^3-q_i^3),\\
x-x_i
&=\frac{c}{2eE}\left(-1+\frac{\varepsilon^2}{\alpha^2}\right)(q-q_i)
+\frac{c^3}{6eE\alpha^2}(q^3-q_i^3),\\
y-y_i&=\frac{c^2}{2eE\alpha}(q^2-q_i^2),\\
z-z_i&=\frac{c^2p_z}{eE\alpha}(q-q_i).
\end{aligned}}
$$
$\alpha$ 和 $p_z$ 由初始动量确定。若把时空原点选在 $p_y=0$ 的事件上，就可令 $q_i=t_i=x_i=y_i=z_i=0$。

### 长时间运动方向

随 $t\to+\infty$，时间方程给出 $|q|\propto t^{1/3}$。因此 $p_x$ 和 $\mathcal E_{\mathrm{kin}}$ 主要按 $q^2$ 增长，而 $p_y=q$ 只随 $q$ 线性变化，$p_z$ 恒定。速度分量满足
$$
\frac{v_x}{c}=1-\frac{\alpha}{\mathcal E_{\mathrm{kin}}}\longrightarrow 1,\qquad
v_y=\frac{c^2q}{\mathcal E_{\mathrm{kin}}}\longrightarrow0,\qquad
v_z=\frac{c^2p_z}{\mathcal E_{\mathrm{kin}}}\longrightarrow0.
$$
所以长期运动趋向 $\mathbf E\times\mathbf H$ 所指的正 $x$ 方向，与电荷的符号无关。材料中“速度在 $x$ 方向增加得最快”的说法可以理解为纵向于该方向的运动最终占主导。若按瞬时加速度理解，则需看运动状态，例如 $\dot v_x=c\alpha eE v_y/\mathcal E_{\mathrm{kin}}^2$，其符号随 $eE v_y$ 而变。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

Solution: Choosing the z axis along H and the y axis along E and setting E = H, we write the equations of motion:

$$
\frac {d p _ {x}}{d t} = \frac {e}{c} E v _ {y}, \quad \frac {d p _ {y}}{d t} = e E \left(1 - \frac {v _ {x}}{c}\right), \quad \frac {d p _ {z}}{d t} = 0
$$

and, as a consequence of them, formula (17.7),

$$
\frac {d \mathcal {E} _ {\mathrm{kin}}}{d t} = e E v _ {y}.
$$

From these equations we have:

$$
p _ {z} = \text { const }, \quad \mathscr {E} _ {\text { kin }} - c p _ {x} = \text { const } \equiv \alpha .
$$

Also using the equation

$$
\mathcal {E} _ {\mathrm{kin}} ^ {2} - c ^ {2} p _ {x} ^ {2} = \left(\mathcal {E} _ {\mathrm{kin}} + c p _ {x}\right) \left(\mathcal {E} _ {\mathrm{kin}} - c p _ {x}\right) = c ^ {2} p _ {y} ^ {2} + \varepsilon^ {2}
$$

(where $\varepsilon^2 = m^2 c^4 +c^2 p_z^2 = \mathrm{const})$ , we find:

$$
\mathcal {E} _ {\mathrm{kin}} + c p _ {x} = \frac {1}{\alpha} (c ^ {2} p _ {y} ^ {2} + \varepsilon^ {2}),
$$

and so

$$
\mathcal {E} _ {\mathrm{kin}} = \frac {\alpha}{2} + \frac {c ^ {2} p _ {y} ^ {2} + \varepsilon^ {2}}{2 \alpha},
$$

$$
p _ {x} = - \frac {\alpha}{2 c} + \frac {c ^ {2} p _ {y} ^ {2} + \varepsilon^ {2}}{2 \alpha c}.
$$

† The problem of motion in mutually perpendicular fields E and H which are not equal in magnitude can, by a suitable transformation of the reference system, be reduced to the problem of motion in a pure electric or a pure magnetic field (see § 25).

Furthermore, we write

$$
\mathcal {E} _ {\mathrm{kin}} \frac {d p _ {y}}{d t} = e E \left(\mathcal {E} _ {\mathrm{kin}} - \frac {\mathcal {E} _ {\mathrm{kin}} v _ {x}}{c}\right) = e E (\mathcal {E} _ {\mathrm{kin}} - c p _ {x}) = e E \alpha ,
$$

from which

$$
2 e E t = \left(1 + \frac {\varepsilon^ {2}}{\alpha^ {2}}\right) p _ {y} + \frac {c ^ {2}}{3 \alpha^ {2}} p _ {y} ^ {3}.\tag{1}
$$

To determine the trajectory, we make a transformation of variables in the equations

$$
\frac {d x}{d t} = \frac {c ^ {2} p _ {x}}{\mathcal {E} _ {\mathrm{kin}}}, \dots
$$

to the variable $p_y$ by using the relation $dt = \mathcal{E}_{\mathrm{kin}} dp_y / eE\alpha$ , after which integration gives the formulas:

$$
x = \frac {c}{2 e E} \left(- 1 + \frac {\varepsilon^ {2}}{\alpha^ {2}}\right) p _ {y} + \frac {c ^ {3}}{6 \alpha^ {2} e E} p _ {y} ^ {3},\tag{2}
$$

$$
y = \frac {c ^ {2}}{2 \alpha e E} p _ {y} ^ {2}, \quad z = \frac {p _ {z} c ^ {2}}{e E \alpha} p _ {y}.
$$

Formulas (1) and (2) completely determine the motion of the particle in parametric form (parameter $p_{y}$ ). We call attention to the fact that the velocity increases most rapidly in the direction perpendicular to E and H (the x axis).

[Source: The Classical Theory of Fields, §22, Problem 2, English PDF pp. 70–71.]

---

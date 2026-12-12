## 题面

> [中文第 2 卷 · §106 · 第 2 题 · 原书 PDF 第 393 页 · TeX](../../../../ConvertedLatex%28CN%29/02The%20Classical%20Theory%20of%20Fields/chapters/ch12-ex-s106-problems.tex) / [英文第 2 卷 · §106 · 第 2 题 · 原书 PDF 第 342 页 · TeX](../../../../ConvertedLatex%28EN%29/02The%20Classical%20Theory%20of%20Fields/chapters/ch11-ex-s106-problems.tex)

求引力物体系统在二级近似下的惯性中心坐标。

## 解答

### 解题思路

惯性中心是与系统总能量相联系的位置。先从静质量中心出发，把牛顿动能和两体引力势能计入能量权重，再检查所得能量矩的时间导数是否等于 $c^2$ 乘系统的总动量，由此确定势能的位置权重。

### 能量矩与两体势能的位置权重

设系统孤立，物体 $a$ 的质量、位置、速度和正则动量分别为 $m_a$、$\mathbf r_a$、$\mathbf v_a$ 和 $\mathbf p_a$。记 $r_{ab}=|\mathbf r_a-\mathbf r_b|$。这里的二级近似给惯性中心坐标带来相对阶数 $1/c^2$ 的修正。因总能量的主项是 $\sum_a m_ac^2$，能量权重只需保留静能、牛顿动能和牛顿势能。动能可用 $m_av_a^2/2$ 或 $p_a^2/(2m_a)$，两者之差进入惯性中心坐标的更高阶。

对一对物体，引力交互能为 $U_{ab}=-km_am_b/r_{ab}$。在点质量近似中，它对能量一阶矩的贡献是 $U_{ab}(\mathbf r_a+\mathbf r_b)/2$。这一半系数可以从上一题的牛顿引力能看出。设 $\varphi_a$、$\varphi_b$ 是两物体的势，场能密度中的交叉项为 $-\nabla\varphi_a\cdot\nabla\varphi_b/(4\pi k)$，积分正好给出 $U_{ab}$。点质量势的交叉项在关于两物体中点的空间反演下保持不变，因此其一阶矩位于该中点。各物体的自能已计入各自的质量。

记 $\mathcal E$ 为包含静能的系统总能量，$\mathbf B$ 为能量一阶矩，在所需精度下有

$$
\begin{aligned}
\mathcal E
&=\sum_a\left(m_ac^2+\frac{p_a^2}{2m_a}\right)
-\sum_{a<b}\frac{km_am_b}{r_{ab}},\\
\mathbf B
&=\sum_a\mathbf r_a\left(m_ac^2+\frac{p_a^2}{2m_a}\right)
-\sum_{a<b}\frac{km_am_b}{2r_{ab}}(\mathbf r_a+\mathbf r_b).
\end{aligned}
$$

将每一对的势能各分一半给两个物体，得到惯性中心坐标

$$
\boxed{
\mathbf R=\frac{\mathbf B}{\mathcal E}
=\frac{1}{\mathcal E}
\sum_a\mathbf r_a
\left(
m_ac^2+\frac{p_a^2}{2m_a}
-\frac{km_a}{2}\sum_{b\ne a}\frac{m_b}{r_{ab}}
\right)
}.
$$

这个比值应按相对阶数 $1/c^2$ 理解。分母也可写成对同一括号求和，其中每对物体的势能合计一次。

### 验证惯性中心的运动

可直接检验上述能量矩满足惯性中心的运动定律。令 $\mathbf n_{ab}=(\mathbf r_a-\mathbf r_b)/r_{ab}$，$K_{ab}=km_am_b$。对 $\mathbf B/c^2$ 求导时，在修正项中使用牛顿运动方程即可。来自一对物体的动能导数中，含加速度的部分对 $\dot{\mathbf B}$ 的贡献是

$$
-\frac{K_{ab}}{r_{ab}^2}
\left[
\mathbf r_a(\mathbf n_{ab}\cdot\mathbf v_a)
-\mathbf r_b(\mathbf n_{ab}\cdot\mathbf v_b)
\right].
$$

它与 $-K_{ab}(\mathbf r_a+\mathbf r_b)/(2r_{ab})$ 的时间导数相加，利用 $\mathbf r_a-\mathbf r_b=r_{ab}\mathbf n_{ab}$，得到

$$
\frac{\dot{\mathbf B}}{c^2}
=
\sum_a\left(m_a\mathbf v_a+
\frac{m_av_a^2\mathbf v_a}{2c^2}\right)
-\sum_{a<b}\frac{K_{ab}}{2c^2r_{ab}}
\left[
\mathbf v_a+\mathbf v_b+
\mathbf n_{ab}\bigl(\mathbf n_{ab}\cdot(\mathbf v_a+\mathbf v_b)\bigr)
\right].
$$

这正是二级近似的总正则动量 $\mathbf P=\sum_a\partial L/\partial\mathbf v_a$。其中单体修正来自 $m_av_a^4/(8c^2)$。对于每一对物体，把下一题两体拉格朗日函数中含速度的引力项分别对 $\mathbf v_a$ 和 $\mathbf v_b$ 求导再相加，$3(v_a^2+v_b^2)$ 给出 $6(\mathbf v_a+\mathbf v_b)$，$-7\mathbf v_a\cdot\mathbf v_b$ 给出 $-7(\mathbf v_a+\mathbf v_b)$，两个径向速度的乘积给出沿 $\mathbf n_{ab}$ 的一项，合起来正是上式的成对项。二级近似中只依赖位置的引力项不贡献正则动量。

因此，在所保留的精度下有 $\dot{\mathbf B}=c^2\mathbf P$。由于 $\mathcal E$ 和 $\mathbf P$ 守恒，$\mathbf R$ 以速度 $c^2\mathbf P/\mathcal E$ 匀速运动。在总动量为零的参考系中，惯性中心静止。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

Solution: In view of the complete formal analogy between Newton's law for gravitational interaction and Coulomb's law for electrostatic interaction, the coordinates of the center of inertia are given by the formula

$$
\mathbf {R} = \frac {1}{\mathcal {E}} \sum_ {a} \mathbf {r} _ {a} \left(m _ {a} c ^ {2} + \frac {p _ {a} ^ {2}}{2 m _ {a}} - \frac {k m _ {a}}{2} \sum_ {b} ^ {\prime} \frac {m _ {b}}{r _ {a b}}\right),
$$

$$
\mathcal {E} = \sum_ {a} \left(m _ {a} c ^ {2} + \frac {p _ {a} ^ {2}}{2 m _ {a}} - \frac {k m _ {a}}{2} \sum_ {b} ^ {\prime} \frac {m _ {b}}{r _ {a b}}\right),
$$

which is analogous to the formula found in Problem 1 of § 65.

[Source: The Classical Theory of Fields, §106, Problem 2, English PDF p. 342.]

---

## 题面

> [中文第 2 卷 · §65 · 第 2 题 · 原书 PDF 第 203 页 · TeX](../../../../ConvertedLatex%28CN%29/02The%20Classical%20Theory%20of%20Fields/chapters/ch08-ex-s65-problems.tex) / [英文第 2 卷 · §65 · 第 2 题 · 原书 PDF 第 181 页 · TeX](../../../../ConvertedLatex%28EN%29/02The%20Classical%20Theory%20of%20Fields/chapters/ch08-ex-s65-problems.tex)

在高斯单位制中，求由两个相互作用的带电粒子组成的体系的哈密顿量，保留到 $1/c^2$ 阶，略去体系的整体运动。

## 解答

### 解题思路

在总正则动量为零的参考系中，两粒子的正则动量等大反向，可以用一个相对动量表示。对拉格朗日量作勒让德变换时，零阶速度已经使 $\sum_a\boldsymbol p_a\cdot\boldsymbol v_a-L^{(0)}$ 取驻值，所以计算一阶修正只需把零阶速度代入 $1/c^2$ 阶的拉格朗日量修正。

### 对二阶拉格朗日量作勒让德变换

记 $\boldsymbol r=\boldsymbol r_2-\boldsymbol r_1$，$r=|\boldsymbol r|$，$\boldsymbol n=\boldsymbol r/r$。两粒子的质量、电荷和速度分别为 $m_a$、$e_a$ 和 $\boldsymbol v_a$。略去常数静能，按 $1/c$ 展开的达尔文拉格朗日量为

$$
\begin{aligned}
L&=L^{(0)}+L^{(2)},\\
L^{(0)}
&=\sum_{a=1}^2\frac{m_a v_a^2}{2}-\frac{e_1e_2}{r},\\
L^{(2)}
&=\sum_{a=1}^2\frac{m_a v_a^4}{8c^2}
+\frac{e_1e_2}{2c^2r}
\left[\boldsymbol v_1\cdot\boldsymbol v_2+
(\boldsymbol v_1\cdot\boldsymbol n)(\boldsymbol v_2\cdot\boldsymbol n)\right].
\end{aligned}
$$

其中四次速度项来自自由粒子拉格朗日量 $-m_ac^2\sqrt{1-v_a^2/c^2}$ 的展开，双线性速度项是库仑相互作用的达尔文修正。

设 $\boldsymbol p_a=\partial L/\partial\boldsymbol v_a$。反解速度时可写成 $\boldsymbol v_a=\boldsymbol p_a/m_a+\delta\boldsymbol v_a$，其中 $\delta\boldsymbol v_a$ 为 $1/c^2$ 阶。在 $\mathcal H=\sum_a\boldsymbol p_a\cdot\boldsymbol v_a-L$ 中，由 $\delta\boldsymbol v_a$ 引起的线性项相互抵消，因为

$$
\sum_a\left(\boldsymbol p_a
-\left.\frac{\partial L^{(0)}}{\partial\boldsymbol v_a}
\right|_{\boldsymbol v_a=\boldsymbol p_a/m_a}\right)\cdot
\delta\boldsymbol v_a=0.
$$

所以二阶哈密顿量修正就是 $-L^{(2)}$ 在 $\boldsymbol v_a=\boldsymbol p_a/m_a$ 处的值，给出

$$
\mathcal H=
\sum_{a=1}^{2}\left(\frac{\boldsymbol p_a^2}{2m_a}
-\frac{(\boldsymbol p_a^2)^2}{8m_a^3c^2}\right)
+\frac{e_1e_2}{r}
-\frac{e_1e_2}{2m_1m_2c^2r}
\left[\boldsymbol p_1\cdot\boldsymbol p_2
+(\boldsymbol p_1\cdot\boldsymbol n)(\boldsymbol p_2\cdot\boldsymbol n)\right].
$$

### 在总动量为零的参考系中约化

共同平移两粒子时，坐标增量相同，因此平移的共轭动量是 $\boldsymbol P=\boldsymbol p_1+\boldsymbol p_2$。用 $\mathrm{d}\boldsymbol r_2=\mathrm{d}\boldsymbol r_1+\mathrm{d}\boldsymbol r$ 改写正则形式，得到

$$
\boldsymbol p_1\cdot\mathrm{d}\boldsymbol r_1+
\boldsymbol p_2\cdot\mathrm{d}\boldsymbol r_2
=\boldsymbol P\cdot\mathrm{d}\boldsymbol r_1+
\boldsymbol p_2\cdot\mathrm{d}\boldsymbol r.
$$

故 $\boldsymbol P=0$ 时，相对坐标 $\boldsymbol r$ 的共轭动量为 $\boldsymbol p=\boldsymbol p_2=-\boldsymbol p_1$。令 $p^2=\boldsymbol p\cdot\boldsymbol p$，则方括号内的双线性项取值为 $-p^2-(\boldsymbol p\cdot\boldsymbol n)^2$，最终得到

$$
\begin{aligned}
\mathcal H_{\rm rel}
={}&\frac{p^2}{2}\left(\frac{1}{m_1}+\frac{1}{m_2}\right)
+\frac{e_1e_2}{r}\\
&-\frac{p^4}{8c^2}
\left(\frac{1}{m_1^3}+\frac{1}{m_2^3}\right)
+\frac{e_1e_2}{2m_1m_2c^2r}
\left[p^2+(\boldsymbol p\cdot\boldsymbol n)^2\right].
\end{aligned}
$$

第一项也可写成 $p^2/(2\mu)$，其中约化质量 $\mu=m_1m_2/(m_1+m_2)$。当 $c\to\infty$ 时，恢复通常的库仑相对运动哈密顿量。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

Solution: We choose a system of reference in which the total momentum of the two particles is zero. Expressing the momenta as derivatives of the action, we have

$$
\mathbf {p} _ {1} + \mathbf {p} _ {2} = \partial S / \partial \mathbf {r} _ {1} + \partial S / \partial \mathbf {r} _ {2} = 0.
$$

From this it is clear that in the reference system chosen the action is a function of $r = r_{2} - r_{1}$ , the difference of the radius vectors of the two particles. Therefore we have $p_{2} = -p_{1} = p$ , where $p = \partial S / \partial r$ is the momentum of the relative motion of the particles. The Hamiltonian is

$$
\mathcal {H} = \frac {1}{2} \left(\frac {1}{m _ {1}} + \frac {1}{m _ {2}}\right) p ^ {2} - \frac {1}{8 c ^ {2}} \left(\frac {1}{m _ {1} ^ {3}} + \frac {1}{m _ {2} ^ {3}}\right) p ^ {4} + \frac {e _ {1} e _ {2}}{r} + \frac {e _ {1} e _ {2}}{2 m _ {1} m _ {2} c ^ {2} r} [ p ^ {2} + (\mathbf {p} \cdot \mathbf {n}) ^ {2} ].
$$

[Source: The Classical Theory of Fields, §65, Problem 2, English PDF p. 181.]

---

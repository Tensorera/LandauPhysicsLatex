## 题面

> [中文第 2 卷 · §19 · 第 1 题 · 原书 PDF 第 71 页 · TeX](../../../../ConvertedLatex%28CN%29/02The%20Classical%20Theory%20of%20Fields/chapters/ch03-ex-s19-problems.tex) / [英文第 2 卷 · §19 · 第 1 题 · 原书 PDF 第 63 页 · TeX](../../../../ConvertedLatex%28EN%29/02The%20Classical%20Theory%20of%20Fields/chapters/ch03-ex-s19-problems.tex)

在相对论力学中，写出带电粒子在恒定电磁场中的轨道变分原理，即莫培督原理。场与时间无关，可以随位置变化。采用高斯单位制。

## 解答

### 解题思路

莫培督原理在给定总能量和空间端点时对轨道作变分。先求广义动量，再用守恒能量把机械动量的大小写成位置的函数，把速度方向换成轨道切线方向。

### 写出轨道的变分泛函

在时间无关的标势 $\varphi(\mathbf r)$ 和矢势 $\mathbf A(\mathbf r)$ 下，质量为 $m$、电荷为 $e$ 的粒子具有拉格朗日量
$$
L=-mc^2\sqrt{1-v^2/c^2}+\frac{e}{c}\mathbf A\cdot\mathbf v-e\varphi.
$$
所以广义动量和守恒总能量分别为
$$
\mathbf P=\frac{\partial L}{\partial\mathbf v}
=\mathbf p+\frac{e}{c}\mathbf A,\qquad
\mathcal E=\mathbf P\cdot\mathbf v-L
=\sqrt{m^2c^4+c^2p^2}+e\varphi,
$$
其中 $\mathbf p=\gamma m\mathbf v$ 是机械动量。固定空间端点及 $\mathcal E$ 的莫培督原理为 $\delta\int\mathbf P\cdot\mathrm d\mathbf r=0$。它可由通常的作用量 $S=\int L\,\mathrm dt$ 得到。沿能量为 $\mathcal E$ 的路径，$\int\mathbf P\cdot\mathrm d\mathbf r=S+\mathcal E(t_b-t_a)$。在真实运动上，固定空间端点而改变端点时刻，$S$ 的一阶边界变分为 $-\mathcal E\,\delta(t_b-t_a)$，恰好抵消固定能量下第二项的变分。

因为 $\mathbf p$ 沿运动方向，$\mathbf p\cdot\mathrm d\mathbf r=p\,\mathrm dl$，其中 $\mathrm dl=|\mathrm d\mathbf r|$。在允许区 $\mathcal E-e\varphi\geq mc^2$ 内，由能量式解出 $p$，代入即得
$$
\boxed{
\delta\int_{\mathbf r_a}^{\mathbf r_b}
\left[
\sqrt{\left(\frac{\mathcal E-e\varphi(\mathbf r)}{c}\right)^2-m^2c^2}\,\mathrm dl
+\frac{e}{c}\mathbf A(\mathbf r)\cdot\mathrm d\mathbf r
\right]=0.
}
$$
积分沿有向空间曲线进行。矢势作时间无关的规范变换 $\mathbf A\mapsto\mathbf A+\nabla\Lambda$ 时，积分只增加固定端点项 $e(\Lambda(\mathbf r_b)-\Lambda(\mathbf r_a))/c$，因而给出相同的轨道。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

Solution: Maupertuis' principle consists in the statement that if the energy of a particle is conserved (motion in a constant field), then its trajectory can be determined from the variational equation

$$
\delta \int \mathbf {P} \cdot d \mathbf {r} = 0,
$$

where $\mathbf{P}$ is the generalized momentum of the particle, expressed in terms of the energy and the coordinate differentials, and the integral is taken along the trajectory of the particle.† Substituting $\mathbf{P} = \mathbf{p} + (e / c)\mathbf{A}$ and noting that the directions of $\mathbf{p}$ and $d\mathbf{r}$ coincide, we have

$$
\delta \int \left(p d l + \frac {e}{c} \mathbf {A} \cdot d \mathbf {r}\right) = 0,
$$

where $dl = \sqrt{dr^2}$ is the element of arc. Determining $p$ from

$$
p ^ {2} + m ^ {2} c ^ {2} = \left(\frac {\mathcal {E} - e \phi}{c}\right) ^ {2},
$$

we obtain finally

$$
\delta \int \left\{\sqrt {\left(\frac {\mathcal {E} - e \phi}{c}\right) ^ {2} - m ^ {2} c ^ {2}} d l + \frac {e}{c} \mathbf {A} \cdot d \mathbf {r} \right\} = 0.
$$

† See Mechanics, § 44.

[Source: The Classical Theory of Fields, §19, Problem 1, English PDF p. 63.]

---

## 题面

> [中文第 2 卷 · §96 · 第 1 题 · 原书 PDF 第 332 页 · TeX](../../../../ConvertedLatex%28CN%29/02The%20Classical%20Theory%20of%20Fields/chapters/ch11-ex-s96-problems.tex) / [英文第 2 卷 · §101 · 第 1 题 · 原书 PDF 第 322 页 · TeX](../../../../ConvertedLatex%28EN%29/02The%20Classical%20Theory%20of%20Fields/chapters/ch11-ex-s101-problems.tex)

利用公式（32.5），求物质与引力场的四维总动量。

## 解答

### 解题思路

公式（32.5）给出由坐标平移得到的正则动量流。在曲线坐标中，对坐标体积积分的拉格朗日量含有 $\sqrt{-g}$，所以应对整个拉格朗日密度求导。引力部分的场变量可取为逆度规，主要计算是求引力拉格朗日密度对逆度规一阶导数的偏导数。

### 总动量的正则表达式

令 $g=\det(g_{ik})$、$w=\sqrt{-g}$、$x^0=ct$，写作用量为 $S=c^{-1}\int\mathcal L\,d^4x$，其中 $\mathcal L=w\Lambda$。记场变量为 $q^A$，其坐标导数为 $q^A{}_{,k}$。公式（32.5）给出的正则流及其在超曲面 $\Sigma$ 上的积分为

$$
\mathcal J_i{}^k
=\sum_A q^A{}_{,i}\frac{\partial\mathcal L}{\partial q^A{}_{,k}}
-\delta_i^k\mathcal L,
\qquad
P_i=\frac{1}{c}\int_\Sigma \mathcal J_i{}^k\,dS_k.
$$

这里 $dS_k$ 是坐标体积元诱导的有向超曲面元，$\mathcal J_i{}^k$ 已含密度因子。在 $x^0=\text{常量}$ 的切片上，取 $dS_0=d^3x$、$dS_\alpha=0$。对于题中采用的物质动量流，写成 $wT_i{}^k$。对一般物质场，若从其正则流出发，写成这一形式须采用相应的改进和边界条件。

引力部分取 $\mathcal L_{\rm g}=-c^4wG/(16\pi k)$。用对称的 $g^{lm}$ 作场变量，对称分量的偏导数按 $\delta g^{lm}=\delta g^{ml}$ 定义，由此

$$
\mathcal J_i{}^k
=wT_i{}^k+\frac{c^4}{16\pi k}
\left[
wG\delta_i^k-\partial_i g^{lm}
\frac{\partial(wG)}{\partial(\partial_k g^{lm})}
\right].
$$

### 化简引力动量流

令 $H^{lm}=wg^{lm}$。公式（93.3）中的一阶引力拉格朗日密度为

$$
wG=H^{lm}
\left(\Gamma^a_{lb}\Gamma^b_{ma}
-\Gamma^a_{lm}\Gamma^b_{ab}\right).
$$

由度规相容性及 $\partial_k w=w\Gamma^a_{ak}$，有

$$
\partial_k H^{lm}
=\Gamma^a_{ak}H^{lm}-\Gamma^l_{ka}H^{am}
-\Gamma^m_{ka}H^{la},
\qquad
\partial_k H^{mk}=-\Gamma^m_{kl}H^{kl}.
$$

固定度规的值，只变动它的一阶导数。此时 $H^{lm}$ 固定，两个联络乘积的变分可合并为

$$
\begin{aligned}
\delta(wG)
&=\left(2H^{a(l}\Gamma^{m)}_{ak}-H^{lm}\Gamma^a_{ak}\right)
  \delta\Gamma^k_{lm}
-H^{lm}\Gamma^a_{lm}\,\delta\Gamma^k_{ak}\\
&=-\partial_k H^{lm}\,\delta\Gamma^k_{lm}
+\partial_k H^{mk}\,\delta\Gamma^l_{ml}.
\end{aligned}
$$

另一方面，对度规相容式作同样的变分，再与联络缩并，上式也可写成

$$
\delta(wG)
=-\Gamma^k_{lm}\,\delta(\partial_k H^{lm})
+\Gamma^l_{ml}\,\delta(\partial_k H^{mk}).
$$

因此，在求 $\partial(wG)/\partial(\partial_k g^{lm})$ 时，先把 $(\partial_k H^{lm})$ 视作导数变量，再用链式法则。$\partial_i g^{lm}$ 与这一偏导数的缩并相当于在固定度规的变分中取 $\delta(\partial_j g^{lm})=\delta_j^k\partial_i g^{lm}$，于是 $\delta(\partial_j H^{lm})=\delta_j^k\partial_i H^{lm}$。代回即得

$$
\boxed{
P_i=\frac{1}{c}\int_\Sigma
\left\{
wT_i{}^k+\frac{c^4}{16\pi k}
\left[
wG\delta_i^k
+\Gamma^k_{lm}\partial_i(wg^{lm})
-\Gamma^l_{ml}\partial_i(wg^{mk})
\right]
\right\}dS_k .
}
$$

### 守恒条件

记花括号中含 $c^4/(16\pi k)$ 的部分为 $\mathcal J_{{\rm g}\,i}{}^k$。正则恒等式与引力场方程给出 $\partial_k\mathcal J_{{\rm g}\,i}{}^k=(w/2)T_{lm}\partial_i g^{lm}$。物质方程 $\nabla_kT_i{}^k=0$ 则给出 $\partial_k(wT_i{}^k)=(w/2)T^{lm}\partial_i g_{lm}=-(w/2)T_{lm}\partial_i g^{lm}$。两项相加得到 $\partial_k\mathcal J_i{}^k=0$。因此，在侧边界总动量流为零时，两张切片给出相同的 $P_i$。

引力项是坐标依赖的赝张量密度。若在给定坐标下用总流直接构造轨道角动量流，其散度为 $\partial_k(x^i\mathcal J_j{}^k-x^j\mathcal J_i{}^k)=\mathcal J_j{}^i-\mathcal J_i{}^j$，一般不为零。原解关于角动量的说法适用于从这里的正则流直接构造的这个表达式。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

Solution: In curvilinear coordinates one has

$$
S = \int \Lambda \sqrt {- g} d V d t,
$$

and therefore to obtain a quantity which is conserved we must in (32.5) write $\Lambda \sqrt{-g}$ in place of $\Lambda$ , so that the four-momentum has the form

$$
P _ {i} = \frac {1}{c} \int \left\{- \Lambda \sqrt {- g} \delta_ {i} ^ {k} + \Sigma \frac {\partial q ^ {(i)}}{\partial x ^ {i}} \frac {\partial (\sqrt {- g} \Lambda)}{\partial \frac {\partial q ^ {(i)}}{\partial x ^ {k}}} \right\} d S _ {k}.
$$

$$
R ^ {0} = g _ {0} ^ {0 i} R _ {i 0} = g ^ {0 i} \left(\frac {\partial \Gamma_ {i 0} ^ {l}}{\partial x ^ {l}} + \Gamma_ {i 0} ^ {l} \Gamma_ {l m} ^ {l} - \Gamma_ {i l} ^ {m} \Gamma_ {0 m} ^ {m}\right),
$$

In applying this formula to matter, for which the quantities $q^{(l)}$ are different from the $g_{ik}$ , we can take $\sqrt{-g}$ out from under the sign of differentiation, and the integrand turns out to be equal to $\sqrt{-g} T_{i}^{k}$ , where $T_{i}^{k}$ is the energy-momentum tensor of the matter. When applying this same formula to the gravitational field, we must set $\Lambda = -(c^{4}/16\pi k)G$ , while the quantities $q^{(l)}$ are the components $g_{ik}$ of the metric tensor. The total four-momentum of field plus matter is thus equal to

$$
P _ {i} = \frac {1}{c} \int T _ {i} ^ {k} \sqrt {- g} d S _ {k} + \frac {c ^ {3}}{1 6 \pi k} \int \left[ G \sqrt {- g} \delta_ {i} ^ {k} - \frac {\partial g ^ {l m}}{\partial x ^ {i}} \frac {\partial (G \sqrt {- g})}{\partial \frac {\partial g ^ {l m}}{\partial x ^ {k}}} \right] d S _ {k}.
$$

Using the expression (93.3) for $G$ , we can rewrite this expression in the form:

$$
P _ {i} = \frac {1}{c} \int \left\{T _ {i} ^ {k} \sqrt {- g} + \frac {c ^ {4}}{1 6 \pi k} \left[ G \sqrt {- g} \delta_ {i} ^ {k} + \Gamma_ {l m} ^ {k} \frac {\partial (g ^ {l m} \sqrt {- g})}{\partial x ^ {i}} - \Gamma_ {m l} ^ {l} \frac {\partial (g ^ {m k} \sqrt {- g})}{\partial x ^ {i}} \right] \right\} d S _ {k}.
$$

The second term in the curly brackets gives the four-momentum of the gravitational field in the absence of matter. The integrand is not symmetric in the indices i, k, so that one cannot formulate a law of conservation of angular momentum.

[Source: The Classical Theory of Fields, §101, Problem 1, English PDF pp. 322–323.]

---

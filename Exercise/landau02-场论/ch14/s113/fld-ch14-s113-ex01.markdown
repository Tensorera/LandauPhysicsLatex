## 题面

> [中文第 2 卷 · §113 · 第 1 题 · 原书 PDF 第 422 页 · TeX](../../../../ConvertedLatex%28CN%29/02The%20Classical%20Theory%20of%20Fields/chapters/ch14-ex-s113-problems.tex) / [英文第 2 卷 · §109 · 第 1 题 · 原书 PDF 第 354 页 · TeX](../../../../ConvertedLatex%28EN%29/02The%20Classical%20Theory%20of%20Fields/chapters/ch12-ex-s109-problems.tex)

假设在某个度规下，空间的膨胀以“准均匀”的方式进行，即在同步参考系中，空间度规的各分量 $\gamma_{\alpha\beta}=-g_{\alpha\beta}$ 按同一时间规律趋于零。空间充满物态方程为 $p=\varepsilon/3$ 的物质。求奇点附近度规的一般渐近形式（E. M. 利夫希茨、I. M. 哈拉特尼科夫，1960）。

## 解答

### 解题思路

在同步坐标中，对正定空间度规提取一个统一的首阶时间因子，再把爱因斯坦方程按 $t$ 的幂次展开。时间方程和混合方程给出密度、速度的阶数，空间方程把度规的下一阶系数确定为首阶空间度规的曲率。

### 同步坐标和首阶时间规律

取 $c=1$，奇点位于 $t=0$，考虑 $t>0$ 的膨胀分支。写成
$$
\mathrm ds^2=\mathrm dt^2-\gamma_{\alpha\beta}\mathrm dx^\alpha\mathrm dx^\beta,\qquad
K^\beta{}_\alpha=\frac12\gamma^{\beta\delta}\dot\gamma_{\delta\alpha},
\qquad K=K^\alpha{}_\alpha.
$$
用 $P_{\alpha\beta}(\gamma)$ 表示正定空间度规 $\gamma$ 的三维里奇张量，$\nabla^{(\gamma)}$ 为其协变导数。采用 $R^i{}_{klm}=\partial_l\Gamma^i_{mk}-\partial_m\Gamma^i_{lk}+\Gamma^i_{lj}\Gamma^j_{mk}-\Gamma^i_{mj}\Gamma^j_{lk}$。由 $\Gamma^0_{\alpha\beta}=\dot\gamma_{\alpha\beta}/2$ 和 $\Gamma^\beta_{0\alpha}=K^\beta{}_\alpha$ 得
$$
\begin{aligned}
R_{00}&=-\dot K-K^\alpha{}_\beta K^\beta{}_\alpha,\\
R_{0\alpha}&=\nabla^{(\gamma)}_\beta K^\beta{}_\alpha-\partial_\alpha K,\\
\gamma^{\beta\delta}R_{\delta\alpha}
&=\gamma^{\beta\delta}P_{\delta\alpha}(\gamma)+\dot K^\beta{}_\alpha+K K^\beta{}_\alpha.
\end{aligned}
$$
辐射流体的能动张量无迹，因而场方程为
$$
R_{ij}=\frac{8\pi k}{3}\varepsilon(4u_i u_j-g_{ij}),
\qquad u_0^2-\gamma^{\alpha\beta}u_\alpha u_\beta=1,
$$
其中 $u_i$ 是流体四速度的协变分量，取未来指向。

在正密度辐射主导的准均匀渐近分支上，设首项为 $\gamma_{\alpha\beta}\sim t^q a_{\alpha\beta}(\boldsymbol x)$。当 $0<q<2$ 时，三维曲率的混合分量为 $O(t^{-q})$，低于时间导数项的 $t^{-2}$ 阶。由 $K^\beta{}_\alpha\sim q\delta^\beta_\alpha/(2t)$，得
$$
R_{00}\sim\frac{3q(2-q)}{4t^2},\qquad
\gamma^{\beta\delta}R_{\delta\alpha}
\sim\frac{q(3q-2)}{4t^2}\delta^\beta_\alpha.
$$
辐射流体要求四维里奇标量 $R=R_{00}-\gamma^{\alpha\beta}R_{\alpha\beta}$ 为零，故首阶系数满足 $3q(1-q)=0$。空间度规随 $t\to0^+$ 缩小，取 $q=1$，与时间导数占主导的阶数一致。$q>2$ 会使首阶 $R_{00}<0$，与正密度辐射的时间方程冲突。$q=2$ 时 $R_{00}$ 的 $t^{-2}$ 项为零，因而无法承载辐射主导的 $t^{-2}$ 密度；例如空的米尔恩坐标属于这种不同的首阶平衡。

### 密度和空间度规的下一阶

按准均匀渐近展开写
$$
\gamma_{\alpha\beta}=t a_{\alpha\beta}+t^2b_{\alpha\beta}+O(t^3),\qquad
\gamma^{\alpha\beta}=\frac1t a^{\alpha\beta}-b^{\alpha\beta}+O(t).
$$
此后用 $a_{\alpha\beta}$ 升降纯空间指标，用分号表示其协变导数。令 $b=b^\alpha{}_\alpha$，$P_{\alpha\beta}=P_{\alpha\beta}(a)$，$P=P^\alpha{}_\alpha$。由度规展开，
$$
K^\beta{}_\alpha=\frac{1}{2t}\delta^\beta_\alpha+\frac12 b^\beta{}_\alpha+O(t),\qquad
K=\frac{3}{2t}+\frac12 b+O(t).
$$
因此时间和混合曲率分量为
$$
R_{00}=\frac{3}{4t^2}-\frac{b}{2t}+O(1),\qquad
R_{0\alpha}=\frac12(b^\beta{}_{\alpha;\beta}-b_{;\alpha})+O(t).
$$
用混合方程除以时间方程可知 $u_\alpha/u_0=O(t^2)$。再用归一化条件得到 $u_0=1+O(t^3)$，故
$$
8\pi k\varepsilon=\frac{3}{4t^2}-\frac{b}{2t}+O(1).
$$

在三维联络中，统一乘在空间度规上的 $t$ 因子会消去。因此
$\gamma^{\beta\delta}P_{\delta\alpha}(\gamma)=t^{-1}P^\beta{}_\alpha+O(1)$。代入空间方程左边，
$$
\gamma^{\beta\delta}R_{\delta\alpha}
=\frac{\delta^\beta_\alpha}{4t^2}
+\frac1t\left(P^\beta{}_\alpha+\frac34b^\beta{}_\alpha
+\frac14 b\,\delta^\beta_\alpha\right)+O(1).
$$
按已知的速度阶数，场方程右边到 $t^{-1}$ 阶是 $(8\pi k\varepsilon/3)\delta^\beta_\alpha$。比较两边，$t^{-2}$ 阶相等，$t^{-1}$ 阶要求
$$
P^\beta{}_\alpha+\frac34 b^\beta{}_\alpha+\frac{5}{12}b\,\delta^\beta_\alpha=0.
$$
取迹得 $P+2b=0$。解回张量方程，所求渐近度规为
$$
\boxed{
\gamma_{\alpha\beta}
=t a_{\alpha\beta}
+t^2\left(-\frac43P_{\alpha\beta}
+\frac{5}{18}a_{\alpha\beta}P\right)+O(t^3).
}
$$

### 流体速度和任意函数

混合场方程是 $R_{0\alpha}=(32\pi k/3)\varepsilon u_0u_\alpha$。利用 $(32\pi k/3)\varepsilon u_0=t^{-2}+O(t^{-1})$，得到
$$
u_\alpha=\frac{t^2}{2}\left(b^\beta{}_{\alpha;\beta}-b_{;\alpha}\right)+O(t^3).
$$
三维缩并比安基恒等式给出 $P^\beta{}_{\alpha;\beta}=P_{;\alpha}/2$，故
$$
b^\beta{}_{\alpha;\beta}
=\left(-\frac23+\frac{5}{18}\right)P_{;\alpha}
=-\frac{7}{18}P_{;\alpha}=\frac79 b_{;\alpha}.
$$
于是
$$
u_\alpha=-\frac{t^2}{9}b_{;\alpha}+O(t^3)
=\frac{t^2}{18}P_{;\alpha}+O(t^3).
$$
给出的中英文材料对速度写出了相反的符号，且其中间速度式与混合方程的右端符号不一致。按这里的度规号差、未来指向 $u_0>0$ 和协变空间分量 $u_\alpha$，混合方程固定了上述负号。若用正定空间度规降低流体三速度的指标，则 $v_\alpha=-u_\alpha/u_0$，其首项符号相反。

$a_{\alpha\beta}(\boldsymbol x)$ 是任意正定空间度规，$b_{\alpha\beta}$ 由它确定。将同步时间原点置于奇点后，仍可任意重选与时间无关的三个空间坐标。因此在局部，六个空间度规分量扣去三个坐标自由度，留下三个物理上独立的任意空间函数。密度的主项 $3/(32\pi kt^2)$ 与位置无关，空间不均匀的修正相对主项为 $O(t)$。同时，速度的首阶协变分量是空间梯度，故其首阶旋度为零，且
$$
v^2=\frac{\gamma^{\alpha\beta}u_\alpha u_\beta}{u_0^2}
=\frac{t^3}{81}\,a^{\alpha\beta}b_{;\alpha}b_{;\beta}+O(t^4).
$$
一般位置上速度平方按 $t^3$ 趋于零，在 $b_{;\alpha}=0$ 的位置则衰减得更快。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

Solution: We look for a solution near the singularity $(t=0)$ in the form:

$$
\gamma_ {\alpha \beta} = t a _ {\alpha \beta} + t ^ {2} b _ {\alpha \beta} + \dots ,\tag{1}
$$

where $a_{\alpha \beta}$ and $b_{\alpha \beta}$ are functions of the (space) coordinates‡; below, we shall set $c = 1$ . The reciprocal tensor is

$$
\gamma^ {\alpha \beta} = \frac {1}{t} a ^ {\alpha \beta} - b ^ {\alpha \beta},
$$

$$
d s ^ {2} = c ^ {2} d t ^ {2} - c ^ {2} t ^ {2} \left\{d \chi^ {2} + \sinh^ {2} \chi (d \theta^ {2} + \sin^ {2} \theta d \phi^ {2}) \right\}
$$

where the tensor $a^{\alpha \beta}$ is reciprocal to $a_{\alpha \beta}$ , while $b^{\alpha \beta} = a^{\alpha \gamma}a^{\beta \delta}b_{\gamma \delta}$ ; all raising and lowering of indices and covariant differentiation is done using the time-independent metric $a_{\alpha \beta}$ .

Calculating the left sides of equations (99.11) and (99.12) to the necessary order in $1 / t$ , we get

$$
- \frac {3}{4 t ^ {2}} + \frac {1}{2 t} b = \frac {8 \pi k}{3} \varepsilon (- 4 u _ {0} ^ {2} + 1),
$$

$$
\frac {1}{2} (b _ {; \alpha} - b _ {\alpha ; \beta} ^ {\beta}) = - \frac {3 2 \pi k}{3} \varepsilon u _ {\alpha} u _ {0}
$$

(where $b = b_{\alpha}^{\alpha}$ ). Also using the identity

$$
1 = u _ {i} u ^ {i} \approx u _ {0} ^ {2} - \frac {1}{t} u _ {\alpha} u _ {\beta} a ^ {\alpha \beta},
$$

we find:

$$
8 \pi k \varepsilon = \frac {3}{4 t ^ {2}} - \frac {b}{2 t}, \quad u _ {\alpha} = \frac {t ^ {2}}{2} (b _ {; \alpha} - b _ {\alpha ; \beta} ^ {\beta}).\tag{2}
$$

The three-dimensional Christoffel symbols, and with them the tensor $P_{\alpha\beta}$ , are independent of the time in the first approximation in 1/t; the $P_{\alpha\beta}$ coincide with the expressions obtained when calculating simply with the metric $a_{\alpha\beta}$ . Using this, we find that in equation (99.13) the terms of order $t^{-2}$ cancel, while the terms $\sim 1/t$ give

$$
P _ {\alpha} ^ {\beta} + \frac {3}{4} b _ {\alpha} ^ {\beta} + \frac {5}{1 2} \delta_ {\alpha} ^ {\beta} b = 0,
$$

from which

$$
b _ {\alpha} ^ {\beta} = - \frac {4}{3} P _ {\alpha} ^ {\beta} + \frac {5}{1 8} \delta_ {\alpha} ^ {\beta} P,\tag{3}
$$

(where $P = a^{\beta \gamma}P_{\beta \gamma}$ ). In view of the identity

$$
P _ {\alpha ; \beta} ^ {\beta} - \frac {1}{2} P _ {; \alpha} = 0
$$

[see (92.13)] the relation

$$
b _ {\alpha ; \beta} ^ {\beta} = \frac {7}{9} b _ {; \alpha}
$$

is valid, so that the $u_{\alpha}$ can be written in the form:

$$
u _ {\alpha} = \frac {t ^ {2}}{9} b _ {: \alpha}.\tag{4}
$$

Thus, all six functions $a_{\alpha\beta}$ remain arbitrary, while the coefficients $b_{\alpha\beta}$ of the next term in the expansion (1) are determined in terms of them. The choice of the time in the metric (1) is completely determined by the condition t=0 at the singularity; the space coordinates still permit arbitrary transformations that do not involve the time (which can be used, for example, to bring $a_{\alpha\beta}$ to diagonal form). Thus the solution contains all together three “physically different” arbitrary functions.

We note that in this solution the spatial metric is inhomogeneous and anisotropic, while the density of the matter tends to become homogeneous as $t \rightarrow 0$ . In the approximation (4) the three-dimensional velocity v has zero curl, while its magnitude tends to zero according to the law

$$
v ^ {2} = v _ {\alpha} v _ {\beta} \gamma^ {\alpha \beta} \sim t ^ {3}.
$$

[Source: The Classical Theory of Fields, §109, Problem 1, English PDF pp. 354–355.]

---

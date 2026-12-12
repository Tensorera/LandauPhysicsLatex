## 题面

> [中文第 2 卷 · §97 · 第 1 题 · 原书 PDF 第 337 页 · TeX](../../../../ConvertedLatex%28CN%29/02The%20Classical%20Theory%20of%20Fields/chapters/ch11-ex-s97-problems.tex) / [英文第 2 卷 · §99 · 第 1 题 · 原书 PDF 第 306 页 · TeX](../../../../ConvertedLatex%28EN%29/02The%20Classical%20Theory%20of%20Fields/chapters/ch11-ex-s99-problems.tex)

在同步参考系中，求真空引力场方程在一个非奇异的正则时刻附近的解的展开式。

## 解答

### 解题思路

把正则时刻选为 $t=0$，以空间度规及其一阶时间导数作为初始数据。真空方程的空间分量含有度规的二阶时间导数，可以逐阶求展开系数，含时间指标的方程则给出初始数据必须满足的约束。

### 同步度规与泰勒系数

把 $t$ 用长度单位表示，即取 $c=1$，使 $ds^2=dt^2-\gamma_{\alpha\beta}(t,x)dx^\alpha dx^\beta$。在非奇异的初始切片上，空间度规 $a_{\alpha\beta}$ 正定。设

$$
\gamma_{\alpha\beta}
=a_{\alpha\beta}+t b_{\alpha\beta}+t^2 c_{\alpha\beta}+O(t^3).
$$

以下 $a^{\alpha\beta}$ 为 $a_{\alpha\beta}$ 的逆，展开系数的指标用 $a^{\alpha\beta}$ 升降。由 $\gamma^{\alpha\mu}\gamma_{\mu\beta}=\delta^\alpha_\beta$ 逐次比较幂次，得

$$
\gamma^{\alpha\beta}
=a^{\alpha\beta}-t b^{\alpha\beta}
+t^2\left(b^{\alpha\mu}b_\mu{}^\beta-c^{\alpha\beta}\right)
+O(t^3).
$$

定义 $\varkappa_{\alpha\beta}=\partial_t\gamma_{\alpha\beta}$、$K_\alpha{}^\beta=\gamma^{\beta\mu}\varkappa_{\alpha\mu}$、$\theta=K_\alpha{}^\alpha$。于是

$$
\begin{aligned}
\varkappa_{\alpha\beta}
&=b_{\alpha\beta}+2t c_{\alpha\beta}+O(t^2),\\
K_\alpha{}^\beta
&=b_\alpha{}^\beta+t\left(2c_\alpha{}^\beta-b_\alpha{}^\mu b_\mu{}^\beta\right)+O(t^2),\\
\theta&=b+t(2C-S)+O(t^2),
\end{aligned}
$$

其中 $b=b_\alpha{}^\alpha$、$C=c_\alpha{}^\alpha$、$S=b_\alpha{}^\beta b_\beta{}^\alpha$。英文材料在 $K_\alpha{}^\beta$ 的一次项中漏掉了 $c_\alpha{}^\beta$ 前的因子 $2$，这个因子来自 $\partial_t(t^2c_{\alpha\beta})$。

### 二次系数与初始约束

记 $\mathcal D$ 和 $P_\alpha{}^\beta[\gamma]$ 分别为时刻 $t$ 的空间度规所定义的协变导数和里奇张量。用同步度规的联络 $\Gamma^0_{\alpha\beta}=\varkappa_{\alpha\beta}/2$、$\Gamma^\alpha_{0\beta}=K_\beta{}^\alpha/2$ 及三维空间联络缩并曲率，得到真空方程

$$
\begin{aligned}
R_0{}^0&=-\frac12\partial_t\theta-\frac14 K_\alpha{}^\beta K_\beta{}^\alpha=0,\\
R_\alpha{}^0&=\frac12(\mathcal D_\beta K_\alpha{}^\beta-\mathcal D_\alpha\theta)=0,\\
R_\alpha{}^\beta&=-P_\alpha{}^\beta[\gamma]-\frac12\partial_t K_\alpha{}^\beta
-\frac14\theta K_\alpha{}^\beta=0.
\end{aligned}
$$

在 $t=0$，以 $D$ 和 $P_{\alpha\beta}[a]$ 分别表示初始度规的协变导数和里奇张量。从空间方程解出

$$
c_{\alpha\beta}
=-P_{\alpha\beta}[a]-\frac14 b\,b_{\alpha\beta}
+\frac12 b_{\alpha\mu}b^\mu{}_\beta .
$$

取迹得 $C=-P-b^2/4+S/2$，其中 $P=a^{\alpha\beta}P_{\alpha\beta}[a]$。时间方程在 $t=0$ 给出 $-C+S/4=0$，混合方程在 $t=0$ 给出 $D_\beta b_\alpha{}^\beta=D_\alpha b$。所以约束为

$$
P+\frac14(b^2-S)=0,
\qquad
D_\beta b_\alpha{}^\beta-D_\alpha b=0.
$$

中文材料的时间方程把 $S$ 的缩并写成了两个同排列的混合分量。由 $\partial_t\theta$ 和 $K_\alpha{}^\beta K_\beta{}^\alpha$ 可见，这里应取矩阵平方的迹。上述结果给出

$$
\boxed{
\gamma_{\alpha\beta}
=a_{\alpha\beta}+t b_{\alpha\beta}
+t^2\left(
-P_{\alpha\beta}[a]-\frac14 b\,b_{\alpha\beta}
+\frac12 b_{\alpha\mu}b^\mu{}_\beta
\right)+O(t^3).
}
$$

### 一次约束的相容性与更高阶递推

展开混合方程时，空间联络也随 $t$ 改变。它在 $t=0$ 的一阶导数为

$$
\partial_t\lambda^\gamma_{\alpha\beta}\big|_0
=\frac12 a^{\gamma\mu}
\left(D_\alpha b_{\mu\beta}+D_\beta b_{\mu\alpha}-D_\mu b_{\alpha\beta}\right).
$$

在 $\mathcal D_\beta K_\alpha{}^\beta$ 中，两个联络变分项合起来是 $b_\alpha{}^\beta D_\beta b/2-D_\alpha S/4$。因此 $R_\alpha{}^0$ 的一次项系数为

$$
-D_\alpha C+\frac38 D_\alpha S+D_\beta c_\alpha{}^\beta
+\frac14 b_\alpha{}^\beta D_\beta b
-\frac12 D_\beta(b_\alpha{}^\mu b_\mu{}^\beta).
$$

代入 $c_{\alpha\beta}$，最后一项与 $D_\beta c_\alpha{}^\beta$ 中的平方项抵消。再用 $C=S/4$、$D_\beta b_\alpha{}^\beta=D_\alpha b$ 和三维缩并比安基恒等式 $D_\beta P_\alpha{}^\beta=D_\alpha P/2$，余项为

$$
-\frac12 D_\alpha P-\frac14 bD_\alpha b+\frac18 D_\alpha S
=-\frac12 D_\alpha\!\left[P+\frac14(b^2-S)\right]=0.
$$

更高阶系数由空间方程递推。将该方程写成双下标形式，

$$
\partial_t^2\gamma_{\alpha\beta}
=-2P_{\alpha\beta}[\gamma]
-\frac12\theta\,\varkappa_{\alpha\beta}
+\varkappa_{\alpha\mu}\gamma^{\mu\nu}\varkappa_{\nu\beta}.
$$

若 $\gamma_{\alpha\beta}=\sum_{n\ge 0}t^n\gamma_{\alpha\beta}^{(n)}$，右边的 $t^n$ 项只用到 $\gamma^{(0)}$ 至 $\gamma^{(n+1)}$，除以 $(n+2)(n+1)$ 即得 $\gamma_{\alpha\beta}^{(n+2)}$。四维缩并比安基恒等式保证约束逐阶相容。具体说，在 $R_\alpha{}^\beta=0$ 时，令 $r=R_0{}^0$、$m_\alpha=R_\alpha{}^0$，则 $\nabla_i(R^i{}_j-\delta^i_jR/2)=0$ 给出关于 $r,m_\alpha$ 的齐次一阶时间演化方程。它们的初值为零，逐次对时间求导便得到各阶系数都为零。对光滑解，这一递推确定各阶泰勒系数。若解在时间上解析，泰勒级数在其收敛邻域内给出该解。

$a_{\alpha\beta}$ 与 $b_{\alpha\beta}$ 各有六个分量。一个标量约束和三个矢量分量约束留下八个空间函数。三项空间坐标自由度和一项选择初始同步超曲面的自由度再去掉四个，剩下四个独立的物理初始函数。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

Solution: Having agreed on the convention that the time under consideration is the time origin, we look for $\gamma_{\alpha \beta}$ in the form:

$$
\gamma_ {\alpha \beta} = a _ {\alpha \beta} + t b _ {\alpha \beta} + t ^ {2} c _ {\alpha \beta} + \dots ,\tag{1}
$$

The general character of the metric is clear from geometrical considerations. Since the caustic hypersurface always contains timelike intervals (the line elements of the geodesic time lines at their points of tangency to the caustic), it is not spacelike. Furthermore, on the caustic one of the principal values of the metric tensor $\gamma_{\alpha\beta}$ vanishes, corresponding to the vanishing of the distance ( $\delta$ ) between two neighboring geodesics that intersect one another at their point of tangency to the caustic. The quantity $\delta$ goes to zero as the first power of the distance (l) to the point of intersection. Thus the principal value of the metric tensor, and with it the determinant $\gamma$ , goes to zero like $l^{2}$ .

where $a_{\alpha \beta}, b_{\alpha \beta}, c_{\alpha \beta}$ are functions of the space coordinates. In this same approximation the reciprocal tensor is:

$$
\gamma^ {\alpha \beta} = a ^ {\alpha \beta} - t b ^ {\alpha \beta} + t ^ {2} (b ^ {\alpha \gamma} b _ {\gamma} ^ {\beta} - c ^ {\alpha \beta}),
$$

where $a^{\alpha \beta}$ is the tensor reciprocal to $a_{\alpha \beta}$ , and the raising of indices of the other tensors is done by using $a^{\alpha \beta}$ . We also have:

$$
\varkappa_ {\alpha \beta} = b _ {\alpha \beta} + 2 t c _ {\alpha \beta}, \quad \varkappa_ {\alpha} ^ {\beta} = b _ {\alpha} ^ {\beta} + t (c _ {\alpha} ^ {\beta} - b _ {\alpha \gamma} b ^ {\beta \gamma}).
$$

The Einstein equations (99.11-13) lead to the following relations:

$$
R _ {0} = - c + \frac {1}{4} b _ {\alpha} ^ {\beta} b _ {\beta} ^ {\alpha} = 0,\tag{2}
$$

$$
R _ {\alpha} = \frac {1}{2} (b _ {\alpha ; \beta} ^ {\beta} - b _ {; \alpha}) + t [ - c _ {; \alpha} + \frac {3}{8} (b _ {\beta} ^ {\gamma} b _ {\gamma} ^ {\beta}); _ {\alpha} + c _ {\beta ; \beta} ^ {\alpha} + \frac {1}{4} b _ {\alpha} ^ {\beta} b _ {; \beta} - \frac {1}{2} (b _ {\alpha} ^ {\gamma} b _ {\gamma} ^ {\beta}); _ {\beta} ] = 0,\tag{3}
$$

$$
R _ {\alpha} ^ {\beta} = - P _ {\alpha} ^ {\beta} - \frac {1}{4} b _ {\alpha} ^ {\beta} b + \frac {1}{2} b _ {\alpha} ^ {\gamma} b _ {\gamma} ^ {\beta} - c _ {\alpha} ^ {\beta} = 0\tag{4}
$$

$(b \equiv b_{\alpha}^{\alpha}, c \equiv c_{\alpha}^{\alpha})$ . The operations of covariant differentiation are carried out in the three-dimensional space with metric $a_{\alpha \beta}$ ; the tensor $P_{\alpha \beta}$ is also defined with respect to this metric.

$$
a _ {\alpha \beta};
$$

Space with metric $a_{\alpha \beta}$ , the tensor $\mathbf{P}_{\alpha \beta}$ is also defined as (5). From (4) the coefficients $c_{\alpha \beta}$ are completely determined in terms of the coefficients $a_{\alpha \beta}$ and $b_{\alpha \beta}$ . Then (2) gives the relation

$$
P + \frac {1}{4} b ^ {2} - \frac {1}{4} b _ {\alpha} ^ {\beta} b _ {\beta} ^ {\alpha} = 0.\tag{5}
$$

From the terms of zero order in (3) we have:

$$
b _ {\alpha ; \beta} ^ {\beta} = b _ {; \alpha}.\tag{6}
$$

The terms $\sim t$ in this equation vanish identically when we use (5) and (6) and the identity $P_{\alpha ;\beta}^{\beta} = \frac{1}{2} P_{;\alpha}$ [see (92.13)].

Thus the twelve quantities $a_{\alpha \beta}, b_{\alpha \beta}$ are related to one another by the one relation (5) and the three relations (6), so that there remain eight arbitrary functions of the three space coordinates. Of these, three are related to the possibility of arbitrary transformations of the three space coordinates, and one to the arbitrariness in choosing the initial hypersurface for setting up the synchronous reference system. Therefore we are left with the correct number (see the end of § 95) of four "physically different" arbitrary functions.

[Source: The Classical Theory of Fields, §99, Problem 1, English PDF pp. 306–307.]

---

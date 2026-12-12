## 题面

> [中文第 2 卷 · §97 · 第 3 题 · 原书 PDF 第 338 页 · TeX](../../../../ConvertedLatex%28CN%29/02The%20Classical%20Theory%20of%20Fields/chapters/ch11-ex-s97-problems.tex) / [英文第 2 卷 · §99 · 第 3 题 · 原书 PDF 第 307 页 · TeX](../../../../ConvertedLatex%28EN%29/02The%20Classical%20Theory%20of%20Fields/chapters/ch11-ex-s99-problems.tex)

求保持参考系同步性的无穷小坐标变换的一般形式。

## 解答

### 解题思路

从一般的四个无穷小坐标位移出发，分别要求变换后的 $g_{00}=1$ 和 $g_{0\alpha}=0$。前一条件限制时间位移，后一条件给出空间位移随时间的变化率。

### 保持同步性的条件

取 $c=1$，初始度规为 $ds^2=dt^2-\gamma_{\alpha\beta}(t,x)dx^\alpha dx^\beta$。设

$$
t'=t+\varphi(t,x),\qquad
x'^\alpha=x^\alpha+\xi^\alpha(t,x),
\qquad
\zeta^i=(\varphi,\xi^\alpha).
$$

把新旧度规的分量函数在相同的坐标数值处比较。从逆变换 $x^i=x'^i-\zeta^i(x')$ 及度规的坐标变换律，保留一阶小量得

$$
\delta g_{ik}
=-\zeta^j\partial_j g_{ik}
-g_{jk}\partial_i\zeta^j-g_{ij}\partial_k\zeta^j.
$$

代入同步度规的时间分量，

$$
\delta g_{00}=-2\partial_t\varphi,\qquad
\delta g_{0\alpha}
=\gamma_{\alpha\beta}\partial_t\xi^\beta-\partial_\alpha\varphi.
$$

令两者为零，可知 $\varphi=\varphi(x)$，并有 $\partial_t\xi^\alpha=\gamma^{\alpha\beta}(t,x)\partial_\beta\varphi$。固定一个参考时刻 $t_*$，积分即得

$$
\boxed{
\begin{aligned}
t'&=t+\varphi(x),\\
x'^\alpha&=x^\alpha+f^\alpha(x)
+\partial_\beta\varphi(x)\int_{t_*}^{t}\gamma^{\alpha\beta}(s,x)\,ds.
\end{aligned}
}
$$

$f^\alpha(x)=\xi^\alpha(t_*,x)$ 是任意的无穷小空间矢量。任取标量 $\varphi(x)$ 和矢量 $f^\alpha(x)$，上式都满足两个同步条件，故共有四个任意的空间函数。

### 空间度规的变化

将同一变换律用于 $g_{\alpha\beta}=-\gamma_{\alpha\beta}$，并用 $D_\alpha$ 表示 $\gamma_{\alpha\beta}(t,x)$ 的空间协变导数。令 $\xi_\alpha=\gamma_{\alpha\beta}\xi^\beta$、$\varkappa_{\alpha\beta}=\partial_t\gamma_{\alpha\beta}$，则

$$
\begin{aligned}
\delta\gamma_{\alpha\beta}
&=-\varphi\,\partial_t\gamma_{\alpha\beta}
-\xi^\mu\partial_\mu\gamma_{\alpha\beta}
-\gamma_{\mu\beta}\partial_\alpha\xi^\mu
-\gamma_{\alpha\mu}\partial_\beta\xi^\mu\\
&=-\varphi\,\varkappa_{\alpha\beta}
-D_\alpha\xi_\beta-D_\beta\xi_\alpha.
\end{aligned}
$$

中英材料对空间协变导数项给出了相反符号。采用题中 $x'^\alpha=x^\alpha+\xi^\alpha$ 的被动坐标变换，并在相同坐标数值处比较分量函数时，中文材料的负号成立。例如，取 $\varphi=0$，在局部平直空间令 $x'^1=(1+\eta)x^1$，则 $\gamma'_{11}=(1+\eta)^{-2}\gamma_{11}$，其一阶变化是 $-2\eta\gamma_{11}$，与上式一致。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

Solution: The transformation has the form

$$
t \rightarrow t + \varphi (x ^ {1}, x ^ {2}, x ^ {3}), x ^ {\alpha} \rightarrow x ^ {\alpha} + \xi^ {\alpha} (x ^ {1}, x ^ {2}, x ^ {3}, t),
$$

where $\varphi$ and $\xi^{\alpha}$ are small quantities. We are guaranteed that the condition $g_{00} = 1$ is satisfied by keeping $\varphi$ independent of $t$ ; to maintain the condition $g_{0\alpha} = 0$ , we must satisfy the equations

$$
\gamma_ {\alpha \beta} \frac {\partial \xi^ {\beta}}{\partial t} = \frac {\partial \varphi}{\partial x ^ {\alpha}},
$$

from which

$$
\xi^ {\alpha} = \frac {\partial \varphi}{\partial x ^ {\beta}} \int \gamma^ {\alpha \beta} d t + f ^ {\alpha} (x ^ {1}, x ^ {2}, x ^ {3}),\tag{1}
$$

where the $f^{\alpha}$ are again small quantities (forming a three-dimensional vector $\mathbf{f}$ ). The spatial metric tensor $\gamma_{\alpha \beta}$ is replaced by

$$
\gamma_ {\alpha \beta} \rightarrow \gamma_ {\alpha \beta} + \xi_ {\alpha ; \beta} + \xi_ {\beta ; \alpha} - \varphi \varkappa_ {\alpha \beta}\tag{2}
$$

[as can be easily verified using (94.3)].

Thus the transformation contains four arbitrary functions $(\varphi, f^{\alpha})$ of the space coordinates.

[Source: The Classical Theory of Fields, §99, Problem 3, English PDF p. 307.]

---

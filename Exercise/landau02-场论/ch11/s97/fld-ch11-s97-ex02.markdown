## 题面

> [中文第 2 卷 · §97 · 第 2 题 · 原书 PDF 第 338 页 · TeX](../../../../ConvertedLatex%28CN%29/02The%20Classical%20Theory%20of%20Fields/chapters/ch11-ex-s97-problems.tex) / [英文第 2 卷 · §99 · 第 2 题 · 原书 PDF 第 307 页 · TeX](../../../../ConvertedLatex%28EN%29/02The%20Classical%20Theory%20of%20Fields/chapters/ch11-ex-s99-problems.tex)

计算同步参考系中四维曲率张量 $R_{iklm}$ 的分量。

## 解答

### 解题思路

同步坐标下，含时间指标的联络只涉及空间度规的一阶时间导数。把它们代入曲率公式，按零、一个、两个时间指标分组，空间偏导项即可分别认作三维曲率或三维协变导数。

### 联络与曲率约定

取 $c=1$，使 $ds^2=dt^2-\gamma_{\alpha\beta}(t,x)dx^\alpha dx^\beta$。令 $\varkappa_{\alpha\beta}=\partial_t\gamma_{\alpha\beta}$，空间指标用同一时刻的 $\gamma_{\alpha\beta}$ 升降，$D_\alpha$ 为相应的三维协变导数。记三维联络及其曲率为 $\lambda^\alpha_{\beta\gamma}$、$P_{\alpha\beta\gamma\delta}$。四维联络为

$$
\Gamma^0_{\alpha\beta}=\frac12\varkappa_{\alpha\beta},\qquad
\Gamma^\alpha_{0\beta}=\Gamma^\alpha_{\beta0}=\frac12\varkappa_\beta{}^\alpha,\qquad
\Gamma^\alpha_{\beta\gamma}=\lambda^\alpha_{\beta\gamma},
\qquad
\Gamma^i_{00}=\Gamma^0_{0i}=0.
$$

采用

$$
R^i{}_{klm}
=\partial_l\Gamma^i_{mk}-\partial_m\Gamma^i_{lk}
+\Gamma^i_{lj}\Gamma^j_{mk}-\Gamma^i_{mj}\Gamma^j_{lk},
\qquad
R_{iklm}=g_{ij}R^j{}_{klm}.
$$

### 全空间分量

在 $R^\mu{}_{\beta\gamma\delta}$ 中，全空间联络给出 $P^\mu{}_{\beta\gamma\delta}$。联络乘积中取中间指标 $j=0$，得到 $(\varkappa_\gamma{}^\mu\varkappa_{\delta\beta}-\varkappa_\delta{}^\mu\varkappa_{\gamma\beta})/4$。用 $g_{\alpha\mu}=-\gamma_{\alpha\mu}$ 降低首指标，得

$$
R_{\alpha\beta\gamma\delta}
=-P_{\alpha\beta\gamma\delta}
+\frac14\left(
\varkappa_{\alpha\delta}\varkappa_{\beta\gamma}
-\varkappa_{\alpha\gamma}\varkappa_{\beta\delta}\right).
$$

### 含时间指标的分量

由于 $g_{00}=1$、$g_{0\alpha}=0$，降低首个时间指标时分量数值不变。含一个时间指标的分量为

$$
\begin{aligned}
R_{0\alpha\beta\gamma}
&=\frac12\left(
\partial_\beta\varkappa_{\alpha\gamma}
-\partial_\gamma\varkappa_{\alpha\beta}
+\varkappa_{\beta\mu}\lambda^\mu_{\gamma\alpha}
-\varkappa_{\gamma\mu}\lambda^\mu_{\beta\alpha}
\right)\\
&=\frac12\left(D_\beta\varkappa_{\alpha\gamma}
-D_\gamma\varkappa_{\alpha\beta}\right).
\end{aligned}
$$

将偏导数换成协变导数时，含 $\lambda^\mu_{\beta\gamma}=\lambda^\mu_{\gamma\beta}$ 的两项相消。含两个时间指标时，有

$$
R_{0\alpha0\beta}
=\partial_t\Gamma^0_{\beta\alpha}
-\Gamma^0_{\beta\mu}\Gamma^\mu_{0\alpha}
=\frac12\partial_t\varkappa_{\alpha\beta}
-\frac14\varkappa_{\alpha\mu}\varkappa_\beta{}^\mu.
$$

用 $R_{iklm}=-R_{kilm}=-R_{ikml}=R_{lmik}$ 即可确定所有指标排列，其中任意一对反对称指标都为 $0$ 的分量恒为零。若 $\gamma_{\alpha\beta}$ 与时间无关，则 $\varkappa_{\alpha\beta}=0$，只剩由空间度规决定的 $R_{\alpha\beta\gamma\delta}=-P_{\alpha\beta\gamma\delta}$。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

Solution: Using the Christoffel symbols (99.10) we find from (92.4):

$$
\begin{array}{l} R _ {\alpha \beta \gamma \delta} = - P _ {\alpha \beta \gamma \delta} + \frac {1}{4} (\varkappa_ {\alpha \delta} \varkappa_ {\beta \gamma} - \varkappa_ {\alpha \gamma} \varkappa_ {\beta \delta}), \\ R _ {0 \alpha \beta \gamma} = \frac {1}{2} (\varkappa_ {\alpha \gamma ; \beta} - \varkappa_ {\alpha \beta ; \gamma}), \\ R _ {0 \alpha 0 \beta} = \frac {1}{2} \frac {\partial}{\partial t} \varkappa_ {\alpha \beta} - \frac {1}{4} \varkappa_ {\alpha \gamma} \varkappa_ {\beta} ^ {\gamma}, \end{array}
$$

where $P_{\alpha \beta \gamma \delta}$ is the three-dimensional curvature tensor corresponding to the three-dimensional metric $\gamma_{\alpha \beta}$ .

[Source: The Classical Theory of Fields, §99, Problem 2, English PDF p. 307.]

---

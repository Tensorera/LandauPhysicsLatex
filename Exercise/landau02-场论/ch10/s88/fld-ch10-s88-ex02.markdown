## 题面

> [中文第 2 卷 · §88 · 第 2 题 · 原书 PDF 第 295 页 · TeX](../../../../ConvertedLatex%28CN%29/02The%20Classical%20Theory%20of%20Fields/chapters/ch10-ex-s88-problems.tex) / [英文第 2 卷 · §88 · 第 2 题 · 原书 PDF 第 264 页 · TeX](../../../../ConvertedLatex%28EN%29/02The%20Classical%20Theory%20of%20Fields/chapters/ch10-ex-s88-problems.tex)

导出光线在恒定引力场中传播的费马原理，并给出静态场中的形式。取 $x^0=ct$，度规分量与 $t$ 无关，在 $h=g_{00}>0$ 的区域把线元写成 $\mathrm ds^2=h(\mathrm dx^0-g_\alpha\mathrm dx^\alpha)^2-\mathrm dl^2$，其中 $g_\alpha=-g_{0\alpha}/h$，$\mathrm dl^2=\gamma_{\alpha\beta}\mathrm dx^\alpha\mathrm dx^\beta$ 是空间距离元。

## 解答

### 解题思路

时间平移对称性使波矢的协变时间分量 $k_0$ 沿光线守恒。把零长度条件与这个守恒量联用，就能将费马原理中的空间相位积分写成只依赖空间路径的泛函。

### 化简空间相位积分

在几何光学近似下，取波矢 $k_i=-\partial_i\psi$，其中 $\psi$ 是波的相位。恒定场中 $k_0$ 沿光线守恒，记 $k_0=\omega_0/c$，其中 $\omega_0$ 是相对于坐标时间 $t$ 的角频率。固定空间端点和 $\omega_0$，空间相位的驻值条件为

$$
\delta\int k_\alpha\,\mathrm dx^\alpha=0.
$$

由度规分解可得 $k_0=h(k^0-g_\alpha k^\alpha)$。光的波矢满足 $g_{ik}k^ik^k=0$，所以

$$
\gamma_{\alpha\beta}k^\alpha k^\beta
=h(k^0-g_\alpha k^\alpha)^2
=\frac{\omega_0^2}{c^2h}.
$$

沿未来指向的光线，$k^\alpha$ 与 $\mathrm dx^\alpha$ 同向，而 $\mathrm dx^\alpha/\mathrm dl$ 是三维单位切向量。因此

$$
k^\alpha=\frac{\omega_0}{c\sqrt h}\frac{\mathrm dx^\alpha}{\mathrm dl},
\qquad
k_\alpha=-g_\alpha k_0-\gamma_{\alpha\beta}k^\beta.
$$

第二式用四维度规降指标。将其与 $\mathrm dx^\alpha$ 缩并，利用 $\gamma_{\alpha\beta}\mathrm dx^\alpha\mathrm dx^\beta=\mathrm dl^2$，得到

$$
k_\alpha\,\mathrm dx^\alpha
=-\frac{\omega_0}{c}\left(
\frac{\mathrm dl}{\sqrt h}+g_\alpha\,\mathrm dx^\alpha
\right).
$$

略去固定的非零因子 $-\omega_0/c$，费马原理成为

$$
\boxed{\delta\int\left(
\frac{\mathrm dl}{\sqrt h}+g_\alpha\,\mathrm dx^\alpha
\right)=0.}
$$

### 传播时间与静态极限

对沿任意给定空间路径向前传播的光，$\mathrm ds^2=0$ 的未来指向分支给出 $\sqrt h(\mathrm dx^0-g_\alpha\mathrm dx^\alpha)=\mathrm dl$。因此费马泛函就是坐标传播时间的 $c$ 倍。固定空间端点与发射时刻时，实际光线使到达时刻取驻值。

静态场可以选取 $g_\alpha=0$ 的静态坐标，此时

$$
\boxed{\delta\int\frac{\mathrm dl}{\sqrt h}=0.}
$$

因子 $1/\sqrt h$ 随位置改变各段空间距离对传播时间的权重，所以光线一般与由 $\delta\int\mathrm dl=0$ 决定的空间测地线不同。若 $h$ 在所考虑的区域内为常数，两种驻值条件便一致。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

Solution: Fermat's principle (§ 53) states:

$$
\delta \int k _ {\alpha} d x ^ {\alpha} = 0,
$$

where the integral is taken along the ray, and the integral must be expressed in terms of the frequency $\omega_{0}$ (which is constant along the ray) and the coordinate differentials. Noting that $k_{0} = -\partial\psi/\partial x^{0} = (\omega_{0}/c)$ , we write:

$$
\frac {\omega_ {0}}{c} = k _ {0} = g _ {0 t} k ^ {t} = g _ {0 0} k ^ {0} + g _ {0 \alpha} k ^ {\alpha} = h (k ^ {0} - g _ {\alpha} k ^ {\alpha}).
$$

Substituting this in the relation $k_{i}k^{i}=g_{ik}k^{i}k^{k}=0$ , written in the form

$$
h (k ^ {0} - g _ {\alpha} k ^ {\alpha}) ^ {2} - \gamma_ {\alpha \beta} k ^ {\alpha} k ^ {\beta} = 0,
$$

we obtain:

$$
\frac {1}{h} \left(\frac {\omega_ {0}}{c}\right) ^ {2} - \gamma_ {\alpha \beta} k ^ {\alpha} k ^ {\beta} = 0.
$$

Noting that the vector $k^{\alpha}$ must have the direction of the vector $dx^{\alpha}$ , we then find:

$$
k ^ {\alpha} = \frac {\omega_ {0}}{c \sqrt {h}} \frac {d x ^ {\alpha}}{d l},
$$

where $dl$ (84.6) is the element of spatial distance along the ray. In order to obtain the expression for $k_{\alpha}$ , we write

$$
k ^ {\alpha} = g ^ {\alpha i} k _ {i} = g ^ {\alpha 0} k _ {0} + g ^ {\alpha \beta} k _ {\beta} = - g ^ {\alpha} \frac {\omega_ {0}}{c} - \gamma^ {\alpha \beta} k _ {\beta},
$$

so that

$$
k _ {\alpha} = - \gamma_ {\alpha \beta} \left(k ^ {\beta} + \frac {\omega_ {0}}{c} g ^ {\beta}\right) = - \frac {\omega_ {0}}{c} \left(\frac {\gamma_ {\alpha \beta}}{\sqrt {h}} \frac {d x ^ {\beta}}{d l} + g _ {\alpha}\right).
$$

Finally, multiplying by $dx^{\alpha}$ , we obtain Fermat's principle in the form (dropping the constant factor $\omega_0 / c$ ):

$$
\delta \int \left(\frac {d l}{\sqrt {h}} + g _ {\alpha} d x ^ {\alpha}\right) = 0.
$$

In a static field, we have simply:

$$
\delta \int \frac {d l}{\sqrt {h}} = 0.
$$

We call attention to the fact that in a gravitational field the ray does not propagate along the shortest line in space, since the latter would be defined by the equation $\delta\int dl=0$ .

[Source: The Classical Theory of Fields, §88, Problem 2, English PDF pp. 264–265.]

---

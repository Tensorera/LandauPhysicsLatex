## 题面

> [中文第 7 卷 · §27 · 第 1 题 · 原书 PDF 第 141 页 · TeX](../../../../ConvertedLatex%28CN%29/07Theory%20of%20Elasticity/chapters/ch04-ex-s27-problems.tex) / [英文第 7 卷 · §27 · 第 1 题 · 原书 PDF 第 138 页 · TeX](../../../../ConvertedLatex%28EN%29/07Theory%20of%20Elasticity/chapters/ch04-ex-s27-problems.tex)

用位移矢量写出各向同性介质中位错形变的平衡方程。

真实位错存在于晶体中，而晶体一般具有弹性各向异性。这里采用各向同性模型，仍可用它说明位错对平衡方程的影响。

## 解答

### 解题思路

先把无体力的应力平衡方程写成应变的方程。位错使位移绕线一周后改变一个伯格斯矢量，因此位移梯度的旋度在位错线上含有奇异项，转换为位移方程时必须保留这一项。

### 位移梯度与位错条件

按 $w_{ki}=\partial_k u_i$ 记位移梯度，其中 $\partial_k=\partial/\partial x_k$。$\mathbf u$ 在位错线外可以局部选取单值分支，$w_{ki}$ 则由各局部分支的共同梯度定义。记 $\boldsymbol\tau$ 为位错线的单位切向，$\mathbf b$ 为伯格斯矢量。采用本题的取向约定，绕线回路按法向 $-\boldsymbol\tau$ 的右手方向定向时，

$$
\oint w_{ki}\,\mathrm dx_k=b_i.
$$

在法向截面内用 $\boldsymbol\xi$ 表示以位错线为原点的坐标，$\delta^{(2)}(\boldsymbol\xi)$ 为截面积分等于 $1$ 的二维狄拉克分布。由上式和斯托克斯公式，

$$
e_{ilm}\partial_l w_{mk}
=-\tau_i b_k\,\delta^{(2)}(\boldsymbol\xi).
$$

用 $e_{ikn}$ 缩并。这里 $e_{ijk}$ 是 Levi-Civita 符号，所用恒等式为

$$
e_{ilm}e_{ikn}=\delta_{lk}\delta_{mn}-\delta_{ln}\delta_{mk}.
$$

英文材料把左边第一个符号误写成了 $e_{llm}$。按正确恒等式缩并后得

$$
\partial_k w_{nk}-\partial_n w_{kk}
=-(\boldsymbol\tau\times\mathbf b)_n\,\delta^{(2)}(\boldsymbol\xi).
$$

### 从应力平衡得到位移方程

设剪切模量为 $\mu$、泊松比为 $\sigma$，以 $\varepsilon_{ik}$ 表示小应变。各向同性线弹性本构关系和无体力平衡条件为

$$
\varepsilon_{ik}=\frac12(w_{ik}+w_{ki}),\qquad
\sigma_{ik}=2\mu\left(\varepsilon_{ik}
+\frac{\sigma}{1-2\sigma}\delta_{ik}\varepsilon_{ll}\right),
\qquad
\partial_k\sigma_{ik}=0.
$$

因为 $\varepsilon_{ll}=w_{ll}$，约去 $\mu$ 后有

$$
\partial_k w_{ik}+\partial_k w_{ki}
+\frac{2\sigma}{1-2\sigma}\partial_i w_{ll}=0.
$$

用位错条件将第一项换成 $\partial_i w_{ll}-(\boldsymbol\tau\times\mathbf b)_i\delta^{(2)}(\boldsymbol\xi)$，得到

$$
\partial_k w_{ki}+\frac{1}{1-2\sigma}\partial_i w_{ll}
=(\boldsymbol\tau\times\mathbf b)_i\,\delta^{(2)}(\boldsymbol\xi).
$$

于是所求方程为

$$
\boxed{
\Delta\mathbf u+\frac{1}{1-2\sigma}\nabla(\nabla\cdot\mathbf u)
=(\boldsymbol\tau\times\mathbf b)\,\delta^{(2)}(\boldsymbol\xi).
}
$$

这里对多值 $\mathbf u$ 的二阶算符应理解为先取局部分支的共同梯度 $w_{ki}$，再对这个梯度作分布导数。若用带跳跃切面的单值代表作分布微分，还须从其梯度中扣除人为切面上的跳跃项。位移解同时必须满足伯格斯环量条件。例如螺型位错有 $\boldsymbol\tau\times\mathbf b=0$，但其位移绕线一周仍有非零增量。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. In terms of the stress tensor or strain tensor the equations of equilibrium have the usual form $\partial\sigma_{ik}/\partial x_{k}=0$ or, substituting $\sigma_{ik}$ from (5.11),

$$
\frac {\partial u _ {i k}}{\partial x _ {k}} + \frac {\sigma}{1 - 2 \sigma} \frac {\partial u _ {l l}}{\partial x _ {i}} = 0.\tag{1}
$$

To convert to the vector $\mathbf{u}$ we must use the differential condition (27.6). Multiplying (27.6) by $e_{ikn}$ and summing over $i$ and $k$ , we obtain §

$$
\frac {\partial w _ {n k}}{\partial x _ {k}} - \frac {\partial w _ {k k}}{\partial x _ {n}} = - (\boldsymbol {\tau} \times \mathbf {b}) _ {n} \delta (\boldsymbol {\xi}).\tag{2}
$$

Writing (1) in the form

$$
\frac {1}{2} \frac {\partial w _ {i k}}{\partial x _ {k}} + \frac {1}{2} \frac {\partial w _ {k i}}{\partial x _ {k}} + \frac {\sigma}{1 - 2 \sigma} \frac {\partial w _ {l l}}{\partial x _ {i}} = 0
$$

and substituting (2), we find

$$
\frac {\partial w _ {k i}}{\partial x _ {k}} + \frac {1}{1 - 2 \sigma} \frac {\partial w _ {l l}}{\partial x _ {i}} = (\boldsymbol {\tau} \times \mathbf {b}) _ {i} \delta (\boldsymbol {\xi}).
$$

Now changing to $\mathbf{u}$ in accordance with (27.2), we find the required equation for the multivalued function $\mathbf{u}(\mathbf{r})$ :

$$
\triangle \mathbf {u} + \frac {1}{1 - 2 \sigma} \operatorname{grad} \operatorname{div} \mathbf {u} = \tau \times \mathbf {b} \delta (\xi).\tag{3}
$$

‡ The physical meaning of this and other problems relating to an isotropic medium is purely conventional, since actual dislocations by their nature occur only in crystals, i.e. in anisotropic media. Such problems have illustrative value, however.

§ Using also the formula $e_{llm}e_{ikn} = \delta_{lk}\delta_{mn} - \delta_{ln}\delta_{mk}$ .

---

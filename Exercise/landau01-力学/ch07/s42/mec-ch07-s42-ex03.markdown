## 题面

> [中文第 1 卷 · §42 · 第 3 题 · 原书 PDF 第 157 页 · TeX](../../../../ConvertedLatex%28CN%29/01Mechanics/chapters/ch07-ex-s42-problems.tex) / [英文第 1 卷 · §42 · 第 3 题 · 原书 PDF 第 165 页 · TeX](../../../../ConvertedLatex%28EN%29/01Mechanics/chapters/ch07-ex-s42-problems.tex)

设 $\varphi(\boldsymbol r,\boldsymbol p)$ 是质点坐标和动量的任意可微标量函数，这里的标量指 $\boldsymbol r$ 和 $\boldsymbol p$ 绕原点同时旋转时函数值保持不变。证明

$$
\{\varphi,M_z\}=0,
\qquad M_z=xp_y-yp_x.
$$

## 解答

### 解题思路

标量函数在位置和动量一起绕 $z$ 轴旋转时保持不变。把这个旋转写到无穷小角度的一阶，就能将它对 $\varphi$ 的作用与 $\{\varphi,M_z\}$ 逐项对应。

### 将泊松括号写成旋转导数

记 $\boldsymbol e_z$ 为沿正 $z$ 轴的单位矢量。由 $M_z=xp_y-yp_x$ 可得

$$
\nabla_{\boldsymbol p}M_z=(-y,x,0)=\boldsymbol e_z\times\boldsymbol r,
\qquad
\nabla_{\boldsymbol r}M_z=(p_y,-p_x,0)=-\boldsymbol e_z\times\boldsymbol p.
$$

代入本节的泊松括号定义，有

$$
\{\varphi,M_z\}
=-\nabla_{\boldsymbol r}\varphi\cdot(\boldsymbol e_z\times\boldsymbol r)
-\nabla_{\boldsymbol p}\varphi\cdot(\boldsymbol e_z\times\boldsymbol p).
$$

设 $\mathcal R_z(\alpha)$ 表示绕 $z$ 轴转过角度 $\alpha$ 的旋转。它在 $\alpha=0$ 处对 $\boldsymbol r$ 和 $\boldsymbol p$ 的导数分别为 $\boldsymbol e_z\times\boldsymbol r$ 和 $\boldsymbol e_z\times\boldsymbol p$。由链式法则，

$$
\{\varphi,M_z\}
=-\left.\frac{d}{d\alpha}
\varphi\bigl(\mathcal R_z(\alpha)\boldsymbol r,\,
             \mathcal R_z(\alpha)\boldsymbol p\bigr)\right|_{\alpha=0}.
$$

括号内的函数值由旋转不变性保持恒定，因而 $\boxed{\{\varphi,M_z\}=0}$。例如 $r^2$、$p^2$ 和 $\boldsymbol r\cdot\boldsymbol p$ 都在这种共同旋转下保持不变。上式也表明，对这个特定结论，只要求 $\varphi$ 在绕 $z$ 轴的共同旋转下保持不变就足够了。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. Such a function $\phi$ can depend on the components of the vectors $\mathbf{r}$ and $\mathbf{p}$ only through the combinations $\mathbf{r}^2, \mathbf{p}^2, \mathbf{r} \cdot \mathbf{p}$ . Hence

$$
\frac {\partial \phi}{\partial \mathbf {r}} = \frac {\partial \phi}{\partial (\mathbf {r} ^ {2})} \cdot 2 \mathbf {r} + \frac {\partial \phi}{\partial (\mathbf {p} \cdot \mathbf {r})} \cdot \mathbf {p},
$$

and similarly for $\partial \phi / \partial p$ . The required relation may be verified by direct calculation from formula (42.5), using these formulae for the partial derivatives.

[Source: Mechanics, §42, Problem 3, English PDF p. 165.]

---

## 题面

> [中文第 8 卷 · §13 · 第 2 题 · 原书 PDF 第 91 页 · TeX](../../../../ConvertedLatex%28CN%29/08Electrodynamics%20of%20Continuous%20Media/chapters/ch02-ex-s13-problems.tex) / [英文第 8 卷 · §13 · 第 2 题 · 原书 PDF 第 70 页 · TeX](../../../../ConvertedLatex%28EN%29/08Electrodynamics%20of%20Continuous%20Media/chapters/ch02-ex-s13-problems.tex)

求点电荷在均匀各向异性介质中产生的电场。第 2 至第 6 题中的各向异性介质均无热释电性。采用高斯单位制。

## 解答

### 解题思路

沿介电张量的主轴写出泊松方程，按各主值的平方根缩放对应坐标，就能把微分算符化为普通拉普拉斯算符。点电荷的狄拉克 $\delta$ 函数也随坐标变换，因此要用体积雅可比确定变换后源项的系数。

### 缩放坐标并求电势

把电荷 $e$ 放在原点。均匀介质的介电张量 $\boldsymbol\varepsilon$ 对称且正定，主值为 $\varepsilon^{(x)},\varepsilon^{(y)},\varepsilon^{(z)}$。由 $\mathbf D=\boldsymbol\varepsilon\mathbf E$、$\mathbf E=-\nabla\varphi$ 和高斯定律，在主轴坐标中有

$$
\sum_{i=x,y,z}\varepsilon^{(i)}
\frac{\partial^2\varphi}{\partial x_i^2}
=-4\pi e\,\delta^{(3)}(\mathbf r).
$$

定义 $x_i'=x_i/\sqrt{\varepsilon^{(i)}}$。于是 $\partial_{x_i}=(\varepsilon^{(i)})^{-1/2}\partial_{x_i'}$，而体积元和 $\delta$ 函数满足

$$
\mathrm d^3r=J\,\mathrm d^3r',\qquad
\delta^{(3)}(\mathbf r)=\frac{\delta^{(3)}(\mathbf r')}{J},
\qquad J=\sqrt{\det\boldsymbol\varepsilon}.
$$

英文 OCR 中的 $z'$ 一式误写成乘以 $\sqrt{\varepsilon^{(z)}}$。三个轴都应除以相应的平方根，才能消去二阶导数前的系数。变换后有

$$
\nabla'^2\varphi=-\frac{4\pi e}{J}\delta^{(3)}(\mathbf r').
$$

取无穷远处电势为零，解为 $e/(J|\mathbf r'|)$。写回原坐标，令 $s=\sqrt{\mathbf r\cdot\boldsymbol\varepsilon^{-1}\mathbf r}$，则

$$
\boxed{\varphi(\mathbf r)=\frac{e}{Js}},\qquad
s^2=\frac{x^2}{\varepsilon^{(x)}}+
     \frac{y^2}{\varepsilon^{(y)}}+
     \frac{z^2}{\varepsilon^{(z)}}.
$$

### 求电场和电感应强度

由 $\nabla s=\boldsymbol\varepsilon^{-1}\mathbf r/s$，得

$$
\boxed{
\mathbf E(\mathbf r)=\frac{e\,\boldsymbol\varepsilon^{-1}\mathbf r}{Js^3},
\qquad
\mathbf D(\mathbf r)=\frac{e\,\mathbf r}{Js^3}
},\qquad \mathbf r\ne\mathbf 0.
$$

$\mathbf D$ 沿径向，$\mathbf E$ 的方向由介电张量决定。若三个主值都等于 $\varepsilon$，则 $s=r/\sqrt{\varepsilon}$、$J=\varepsilon^{3/2}$，电势化为 $e/(\varepsilon r)$。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. The field of a point charge is given by the equation div $\mathbf{D} = 4\pi e\delta (\mathbf{r})$ (the charge being at the origin). In an anisotropic medium $D_{i} = \varepsilon_{ik}E_{k} = -\varepsilon_{ik}\partial \phi /\partial x_{k}$ ; taking the coordinate axes $x,y,z$ along the principal axes of the tensor $\varepsilon_{ik}$ , we obtain for the potential the equation

$$
\varepsilon^ {(x)} \partial^ {2} \phi / \partial x ^ {2} + \varepsilon^ {(y)} \partial^ {2} \phi / \partial y ^ {2} + \varepsilon^ {(z)} \partial^ {2} \phi / \partial z ^ {2} = - 4 \pi e \hat {c} (\mathbf {r}).
$$

<!-- Source PDF p. 71 -->

By the introduction of new variables

$$
x ^ {\prime} = x / \sqrt {\varepsilon^ {(x)}}, \qquad y ^ {\prime} = y / \sqrt {\varepsilon^ {(y)}}, \qquad z ^ {\prime} = z \sqrt {\varepsilon^ {(z)}},\tag{1}
$$

this becomes

$$
\angle^ {\prime} \phi = - \frac {4 \pi e}{\sqrt {\left(\varepsilon^ {(x)} \varepsilon^ {(y)} \varepsilon^ {(z)}\right)}} \delta (\mathbf {r} ^ {\prime})
$$

which formally differs from the equation for the field in a vacuum only in that $e$ is replaced by $e' = e_i / \sqrt{e^{(x)}e^{(y)}e^{(z)}}$ . Hence

$$
\phi = \frac {e ^ {\prime}}{r ^ {\prime}} = \frac {e}{\sqrt {\left(\varepsilon^ {(x)} \varepsilon^ {(y)} \varepsilon^ {(z)}\right)}} \left[ \frac {x ^ {2}}{\varepsilon^ {(x)}} + \frac {y ^ {2}}{\varepsilon^ {(y)}} + \frac {z ^ {2}}{\varepsilon^ {(z)}} \right] ^ {- \frac {1}{2}}.
$$

In tensor notation, independent of the system of coordinates chosen, we have

$$
\phi = e / \sqrt {(| \varepsilon | \varepsilon^ {- 1} {} _ {i k} x _ {i} x _ {k})},
$$

where $|\varepsilon|$ is the determinant of the tensor $\varepsilon_{ik}$ .

<!-- Source footnote, PDF p. 70 -->
‡ In Problems 2–6 the anisotropic dielectric is assumed to be non-pyroelectric.

---

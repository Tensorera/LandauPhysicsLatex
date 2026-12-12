## 题面

> [中文第 8 卷 · §85 · 第 1 题 · 原书 PDF 第 377 页 · TeX](../../../../ConvertedLatex%28CN%29/08Electrodynamics%20of%20Continuous%20Media/chapters/ch10-ex-s85-problems.tex) / [英文第 8 卷 · §85 · 第 1 题 · 原书 PDF 第 306 页 · TeX](../../../../ConvertedLatex%28EN%29/08Electrodynamics%20of%20Continuous%20Media/chapters/ch10-ex-s85-problems.tex)

求变换参考系时，光在介质中的传播速度，也就是群速度，遵循的变换规律。

## 解答

### 解题思路

群速度由色散曲线的微分 $\mathrm d\omega=\mathbf u\cdot\mathrm d\mathbf k$ 定义。将波四矢量的洛伦兹变换微分，再把 $\mathrm d\omega$ 写成 $\mathrm d\mathbf k$ 的线性组合，就能逐分量读出群速度。

### 变换色散关系的微分

设 $K'$ 相对于 $K$ 以速度 $v$ 沿共同的 $x$ 轴运动，带撇号的量在 $K'$ 中测量，记 $\gamma_v=(1-v^2/c^2)^{-1/2}$。对于同一可微色散支，波四矢量变换给出

$$
k_x'=\gamma_v\left(k_x-\frac{v\omega}{c^2}\right),\qquad
k_y'=k_y,\qquad k_z'=k_z,\qquad
\omega=\gamma_v(\omega'+vk_x').
$$

由 $\mathrm d\omega'=\mathbf u'\cdot\mathrm d\mathbf k'$，最后一式变为

$$
\mathrm d\omega
=\gamma_v\bigl[(u_x'+v)\,\mathrm dk_x'
+u_y'\,\mathrm dk_y'+u_z'\,\mathrm dk_z'\bigr].
$$

代入 $\mathrm dk_x'=\gamma_v(\mathrm dk_x-v\,\mathrm d\omega/c^2)$，移项并除以 $\gamma_v^2$，得到

$$
\left(1+\frac{vu_x'}{c^2}\right)\mathrm d\omega
=(u_x'+v)\,\mathrm dk_x
+\frac{u_y'\,\mathrm dk_y+u_z'\,\mathrm dk_z}{\gamma_v}.
$$

与 $\mathrm d\omega=\mathbf u\cdot\mathrm d\mathbf k$ 逐项比较，得

$$
\boxed{
u_x=\frac{u_x'+v}{1+vu_x'/c^2},\qquad
u_y=\frac{u_y'}{\gamma_v(1+vu_x'/c^2)},\qquad
u_z=\frac{u_z'}{\gamma_v(1+vu_x'/c^2)}.
}
$$

这就是通常的相对论速度合成公式。逆变换可由交换带撇和不带撇的量并令 $v\mapsto -v$ 得到。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. By the definition of the group velocity u, $d\omega = u \cdot dk$ and $d\omega' = u' \cdot dk'$ , the primed and unprimed quantities referring to the frames $K'$ and $K'$ ; $K'$ moves with velocity v relative to K. According to the Lorentz transformation formulae for a wave four-vector,

$$
k _ {x} ^ {\prime} = \gamma (k _ {x} - v \omega / c ^ {2}), k _ {y} ^ {\prime} = k _ {y}, k _ {z} ^ {\prime} = k _ {z}, \omega = \gamma (\omega^ {\prime} + v k _ {x} ^ {\prime}),
$$

where $\gamma = 1 / \sqrt{(1 - v^2 / c^2)}$ ; the $x$ and $x'$ axes are parallel to $v$ . The last of these expressions gives

$$
\mathrm{d} \omega = \gamma (\mathrm{d} \omega^ {\prime} + v \mathrm{d} k _ {x} ^ {\prime}) = \gamma (\mathbf {u} ^ {\prime} \cdot \mathrm{d} \mathbf {k} ^ {\prime} + v \mathrm{d} k _ {x} ^ {\prime}).
$$

Substituting dk' in terms of dk and dω from the other expressions, and collecting terms in dω, gives

$$
\gamma (1 + v v _ {x} ^ {\prime} / c ^ {2}) \mathrm{d} \omega = \gamma (u _ {x} ^ {\prime} + v) \mathrm{d} k _ {x} + u _ {y} ^ {\prime} \mathrm{d} k _ {y} + u _ {z} ^ {\prime} \mathrm{d} k _ {z}.
$$

Comparison with $\mathrm{d}\omega = \mathbf{u} \cdot \mathrm{dk}$ shows that the velocities $\mathbf{u}'$ and $\mathbf{v}$ give $\mathbf{u}$ by the usual relativistic formulae for the addition of velocities, as expected.

---

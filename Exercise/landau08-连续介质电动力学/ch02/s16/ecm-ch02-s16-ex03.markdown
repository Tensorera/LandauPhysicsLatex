## 题面

> [中文第 8 卷 · §16 · 第 3 题 · 原书 PDF 第 105 页 · TeX](../../../../ConvertedLatex%28CN%29/08Electrodynamics%20of%20Continuous%20Media/chapters/ch02-ex-s16-problems.tex) / [英文第 8 卷 · §16 · 第 3 题 · 原书 PDF 第 81 页 · TeX](../../../../ConvertedLatex%28EN%29/08Electrodynamics%20of%20Continuous%20Media/chapters/ch02-ex-s16-problems.tex)

均匀的各向同性固体介电体内存在外加自由电荷。求介电体内部的体积力密度。采用高斯单位制。

## 解答

### 解题思路

体积力密度是总应力张量的散度。对电应力求散度时，用静电场的无旋条件把一部分导数合并为 $\nabla E^2$，再用高斯定律把含 $\nabla\cdot\mathbf E$ 的项写成自由电荷密度乘电场。

### 对总应力求散度

记无场弹性应力为 $\sigma^{(0)}_{ik}$，无应变时的介电常量为 $\varepsilon_0$，电致伸缩系数为 $a_1,a_2$。它们在均匀介质中取常量，介电张量对小应变的一阶修正约定为 $a_1u_{ik}+a_2u_{\ell\ell}\delta_{ik}$，其中重复指标求和，$\delta_{ik}$ 为克罗内克符号。保留到电场二次阶，总应力为

$$
\sigma_{ik}
=\sigma^{(0)}_{ik}
+\frac{1}{4\pi}\left(\varepsilon_0-\frac{a_1}{2}\right)E_iE_k
-\frac{\varepsilon_0+a_2}{8\pi}E^2\delta_{ik},
\qquad E^2=\mathbf E\cdot\mathbf E.
$$

由静电条件 $\partial_k E_i=\partial_i E_k$，得到

$$
\partial_k(E_iE_k)
=E_k\partial_i E_k+E_i\partial_k E_k
=\frac12\partial_i E^2+E_i\nabla\cdot\mathbf E.
$$

将其代入 $f_i=\partial_k\sigma_{ik}$。来自 $E_iE_k$ 项和各向同性应力项的梯度系数合并为

$$
\frac{\varepsilon_0-a_1/2}{8\pi}
-\frac{\varepsilon_0+a_2}{8\pi}
=-\frac{a_1/2+a_2}{8\pi}.
$$

设外加自由电荷密度为 $\rho_{\mathrm{ex}}$。在所保留的阶次内，可用 $\mathbf D\simeq\varepsilon_0\mathbf E$，从而 $\nabla\cdot\mathbf E\simeq 4\pi\rho_{\mathrm{ex}}/\varepsilon_0$。因此

$$
\boxed{
f_i
=\frac{\partial\sigma^{(0)}_{ik}}{\partial x_k}
-\frac{1}{8\pi}\left(\frac{a_1}{2}+a_2\right)
\frac{\partial E^2}{\partial x_i}
+\left(1-\frac{a_1}{2\varepsilon_0}\right)\rho_{\mathrm{ex}}E_i
}.
$$

第一项是普通弹性应力的贡献，后两项是电场引入的体积力密度。当 $a_1=a_2=0$ 时，电场贡献化为 $\rho_{\mathrm{ex}}\mathbf E$。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. Assuming $\varepsilon_0, a_1, a_2$ constant and using the equations $\operatorname{curl} \mathbf{E} = 0$ , $\operatorname{div} \mathbf{D} \cong \varepsilon_0 \operatorname{div} \mathbf{E} = 4\pi \rho_{ex}$ , we have from (16.4)

$$
f _ {i} = \frac {\partial \sigma_ {i k}}{\partial x _ {k}} = \frac {\partial \sigma_ {i k} ^ {(0)}}{\partial x _ {k}} - \frac {1}{8 \pi} (\frac {1}{2} a _ {1} + a _ {2}) \frac {\partial E ^ {2}}{\partial x _ {i}} + \left(1 - \frac {a _ {1}}{2 \varepsilon_ {0}}\right) \rho_ {\mathrm{ex}} E _ {i}.
$$

---

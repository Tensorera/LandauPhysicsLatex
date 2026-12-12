## 题面

> [中文第 7 卷 · §16 · 第 6 题 · 原书 PDF 第 86 页 · TeX](../../../../ConvertedLatex%28CN%29/07Theory%20of%20Elasticity/chapters/ch02-ex-s16-problems.tex) / [英文第 7 卷 · §16 · 第 6 题 · 原书 PDF 第 84 页 · TeX](../../../../ConvertedLatex%28EN%29/07Theory%20of%20Elasticity/chapters/ch02-ex-s16-problems.tex)

求任意截面形状的薄壁管的扭转刚度。设管壁厚度为 $h$，管的截面为单孔闭合截面。

## 解答

### 解题思路

闭合薄壁管的内外边界各有一个常值应力函数，壁厚方向上的函数差决定沿管壁传递的剪应力。绕孔一周时轴向翘曲必须回到原值，这一条件可定出两个边界之间的函数差。

### 闭合薄壁管的扭转刚度

设处处相同的壁厚 $h$ 远小于截面的特征尺寸，$L$ 为管壁中线的周长，$S$ 为该中线围成的面积，$\mu$ 为剪切模量。令外边界上 $\chi=0$，内边界上 $\chi=\chi_1$。用 $n$ 表示从外壁向内壁量取的距离，薄壁近似给出

$$
\chi\simeq\chi_1\frac{n}{h}.
$$

应力函数与翘曲函数 $\psi$ 满足 $\psi_x=y+2\chi_y$ 和 $\psi_y=-x-2\chi_x$。取绕内孔逆时针为正向，令 $S_i$ 为内边界所围面积，$\boldsymbol n_m$ 为材料区域在内边界处的外法线，即指向孔内。翘曲单值条件给出

$$
0=\oint_{\text{内边界}}\mathrm d\psi
=\oint_{\text{内边界}}(y\,\mathrm dx-x\,\mathrm dy)
+2\oint_{\text{内边界}}\frac{\partial\chi}{\partial n_m}\,\mathrm ds
=-2S_i+2\oint_{\text{内边界}}\frac{\partial\chi}{\partial n_m}\,\mathrm ds.
$$

于是以中线的周长和面积取首阶值，有 $\chi_1L/h\simeq S$。

对材料截面 $A_m$ 作分部积分。外边界上的 $\chi$ 为零，内边界的外法线指向孔内，所以 $\oint_{\text{内边界}}(x,y)\cdot\boldsymbol n_m\,\mathrm ds=-2S_i$。由此，

$$
C=-2\mu\int_{A_m}(x\chi_x+y\chi_y)\,\mathrm dA
=4\mu\int_{A_m}\chi\,\mathrm dA+4\mu\chi_1 S_i.
$$

体积分的量级为 $\chi_1 Lh$，而 $\chi_1 S_i$ 的量级为 $\chi_1 S$。在 $Lh\ll S$ 的薄壁极限，得到

$$
\boxed{C\simeq\frac{4\mu hS^2}{L}.}
$$

取圆管的中线半径为 $R_m$，代入 $S=\pi R_m^2$ 和 $L=2\pi R_m$，可得 $2\pi\mu R_m^3h$，与圆管精确结果的薄壁极限一致。

### 沿一条母线纵向剪开后

剪开后，原内、外边界通过切口连成同一条自由边界，整个边界上的应力函数可统一取为零。远离切口，在管壁曲率半径远大于 $h$ 时，应力函数在厚度上具有与薄矩形截面相同的抛物线分布。沿管壁中线积分，相当于在薄板结果中以 $L$ 代替宽度 $d$，于是

$$
\boxed{C_{\text{开口}}\simeq\frac{\mu Lh^3}{3}},\qquad
\frac{C_{\text{开口}}}{C_{\text{闭合}}}\simeq\frac{L^2h^2}{12S^2}\ll1.
$$

所给英文式 $\mu Lh^2/2$ 少了一个长度因子，其量纲为力乘长度。扭转刚度的量纲为力乘长度的平方，且厚度方向抛物线分布的积分正比于 $h^3$。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. Since the walls are thin, we can assume that $\chi$ varies through the wall thickness $h$ , from zero on one side to $\chi_1$ on the other, according to the linear law $\chi = \chi_1 y / h$ ( $y$ being a co-ordinate measured through the wall). Then the condition (16.13) gives $\chi_1 L / h = S$ , where $L$ is the perimeter of the pipe cross-section and $S$ the area which it encloses. The second term in the expression (16.17) is small compared with the first, and we obtain $C = 4hS^2\mu / L$ . If the pipe is cut longitudinally along a generator, the torsional rigidity falls sharply, becoming (by the result of Problem 4) $C = \frac{1}{2}\mu L h^2$ .

---

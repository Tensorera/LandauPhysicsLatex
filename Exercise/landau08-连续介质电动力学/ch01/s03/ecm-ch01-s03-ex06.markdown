## 题面

> [中文第 8 卷 · §3 · 第 6 题 · 原书 PDF 第 37 页 · TeX](../../../../ConvertedLatex%28CN%29/08Electrodynamics%20of%20Continuous%20Media/chapters/ch01-ex-s03-problems.tex) / [英文第 8 卷 · §3 · 第 6 题 · 原书 PDF 第 29 页 · TeX](../../../../ConvertedLatex%28EN%29/08Electrodynamics%20of%20Continuous%20Media/chapters/ch01-ex-s03-problems.tex)

求一个电偶极子与平面导体表面之间的吸引能。设导体平面无限大，取偶极子离平面无穷远时的能量为零。采用高斯单位制。

## 解答

### 解题思路

先用镜像偶极求导体感应电荷在真实偶极处产生的电场。感应电荷随真实偶极的建立而逐步增加，因此可用逐渐建立偶极的做功来确定能量系数。

### 求镜像偶极的电场

取 $x$ 轴垂直于平面，指向真实偶极，偶极中心距平面为 $x>0$。将偶极矩写成 $\mathbf p=p_x\hat{\mathbf x}+p_y\hat{\mathbf y}$，其中 $y$ 轴沿偶极矩的切向分量。把真实偶极看成一对异号点电荷，并分别将两电荷关于平面反射且反号，可知镜像偶极中心位于 $-x$，其偶极矩为

$$
\mathbf p'=p_x\hat{\mathbf x}-p_y\hat{\mathbf y}.
$$

垂直分量经历了位置反射和电荷反号，因而保留符号。切向分量只受电荷反号影响。真实偶极距镜像 $2x$，由偶极场公式得

$$
\mathbf E_{\rm ind}
=\frac{3(\mathbf p'\cdot\hat{\mathbf x})\hat{\mathbf x}-\mathbf p'}{(2x)^3}
=\frac{2p_x\hat{\mathbf x}+p_y\hat{\mathbf y}}{8x^3}.
$$

### 计算真实体系的吸引能

固定偶极的位置和取向，把偶极矩从零逐渐增至 $\mathbf p$。当偶极矩为 $s\mathbf p$ 时，线性静电响应给出的感应场为 $s\mathbf E_{\rm ind}$，其中 $0\le s\le1$。增加偶极矩 $\mathbf p\,ds$ 所做的、与导体有关的功为 $-s\mathbf E_{\rm ind}\cdot\mathbf p\,ds$。积分得

$$
\boxed{
\mathcal U
=-\frac12\,\mathbf p\cdot\mathbf E_{\rm ind}
=-\frac{2p_x^2+p_y^2}{16x^3}
}.
$$

题给解答中的分母 $8x^3$ 来自直接计算 $-\mathbf p\cdot\mathbf E_{\rm ind}$，它是把真偶极与像偶极作为两个给定偶极时的相互作用能。导体的感应电荷随真实偶极一起变化，因而真实体系的能量有上面推导的 $1/2$ 因子。固定偶极取向时，由此求得 $F_x=-\partial\mathcal U/\partial x=-3(2p_x^2+p_y^2)/(16x^4)$，负号表示力指向导体。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. We take the $x$ -axis perpendicular to the surface of the conductor, and passing through the dipole; let the dipole moment vector $\mathcal{P}$ lie in the $xy$ -plane. The image of the dipole is at the point $-x$ and has a moment $\mathcal{P}'_x = \mathcal{P}_x, \mathcal{P}'_y = -\mathcal{P}_y$ . The required energy of attraction is the energy of the interaction between the dipole and its image, and is $\mathcal{U} = -(2\mathcal{P}_x^2 + \mathcal{P}_y^2)/8x^3$ .

---

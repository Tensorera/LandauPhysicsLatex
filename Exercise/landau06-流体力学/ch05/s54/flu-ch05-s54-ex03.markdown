## 题面

> [中文第 6 卷 · §54 · 第 3 题 · 原书 PDF 第 252 页 · TeX](../../../../ConvertedLatex%28CN%29/06Fluid%20Mechanics/chapters/ch05-ex-s54-problems.tex) / [英文第 6 卷 · §54 · 第 3 题 · 原书 PDF 第 226 页 · TeX](../../../../ConvertedLatex%28EN%29/06Fluid%20Mechanics/chapters/ch05-ex-s54-problems.tex)

在非均匀加热的湍流中，推导下列两个局部关联函数之间的关系（A. M. 亚格洛姆，1949）

$$
B_{TT}=\left\langle(T_2-T_1)^2\right\rangle,\qquad
B_{iTT}=\left\langle(v_{2i}-v_{1i})(T_2-T_1)^2\right\rangle.
$$

这里 $T_1,T_2$ 是同一时刻两点的温度，$v_{1i},v_{2i}$ 是两点速度的第 $i$ 个分量，尖括号表示统计平均。

## 解答

### 解题思路

分别在两点使用温度的对流扩散方程，由此求出两点温度乘积的演化。局部均匀性把空间导数化成对两点间距的导数，局部各向同性再把散度化成径向导数，这样就能直接积分。

### 从温度方程得到两点关联方程

记 $\boldsymbol r=\boldsymbol x_2-\boldsymbol x_1$，$r=|\boldsymbol r|$，$\boldsymbol n=\boldsymbol r/r$。在两点间距远小于流动与加热条件显著变化的尺度时，按局部均匀、各向同性近似处理。取局部温度方程为

$$
\frac{\partial T}{\partial t}+\boldsymbol v\cdot\nabla T
=\chi\nabla^2T,\qquad \nabla\cdot\boldsymbol v=0,
$$

其中 $\chi$ 为分子热扩散率，此式对应局部无显式体热源的情形。引入

$$
b=\langle T_1T_2\rangle,\qquad
a_i=\langle v_{1i}T_1T_2\rangle.
$$

由均匀性，两点的单点温度二阶矩相同，所以 $B_{TT}=2\langle T^2\rangle-2b$。交换两点相当于令 $\boldsymbol r\mapsto-\boldsymbol r$。各向同性要求 $a_i$ 沿 $\boldsymbol n$，故 $\langle v_{2i}T_1T_2\rangle=-a_i$。

展开 $B_{iTT}$ 时，还会出现形如 $F_i=\langle v_{1i}T_2^2\rangle$ 的项。不可压缩性给出 $\partial_{1i}F_i=0$，均匀性给出 $\partial_{1i}=-\partial/\partial r_i$。再用各向同性写 $F_i=n_iF(r)$，便有 $\mathrm d(r^2F)/\mathrm dr=0$。关联在 $r=0$ 有限，故 $F_i=0$。单点项 $\langle v_iT^2\rangle$ 也因各向同性为零。因此

$$
B_{iTT}=-2\big\langle(v_{2i}-v_{1i})T_1T_2\big\rangle=4a_i.
$$

把两点的温度方程分别乘以另一点的温度，再相加取平均。利用不可压缩性把对流项写成散度，得到

$$
\begin{aligned}
\partial_t b
&=-\partial_{1i}\langle v_{1i}T_1T_2\rangle
  -\partial_{2i}\langle v_{2i}T_1T_2\rangle
  +\chi(\nabla_1^2+\nabla_2^2)b\\
&=2\frac{\partial a_i}{\partial r_i}+2\chi\nabla_{\boldsymbol r}^2 b .
\end{aligned}
$$

在均匀、无体热源的模型中，将单点温度方程乘以 $T$ 并取平均，对流和扩散散度的平均值均为零，因而定义

$$
\varphi=-\frac12\partial_t\langle T^2\rangle
=\chi\langle|\nabla T|^2\rangle.
$$

$\varphi$ 是温度方差一半的分子耗散率。将 $b=\langle T^2\rangle-B_{TT}/2$ 和 $a_i=B_{iTT}/4$ 代入两点方程，得

$$
\partial_t B_{TT}+\frac{\partial B_{iTT}}{\partial r_i}
=2\chi\nabla_{\boldsymbol r}^2B_{TT}-4\varphi.
$$

### 径向积分与尺度极限

定义纵向混合结构函数 $B_{rTT}=n_iB_{iTT}$。各向同性下 $B_{iTT}=n_iB_{rTT}$，且 $B_{TT}$ 仅依赖 $r$ 和 $t$，所以上式化为

$$
\frac{\partial}{\partial r}
\left[
r^2\left(B_{rTT}-2\chi\frac{\partial B_{TT}}{\partial r}\right)
\right]
=-r^2\left(4\varphi+\partial_t B_{TT}\right).
$$

在小尺度温度增量可视为准定常的范围内，忽略 $\partial_tB_{TT}$。两点重合时增量趋于零，方括号内的量在 $r=0$ 也趋于零。于是由 $0$ 积分到 $r$ 得到所求关系

$$
\boxed{B_{rTT}-2\chi\frac{\mathrm d B_{TT}}{\mathrm dr}
=-\frac43\varphi r.}
$$

若温度方差由大尺度加热维持，$\varphi$ 仍取局部耗散率 $\chi\langle|\nabla T|^2\rangle$。此时单点方差的时间导数还包含注入和输运。上式适用于这些大尺度过程在两点增量方程中的直接贡献可忽略的范围。

- 当 $r\gg\lambda_0$ 且仍处于惯性对流区时，$\lambda_0$ 表示温度扩散开始显著的尺度。此时分子扩散项可忽略，故

  $$
  B_{rTT}\simeq-\frac43\varphi r.
  $$

  在 (54.5) 所用的惯性对流相似条件下，$B_{TT}\propto r^{2/3}$。若以 $\varepsilon$ 表示单位质量的动能耗散率，则仅用 $\varphi,\varepsilon,r$ 构造温度平方量纲，得到 $\varphi\varepsilon^{-1/3}r^{2/3}$。所给英文材料中的 $r^{4/3}$ 与这个标度不符。

- 当 $r\ll\lambda_0$ 并进入速度和温度都光滑的范围时，温度增量和速度增量均为 $O(r)$。因此 $B_{TT}=O(r^2)$，而 $B_{rTT}=O(r^3)$，可在关系式中略去后者。由 $B_{TT}(0)=0$ 得

  $$
  \frac{\mathrm d B_{TT}}{\mathrm dr}\simeq\frac{2\varphi r}{3\chi},
  \qquad
  B_{TT}\simeq\frac{\varphi}{3\chi}r^2.
  $$

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. The calculations are similar to those in §34. Together with $B_{TT}$ and $B_{iTT}$ , we use the auxiliary functions

$$
b _ {T T} = \langle T _ {1} T _ {2} \rangle , \quad b _ {i T T} = \langle v _ {1 i} T _ {1} T _ {2} \rangle ,
$$

and to facilitate the calculations we regard the turbulence as completely homogeneous and isotropic. Then

$$
B _ {T T} = 2 \langle T ^ {2} \rangle - 2 b _ {T T}, B _ {i T T} = 4 b _ {i T T};\tag{1}
$$

the mean values $\langle v_{1i}T_1T_2\rangle = -\langle v_{2i}T_1T_2\rangle$ , and mean values of the type $\langle v_{1i}T_2^2\rangle$ are zero, because the fluid is incompressible—compare the derivation of (34.18). With the equations

$$
\partial T / \partial t + (\mathbf {v} \cdot \mathbf {g r a d}) T = \chi \triangle T, \quad \operatorname{div} \mathbf {v} = 0,
$$

we calculate the derivative

$$
\partial b _ {T T} / \partial t = - 2 \partial b _ {i T T} / \partial x _ {1 i} + 2 \chi \triangle_ {1} b _ {T T}.\tag{2}
$$

The isotropy and homogeneity also mean that

$$
b _ {i T T} = n _ {i} b _ {r T T},\tag{3}
$$

where $\mathbf{n}$ is a unit vector parallel to $\mathbf{r} = \mathbf{r}_2 - \mathbf{r}_1$ ; $b_{rTT}$ and $b_{TT}$ depend only on $r$ . Using (1) and (3), we can put (2) in the form

$$
\begin{array}{r l} - 2 \phi - \partial B _ {T T} / \partial t & = \frac {1}{2} \mathrm{div} (\mathbf {n} B _ {r T T}) - \chi \triangle B _ {T T} \\ & = \frac {1}{2 r ^ {2}} \frac {\partial}{\partial r} (r ^ {2} B _ {r T T}) - \frac {\chi}{r ^ {2}} \frac {\partial}{\partial r} \left(r ^ {2} \frac {\partial B _ {T T}}{\partial r}\right), \end{array}
$$

where $\phi = -\frac{1}{2}\partial\langle T^{2}\rangle/\partial t$ as in the text. Since the local turbulence may be regarded as steady, we neglect $\partial B_{TT}/\partial t$ . Integration of the resulting equation with respect to r gives the required relation, analogous to (34.21),

$$
B _ {r T T} - 2 \chi \mathrm{d} B _ {T T} / \mathrm{d} r = - \frac {4}{3} r \phi .\tag{4}
$$

When $r \gg \lambda_0$ , the term in $\chi$ is small, since from (54.5) $B_{TT} \propto r^{\frac{4}{3}}$ . Then, from (4),

$$
B _ {r T T} \cong - \frac {4}{3} r \phi .
$$

At distances $r \ll \lambda_0$ , we have $B_{TT} \propto r^2$ , and $B_{rTT}$ may be neglected; in this case,

$$
B _ {T T} \cong \frac {1}{3} r ^ {2} \phi / \chi .
$$

---

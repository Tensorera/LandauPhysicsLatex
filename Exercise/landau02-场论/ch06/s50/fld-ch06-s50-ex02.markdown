## 题面

> [中文第 2 卷 · §50 · 第 2 题 · 原书 PDF 第 152 页 · TeX](../../../../ConvertedLatex%28CN%29/02The%20Classical%20Theory%20of%20Fields/chapters/ch06-ex-s50-problems.tex) / [英文第 2 卷 · §50 · 第 2 题 · 原书 PDF 第 135 页 · TeX](../../../../ConvertedLatex%28EN%29/02The%20Classical%20Theory%20of%20Fields/chapters/ch06-ex-s50-problems.tex)

将任意的部分偏振波表示为两个互不相干的椭圆偏振波的叠加。

## 解答

### 解题思路

互不相干的波叠加时，两个波的复振幅之间的交叉相关为零，因此偏振矩阵直接相加。对原波的偏振矩阵作特征分解，每个特征矢量就给出一个完全偏振的分量，其特征值决定该分量的强度。

### 构造两个互不相干的偏振分量

设 $\boldsymbol E_0$ 为原波的横向复振幅，$J=\operatorname{tr}\overline{\boldsymbol E_0\boldsymbol E_0^\dagger}>0$ 为总强度，归一化偏振矩阵为 $\rho=\overline{\boldsymbol E_0\boldsymbol E_0^\dagger}/J$。取单位特征矢量 $\boldsymbol n_j$，使 $\rho\boldsymbol n_j=\lambda_j\boldsymbol n_j$。由于 $\rho$ 是厄米矩阵，

$$
\lambda_j=\boldsymbol n_j^\dagger\rho\boldsymbol n_j
=\frac{1}{J}\overline{|\boldsymbol n_j^\dagger\boldsymbol E_0|^2}\ge 0.
$$

特征值可以为零，例如完全偏振时只有一个非零特征值。由厄米性，

$$
(\lambda_1-\lambda_2)\boldsymbol n_2^\dagger\boldsymbol n_1=0.
$$

特征值不同时，两个特征矢量自然正交。特征值相同时，$\rho=I/2$，可任取一组正交归一的复基底。于是

$$
\rho=\lambda_1\boldsymbol n_1\boldsymbol n_1^\dagger+
      \lambda_2\boldsymbol n_2\boldsymbol n_2^\dagger,\qquad
\lambda_1+\lambda_2=1.
$$

两个波可取复振幅 $\sqrt{J\lambda_1}\,\boldsymbol n_1 e^{\mathrm i\chi_1}$ 和 $\sqrt{J\lambda_2}\,\boldsymbol n_2 e^{\mathrm i\chi_2}$，其中随机相位满足 $\overline{e^{\mathrm i(\chi_1-\chi_2)}}=0$，例如各自独立且均匀分布。展开叠加波的偏振矩阵，两个交叉项的平均都为零，留下的两项恰好是 $J\rho$。因此两个波的强度为 $J\lambda_1$ 和 $J\lambda_2$。若用前题的偏振度 $P$ 表示，它们分别为 $J(1+P)/2$ 和 $J(1-P)/2$。

### 两个偏振椭圆的几何关系

给 $\boldsymbol n_1$ 乘一个整体相位，使不带共轭的平方 $\boldsymbol n_1\cdot\boldsymbol n_1$ 为实数。写成实部与虚部之和后，这个平方的虚部等于实部与虚部内积的两倍，故二者正交，可将它们选作椭圆的主轴方向。在这个实坐标基底中，可以写成

$$
\boldsymbol n_1=(b_1,\mathrm i b_2),\qquad
b_1>0,\qquad b_1^2+b_2^2=1,\qquad b_1\ge |b_2|,
$$

其中 $b_2$ 是带符号的实数，用来保留转向。与 $\boldsymbol n_1$ 正交的单位复矢量可取

$$
\boldsymbol n_2=(\mathrm i b_2,b_1),
\qquad
\boldsymbol n_1^\dagger\boldsymbol n_2
=b_1(\mathrm i b_2)-\mathrm i b_2 b_1=0.
$$

第一束波沿两坐标轴的半轴长度为 $\sqrt{J\lambda_1}(b_1,|b_2|)$，第二束波则为 $\sqrt{J\lambda_2}(|b_2|,b_1)$。两分量强度均非零时，两个椭圆有相同的轴比，长轴互相垂直。它们的实部与虚部的叉积方向相反，所以非退化椭圆的电场转向也相反。圆偏振时轴向任意，两个波具有相反的圆偏振方向。$b_2=0$ 时，两个椭圆退化为方向正交的线偏振。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

Solution: For the hermitian tensor $\rho_{\alpha\beta}$ the “principal axes” are determined by two unit complex vectors $\mathbf{n}\left(\mathbf{n}\cdot\mathbf{n}^{*}=1\right)$ , satisfying the equations

$$
\rho_ {\alpha \beta} n _ {\beta} = \lambda n _ {\alpha}.\tag{1}
$$

The principal values $\lambda_{1}$ and $\lambda_{2}$ are the roots of the equation

$$
\left| \rho_ {\alpha \beta} - \lambda \delta_ {\alpha \beta} \right| = 0.
$$

Multiplying (1) on both sides by $n_{\alpha}^{*}$ , we have:

$$
\lambda = \rho_ {\alpha \beta} n _ {\alpha} ^ {*} n _ {\beta} = \frac {1}{J} \overline {{| E _ {0 \alpha} n _ {\alpha} ^ {*} | ^ {2}}},
$$

from which we see that $\lambda_1, \lambda_2$ are real and positive. Multiplying the equations

$$
\rho_ {\alpha \beta} n _ {\beta} ^ {(1)} = \lambda_ {1} n _ {\alpha} ^ {(1)}, \quad \rho_ {\alpha \beta} ^ {*} n _ {\beta} ^ {(2) *} = \lambda_ {2} n _ {\alpha} ^ {(2) *}
$$

for the first by $n^{(2)*}$ and for the second by $n_a^{(1)}$ , taking the difference of the results and using the hermiticity of $\rho_{\alpha \beta}$ , we get:

$$
(\lambda_ {1} - \lambda_ {2}) n _ {a} ^ {(1)} n _ {a} ^ {(2) *} = 0.
$$

It then follows that $\mathbf{n}^{(1)}\cdot \mathbf{n}^{(2)*} = 0$ , i.e. the unit vectors $\mathbf{n}^{(1)}$ and $\mathbf{n}^{(2)}$ are mutually orthogonal.

The expansion of the wave is provided by the formula

$$
\rho_ {\alpha \beta} = \lambda_ {1} n _ {\alpha} ^ {(1)} n _ {\beta} ^ {(1) *} + \lambda_ {2} n _ {\alpha} ^ {(2)} n _ {\beta} ^ {(2) *}.
$$

One can always choose the complex amplitude so that, of the two mutually perpendicular components, one is real and the other imaginary (compare § 48). Setting

$$
n _ {1} ^ {(1)} = b _ {1}, \quad n _ {2} ^ {(1)} = i b _ {2}
$$

(where now $b_{1}$ and $b_{2}$ are understood to be normalized by the condition $b_{1}^{2} + b_{2}^{2} = 1$ ), we get from the equation $\mathbf{n}^{(1)} \cdot \mathbf{n}^{(2)*} = 0$ :

$$
n _ {1} ^ {(2)} = i b _ {2}, \quad n _ {2} ^ {(2)} = b _ {1}.
$$

We then see that the ellipses of the two elliptically polarized vibrations are similar (have equal axis ratio), and one of them is turned through $90^{\circ}$ relative to the other.

[Source: The Classical Theory of Fields, §50, Problem 2, English PDF pp. 135–136.]

---

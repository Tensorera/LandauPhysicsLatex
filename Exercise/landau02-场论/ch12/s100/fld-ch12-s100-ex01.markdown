## 题面

> [中文第 2 卷 · §100 · 第 1 题 · 原书 PDF 第 351 页 · TeX](../../../../ConvertedLatex%28CN%29/02The%20Classical%20Theory%20of%20Fields/chapters/ch12-ex-s100-problems.tex)

求史瓦西度规（100.14）的曲率张量不变量。取度规号差为 $(+---)$，线元为

$$
\mathrm ds^2=f(r)c^2\mathrm dt^2-f(r)^{-1}\mathrm dr^2
-r^2\left(\mathrm d\theta^2+\sin^2\theta\,\mathrm d\varphi^2\right),
\qquad
f(r)=1-\frac{r_{\mathrm g}}r,
$$

其中 $r_{\mathrm g}$ 为引力半径。

## 解答

### 解题思路

先从度规求出几组独立的曲率分量，再换到正交归一标架做缩并，这样各分量里的 $f(r)$ 和角坐标因子会消去。真空中里奇张量为零，可用曲率在三个时间—空间方向上的本征值求题中的两个不变量。

### 曲率分量

取 $x^0=ct$，其余坐标依次为 $r,\theta,\varphi$，采用曲率号约定

$$
R^i{}_{jkl}=\partial_k\Gamma^i_{jl}-\partial_l\Gamma^i_{jk}
+\Gamma^i_{ak}\Gamma^a_{jl}-\Gamma^i_{al}\Gamma^a_{jk}.
$$

由度规求得

$$
\Gamma^0_{01}=\frac{f'}{2f},
\quad
\Gamma^1_{00}=\frac{ff'}2,
\quad
\Gamma^1_{11}=-\frac{f'}{2f},
\quad
\Gamma^1_{22}=-rf,
\quad
\Gamma^1_{33}=-rf\sin^2\theta,
\quad
\Gamma^2_{12}=\Gamma^3_{13}=\frac1r,
$$

其中 $f'=\mathrm df/\mathrm dr$。球面方向另有 $\Gamma^2_{33}=-\sin\theta\cos\theta$ 和 $\Gamma^3_{23}=\cot\theta$。例如

$$
R^0{}_{101}=-\left(\frac{f'}{2f}\right)'
-2\left(\frac{f'}{2f}\right)^2=-\frac{f''}{2f},
\qquad
R^0{}_{202}=\Gamma^0_{10}\Gamma^1_{22}=-\frac{rf'}2.
$$

径向与角向的分量由 $R^1{}_{212}=\partial_r(-rf)+\Gamma^1_{11}\Gamma^1_{22}-\Gamma^1_{22}\Gamma^2_{21}=-rf'/2$ 得到。纯角向的分量由 $R^2{}_{323}=(1-f)\sin^2\theta$ 得到，其中球面联络贡献 $\sin^2\theta$，径向联络贡献 $-f\sin^2\theta$。降下首指标后，独立非零分量为

$$
\begin{aligned}
R_{0101}&=-\frac{f''}2=\frac{r_{\mathrm g}}{r^3},\\
R_{0202}&=\frac{R_{0303}}{\sin^2\theta}
=-\frac{rff'}2=-\frac{r_{\mathrm g}(r-r_{\mathrm g})}{2r^2},\\
R_{1212}&=\frac{R_{1313}}{\sin^2\theta}
=\frac{rf'}{2f}=\frac{r_{\mathrm g}}{2(r-r_{\mathrm g})},\\
R_{2323}&=-r^2(1-f)\sin^2\theta=-r_{\mathrm g}r\sin^2\theta.
\end{aligned}
$$

中文材料最后一个分量漏了一个 $r$，它来自降指标所乘的 $g_{22}=-r^2$。

### 曲率不变量与彼得罗夫类型

在 $r>r_{\mathrm g}$ 的静态正交归一标架中，四个余标架分别为 $\sqrt f\,\mathrm dx^0$、$\mathrm dr/\sqrt f$、$r\,\mathrm d\theta$、$r\sin\theta\,\mathrm d\varphi$。令 $q=r_{\mathrm g}/(2r^3)$，变换后有

$$
R_{\hat0\hat1\hat0\hat1}=2q,\qquad
R_{\hat0\hat2\hat0\hat2}=R_{\hat0\hat3\hat0\hat3}=-q,\qquad
R_{\hat1\hat2\hat1\hat2}=R_{\hat1\hat3\hat1\hat3}=q,\qquad
R_{\hat2\hat3\hat2\hat3}=-2q.
$$

这些分量缩并得 $R_{ij}=0$，所以此处外尔张量就是黎曼张量。外尔张量的电部为 $E_{\hat a\hat b}=R_{\hat0\hat a\hat0\hat b}=\operatorname{diag}(2q,-q,-q)$，磁部为零，因为 $R_{\hat0\hat a\hat b\hat c}=0$。按本题所用的归一化，两个不变量为

$$
\boxed{
I_1=\frac16\operatorname{tr}(E^2)=q^2
=\left(\frac{r_{\mathrm g}}{2r^3}\right)^2,
\qquad
I_2=-\frac16\operatorname{tr}(E^3)=-q^3
=-\left(\frac{r_{\mathrm g}}{2r^3}\right)^3.
}
$$

相应的对偶赝标量为零，例如 ${}^{\star}R_{iklm}R^{iklm}=0$。通常的二次曲率缩并为

$$
R_{iklm}R^{iklm}=48q^2=\frac{12r_{\mathrm g}^2}{r^6}.
$$

当 $r_{\mathrm g}\ne0$ 时，外尔张量的自对偶算符可对角化，并有二重本征值 $-q$ 和单本征值 $2q$，故为彼得罗夫 D 型。这些曲率标量在 $r=r_{\mathrm g}$ 有有限极限，在 $r=0$ 发散。坐标分量 $R_{1212}$ 在引力半径处的发散来自史瓦西坐标。

## 原始解答

> 本题按中文版收录，以下为中文原解的扫描识别文本。 公式和符号可对照上方原页链接核查。

解：用（92.1）式和来自（100.3）的 $\Gamma_{kl}^{i}$ （或用 §92 习题 2 获得的公式）进行计算，得到曲率张量非零分量的下列值：

$$
R _ {0 1 0 1} = \frac {r _ {\mathrm{g}}}{r ^ {3}}, \quad R _ {0 2 0 2} = \frac {R _ {0 3 0 3}}{\sin^ {2} \theta} = - \frac {r _ {\mathrm{g}} (r - r _ {\mathrm{g}})}{2 r ^ {2}},
$$

$$
R _ {1 2 1 2} = \frac {R _ {1 3 1 3}}{\sin^ {2} \theta} = \frac {r _ {\mathrm{g}}}{2 (r - r _ {\mathrm{g}})}, R _ {2 3 2 3} = - r _ {\mathrm{g}} \sin^ {2} \theta .
$$

对于（92.20）的不变量 $I_{1}$ 和 $I_{2}$ ，我们得到：

$$
I _ {1} = \left(\frac {r _ {\mathrm{g}}}{2 r ^ {3}}\right) ^ {2}, \quad I _ {2} = - \left(\frac {r _ {\mathrm{g}}}{2 r ^ {3}}\right) ^ {3}
$$

（包含对偶张量 $\stackrel{*}{R}_{iklm}$ 的乘积恒等于零）。该曲率张量属于彼得罗夫分类的 D 型（有实不变量 $\lambda^{(1)} = \lambda^{(2)} = -r_{\mathrm{g}} / 2r^{3}$ ）。我们注意到，该曲率不变量仅在 r = 0，而不是在 $r = r_{g}$ 有奇异性。

---

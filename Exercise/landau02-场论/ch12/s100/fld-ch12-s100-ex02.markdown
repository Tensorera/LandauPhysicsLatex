## 题面

> [中文第 2 卷 · §100 · 第 2 题 · 原书 PDF 第 351 页 · TeX](../../../../ConvertedLatex%28CN%29/02The%20Classical%20Theory%20of%20Fields/chapters/ch12-ex-s100-problems.tex) / [英文第 2 卷 · §97 · 第 1 题 · 原书 PDF 第 298 页 · TeX](../../../../ConvertedLatex%28EN%29/02The%20Classical%20Theory%20of%20Fields/chapters/ch11-ex-s97-problems.tex)

求史瓦西度规（100.14）的空间曲率。所考察的是正质量中心天体的静态真空外区 $r>r_{\mathrm g}$，空间距离元为

$$
\mathrm dl^2=\frac{\mathrm dr^2}{1-r_{\mathrm g}/r}
+r^2\left(\mathrm d\theta^2+\sin^2\theta\,\mathrm d\varphi^2\right).
$$

## 解答

### 解题思路

把径向坐标换成径向固有距离，空间度规就由一个函数 $r(\ell)$ 描述，即固有距离为 $\ell$ 处的球面面积半径。比较径向截面与纯角向截面的曲率，再将截面曲率相加，就能得到空间里奇张量。

### 径向与角向截面曲率

定义 $\mathrm d\ell=\mathrm dr/\sqrt{1-r_{\mathrm g}/r}$，令 $s_{AB}$ 为单位球面的度规，$A,B$ 取 $\theta,\varphi$。于是

$$
\mathrm dl^2=\mathrm d\ell^2+r(\ell)^2s_{AB}\,\mathrm dx^A\mathrm dx^B,
\qquad
r_\ell=\sqrt{1-\frac{r_{\mathrm g}}{r}},
\qquad
r_{\ell\ell}=\frac{r_{\mathrm g}}{2r^2}.
$$

这个度规的径向—角向联络为 $\Gamma^\ell_{AB}=-r r_\ell s_{AB}$ 和 $\Gamma^A_{\ell B}=(r_\ell/r)\delta^A_B$，纯角向联络就是单位球面的联络。代入曲率定义，径向—角向分量中的 $r_\ell^2$ 项相消，得到

$$
P_{\ell A\ell B}=-r r_{\ell\ell}s_{AB}.
$$

纯角向分量由单位球面的曲率项和径向联络项组成，得到

$$
P_{ABCD}=r^2(1-r_\ell^2)(s_{AC}s_{BD}-s_{AD}s_{BC}).
$$

分别除以相应截面的度规面积因子，得到两个径向截面和一个纯角向截面的曲率

$$
\boxed{
K_{r\theta}=K_{r\varphi}=-\frac{r_{\ell\ell}}r
=-\frac{r_{\mathrm g}}{2r^3},
\qquad
K_{\theta\varphi}=\frac{1-r_\ell^2}{r^2}
=\frac{r_{\mathrm g}}{r^3}.
}
$$

这里 $K_{\theta\varphi}$ 是三维空间在垂直于径向的切平面上的截面曲率。半径固定的二维球面本身的内禀高斯曲率为 $1/r^2$。

### 空间里奇曲率与测地三角形

在正交归一方向上，里奇张量的对角元等于包含该方向的两个截面曲率之和。于是空间混合里奇张量及其迹为

$$
\boxed{
P^r{}_r=-\frac{r_{\mathrm g}}{r^3},\qquad
P^\theta{}_\theta=P^\varphi{}_\varphi=\frac{r_{\mathrm g}}{2r^3},
\qquad P=P^\alpha{}_\alpha=0.
}
$$

非对角元为零。若用原坐标表示空间黎曼张量，其独立非零分量为

$$
\begin{aligned}
P_{r\theta r\theta}&=-\frac{r_{\mathrm g}}{2r^3}\gamma_{rr}\gamma_{\theta\theta},\\
P_{r\varphi r\varphi}&=-\frac{r_{\mathrm g}}{2r^3}\gamma_{rr}\gamma_{\varphi\varphi},\\
P_{\theta\varphi\theta\varphi}&=\frac{r_{\mathrm g}}{r^3}\gamma_{\theta\theta}\gamma_{\varphi\varphi},
\end{aligned}
$$

其中 $\gamma_{\alpha\beta}$ 是题给空间度规。

包含径向的对称二维截面，例如 $\theta=\pi/2$，是反射对称面的固定点集，因而是全测地的。其高斯曲率等于 $K_{r\varphi}<0$。在此截面内，若测地三角形围成一个完全位于外区的圆盘，高斯–博内公式给出角和减去 $\pi$ 等于曲率的面积积分，故角和小于 $\pi$。对于垂直于径向的切平面，若取在该点第二基本形式为零的局部二维截面，其高斯曲率在该点等于正的 $K_{\theta\varphi}$，在该点附近所作的足够小的测地三角形角和大于 $\pi$。

若径向截面上的三角形环绕中心方向，且其三条测地边都位于同一外区，则可把它与 $\ell=0$ 的极限圆 $r=r_{\mathrm g}$ 之间的区域看作环带，这里取 $\ell=0$ 为外区的径向固有距离下端。极限圆满足 $r_\ell=0$，在光滑补全的截面上是测地线。设三角形的内角和为 $S$，环带为 $\mathcal A$，则高斯–博内公式给出 $S=3\pi+\int_{\mathcal A}K\,\mathrm dA$。整个外侧截面的曲率积分为

$$
\int_{\rm 外侧}K\,\mathrm dA
=-2\pi\int_0^\infty r_{\ell\ell}\,\mathrm d\ell
=-2\pi.
$$

因为 $K<0$，有限环带上的积分大于 $-2\pi$，所以这种三角形的角和大于 $\pi$。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

Solution: The components of the spatial curvature tensor $P_{\alpha\beta\gamma\delta}$ can be expressed in terms of the components of the tensor $P_{\alpha\beta}$ (and the tensor $\gamma_{\alpha\beta}$ ) so that we need only calculate $P_{\alpha\beta}$ (see problem 1 in § 92). The tensor $P_{\alpha\beta}$ is expressed in terms of $\gamma_{\alpha\beta}$ just as $R_{ik}$ is expressed in terms of $g_{ik}$ . Using the values of $\gamma_{\alpha\beta}$ from (97.15), we find from the calculations:

$$
P _ {\theta} ^ {\theta} = P _ {\phi} ^ {\phi} = \frac {r _ {g}}{2 r ^ {3}}, \quad P _ {r} ^ {r} = - \frac {r _ {g}}{r ^ {3}},
$$

and $P_{\alpha}^{\beta} = 0$ for $a \neq \beta$ . We note that $P_{\theta}^{\theta}, P_{\phi}^{\phi} > 0, P_r^r < 0$ , while $P \equiv P_{\alpha}^{\alpha} = 0$ .

From the formula given in problem 1 of § 92, we find:

$$
\begin{array}{l} P _ {r \theta r \theta} = (P _ {r} ^ {r} + P _ {\theta} ^ {\theta}) \gamma_ {r r} \gamma_ {\theta \theta} = - P _ {\phi} ^ {\phi} \gamma_ {r r} \gamma_ {\theta \theta}, \\ P _ {r \phi r \phi} = - P _ {\theta} ^ {\theta} \gamma_ {r r} \gamma_ {\phi \phi}, \\ P _ {\theta \phi \theta \phi} = - P _ {r} ^ {r} \gamma_ {\theta \theta} \gamma_ {\phi \phi}. \end{array}
$$

It then follows (see the footnote on p. 263) that for a “plane” perpendicular to the radius, the Gaussian curvature is

$$
K = \frac {P _ {\theta \phi \theta \phi}}{\gamma_ {\theta \theta} \gamma_ {\phi \phi}} = - P _ {r} ^ {r} > 0,
$$

(which means that, in a small triangle drawn on the “plane” in the neighborhood of its intersection with the radius perpendicular to it, the sum of the angles of the triangle is greater than $\pi$ ). As to the “planes” which pass through the centre, their Gaussian curvature K<0; this means that the sum of the angles of a small triangle in such a “plane” is less than $\pi$ (however this does not refer to the triangles embracing the centre—the sum of the angles in such a triangle is greater than $\pi$ ).

[Source: The Classical Theory of Fields, §97, Problem 1, English PDF p. 298.]

---

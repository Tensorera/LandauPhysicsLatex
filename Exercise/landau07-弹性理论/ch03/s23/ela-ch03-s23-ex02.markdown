## 题面

> [中文第 7 卷 · §23 · 第 2 题 · 原书 PDF 第 122 页 · TeX](../../../../ConvertedLatex%28CN%29/07Theory%20of%20Elasticity/chapters/ch03-ex-s23-problems.tex) / [英文第 7 卷 · §23 · 第 1 题 · 原书 PDF 第 118 页 · TeX](../../../../ConvertedLatex%28EN%29/07Theory%20of%20Elasticity/chapters/ch03-ex-s23-problems.tex)

确定六方晶系晶体中弹性波的频率与波矢之间的关系。

## 解答

### 解题思路

取 $z$ 轴沿六次对称轴，再选取 $x$ 轴使波矢位于 $xz$ 平面。这样沿 $y$ 的剪切偏振与其他偏振解耦，余下两个频率由 $xz$ 平面内的二维本征方程求出。

### 弹性模量与本征矩阵

沿用中文版记号，五个独立模量为 $a,b,c,d,f$，相应的弹性张量分量为

$$
\begin{aligned}
\lambda_{xxxx}=\lambda_{yyyy}&=a,
&\lambda_{xyxy}&=b,
&\lambda_{xxyy}&=a-2b,\\
\lambda_{xxzz}=\lambda_{yyzz}&=c,
&\lambda_{xzxz}=\lambda_{yzyz}&=d,
&\lambda_{zzzz}&=f .
\end{aligned}
$$

英文用 $a_{\rm EN}+b_{\rm EN}$ 表示这里的 $a$，并用 $b_{\rm EN}$ 表示这里的 $b$，所以两套记号给出相同的 $\lambda_{xxyy}$。

六方晶体的线弹性张量在基面内具有旋转不变性，因此可以把 $x$ 轴选在波矢的基面投影方向。设 $\theta$ 是波矢与 $z$ 轴的夹角，记 $s=\sin\theta$、$p=\cos\theta$、$k=|\boldsymbol k|$，则 $\boldsymbol k=k(s,0,p)$。设 $\rho$ 为质量密度，$\boldsymbol U$ 为平面波的位移振幅。将 $\boldsymbol k$ 代入 $\rho\omega^2U_i=\lambda_{ij\ell m}k_j k_\ell U_m$，得到

$$
\frac{\rho\omega^2}{k^2}\boldsymbol U=
\begin{pmatrix}
as^2+dp^2 & 0 & (c+d)sp\\
0 & bs^2+dp^2 & 0\\
(c+d)sp & 0 & ds^2+fp^2
\end{pmatrix}
\boldsymbol U .
$$

### 三个色散分支

沿 $y$ 偏振的波是纯横波，由矩阵的中间一行得

$$
\rho\omega_1^2=k^2(b\sin^2\theta+d\cos^2\theta).
$$

对于另外两支，取 $q=\rho\omega^2/k^2$，由 $xz$ 子矩阵得到

$$
(as^2+dp^2-q)(ds^2+fp^2-q)-(c+d)^2s^2p^2=0.
$$

两个对角元之和为 $as^2+fp^2+d$，差为 $(a-d)s^2+(d-f)p^2$，因此

$$
\begin{aligned}
\rho\omega_\pm^2=\frac{k^2}{2}\Bigl\{&
a\sin^2\theta+f\cos^2\theta+d\\
&\pm\sqrt{
\bigl[(a-d)\sin^2\theta+(d-f)\cos^2\theta\bigr]^2
+4(c+d)^2\sin^2\theta\cos^2\theta}
\Bigr\}.
\end{aligned}
$$

这两支的偏振都在 $xz$ 平面内，一般斜向传播时可同时含有平行和垂直于波矢的分量。沿六次轴传播时，$\theta=0$，矩阵化为对角矩阵，沿 $x,y$ 偏振的两个横波满足 $\rho\omega_{\mathrm T}^2=dk^2$，沿 $z$ 偏振的纵波满足 $\rho\omega_{\mathrm L}^2=fk^2$。纵波在 $\omega_\pm$ 中对应哪一个符号，由 $f$ 与 $d$ 的大小决定。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. The non-zero components of the tensor $\lambda_{iklm}$ in the co-ordinates $x, y, z$ are related to those in the co-ordinates $\xi, \eta, z$ (see §10) by

$$
\lambda_ {x x x x} = \lambda_ {y y y y} = a + b, \quad \lambda_ {x x y y} = a - b, \quad \lambda_ {x y x y} = b,
$$

$$
\lambda_ {x x z z} = \lambda_ {y y z z} = c, \quad \lambda_ {x z x z} = \lambda_ {y z y z} = d, \quad \lambda_ {z z z z} = f,
$$

where we have put

$$
\lambda_ {\xi \eta \xi \eta} = 4 a, \quad \lambda_ {\xi \xi \eta \eta} = 8 b, \quad \lambda_ {\xi \eta z z} = 2 c, \quad \lambda_ {\xi z \eta z} = 2 d.
$$

The z-axis is along the sixth-order axis of symmetry; the directions of the x and y axes are arbitrary. We take the xz-plane such that it contains the wave vector k. Then $k_{x} = k \sin \theta$ , $k_{y} = 0$ , $k_{z} = k \cos \theta$ , where $\theta$ is the angle between k and the z-axis. Forming the equation (23.3) and solving it, we obtain three different dependences of $\omega$ on k:

$$
\omega_ {1} ^ {2} = k ^ {2} (b \sin^ {2} \theta + d \cos^ {2} \theta) / \rho ,
$$

$$
\omega_ {2, 3 ^ {2}} = \frac {k ^ {2}}{2 \rho} \{(a + b) \sin^ {2} \theta + f \cos^ {2} \theta + d \pm \sqrt {\left([ (a + b - d) \sin^ {2} \theta + (d - f) \cos^ {2} \theta ] ^ {2} + \right.}
$$

$$
+ 4 (c + d) ^ {2} \sin^ {2} \theta \cos^ {2} \theta) \}.
$$

---

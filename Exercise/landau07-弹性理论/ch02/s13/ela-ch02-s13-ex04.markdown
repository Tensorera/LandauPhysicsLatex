## 题面

> [中文第 7 卷 · §13 · 第 4 题 · 原书 PDF 第 69 页 · TeX](../../../../ConvertedLatex%28CN%29/07Theory%20of%20Elasticity/chapters/ch02-ex-s13-problems.tex) / [英文第 7 卷 · §13 · 第 4 题 · 原书 PDF 第 66 页 · TeX](../../../../ConvertedLatex%28EN%29/07Theory%20of%20Elasticity/chapters/ch02-ex-s13-problems.tex)

半径为 $R$、厚度为 $h$ 的薄圆盘，在同一直径的两端各受一个沿直径指向圆心的力。两力大小均为 $Fh$，其中 $F$ 是单位厚度上的力。求圆盘的形变（图 8）。

![原书图 8](<../../../../ConvertedLatex(CN)/07Theory of Elasticity/images/p0069-1186.jpg>)

## 解答

### 解题思路

分别把直径两端视为半无限板的加载点，将两个纯径向应力场延伸到圆盘内部。圆周上一点到这两个端点的连线互相垂直，这使两组应力在圆周上的和成为均匀压应力，可用一个均匀拉应力场将其抵消。

### 构造满足自由圆周条件的应力场

设圆心为 $O$，受力端点为 $A,B$。对圆盘内一点 $P$，令 $r_1=|AP|$、$r_2=|BP|$，从 $A$ 指向 $B$ 和从 $B$ 指向 $A$ 的方向分别作为 $\varphi_1,\varphi_2$ 的零方向，$\mathbf e_{r_i}$ 是从相应端点指向 $P$ 的单位矢量。由半无限板的集中力解，两个应力张量为

$$
\boldsymbol\sigma^{(i)}
=-\frac{2F}{\pi r_i}\cos\varphi_i\,
\mathbf e_{r_i}\otimes\mathbf e_{r_i},
\qquad i=1,2.
$$

这里 $\otimes$ 表示张量积。第二个场只使用以 $B$ 为极点的坐标 $(r_2,\varphi_2)$，给定英文材料中出现的下标 $3$ 属于指标错置。

当 $P$ 位于圆周且异于 $A,B$ 时，因 $AB$ 是直径，$\angle APB=\pi/2$，并有

$$
r_1=2R\cos\varphi_1,\qquad r_2=2R\cos\varphi_2.
$$

因此两个径向应力都等于 $-F/(\pi R)$。又因 $\mathbf e_{r_1}$ 和 $\mathbf e_{r_2}$ 在圆周上构成一组正交单位基，其张量积之和为平面单位张量 $\mathbf I$，故圆周上的叠加应力为 $-F\mathbf I/(\pi R)$。加上均匀等双轴拉应力 $F\mathbf I/(\pi R)$，得圆盘内的总应力

$$
\boldsymbol\sigma
=\frac{F}{\pi R}\mathbf I
-\frac{2F}{\pi}\sum_{i=1}^{2}
\frac{\cos\varphi_i}{r_i}\,
\mathbf e_{r_i}\otimes\mathbf e_{r_i}.
$$

该张量在两加载点之外的圆周上为零，因而满足自由边界条件。在任一加载点附近，只有以该点为极点的应力项按 $1/r_i$ 发散。圆盘边缘在该点局部趋于直线，小圆弧上的应力合力趋于半无限板的结果，恰好平衡当地的集中力。

### 求应变和位移

设 $E$ 为杨氏模量，$\nu$ 为泊松比。平面应力下，应变张量由总应力直接给出，其中 $\operatorname{tr}$ 表示平面内的迹，

$$
\boldsymbol\varepsilon
=\frac{1+\nu}{E}\boldsymbol\sigma
-\frac{\nu}{E}\operatorname{tr}(\boldsymbol\sigma)\mathbf I.
$$

均匀拉应力单独产生各向相同的线应变 $(1-\nu)F/(\pi ER)$，因此以圆心为参考点时，其位移为 $(1-\nu)F\,\overrightarrow{OP}/(\pi ER)$。其余两个应力场的位移可分别在各自的极坐标系中积分。取 $k=2F/(\pi E)$ 和参考长度 $a=R$，半无限板的位移积分给出

$$
\begin{aligned}
U_r(r,\varphi)
&=-k\cos\varphi\ln\frac r R
-\frac{(1-\nu)k}{2}\varphi\sin\varphi,\\
U_\varphi(r,\varphi)
&=k\sin\varphi\ln\frac r R+\nu k\sin\varphi
+\frac{(1-\nu)k}{2}\bigl(\sin\varphi-\varphi\cos\varphi\bigr).
\end{aligned}
$$

将这两个局部位移转成同一平面内的矢量再相加，得到一组圆盘位移，其中 $\mathbf e_{\varphi_i}$ 各自沿局部极角的增大方向，

$$
\mathbf u(P)=
\sum_{i=1}^{2}\left[
U_r(r_i,\varphi_i)\mathbf e_{r_i}
+U_\varphi(r_i,\varphi_i)\mathbf e_{\varphi_i}
\right]
+\frac{(1-\nu)F}{\pi ER}\overrightarrow{OP}.
$$

这组位移在圆心为零，并采用了与两条对称轴相容的无整体转动约定。理想点载荷使位移在 $A,B$ 处呈对数奇异性，因而不能直接用端点位移定义有限的直径缩短量。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. The solution is obtained by superposing three internal stress distributions.

Two of these are

$$
\sigma^ {(1)} _ {r _ {1} r _ {1}} = - (2 F / \pi r _ {1}) \cos \phi_ {1}, \quad \sigma^ {(1)} _ {r _ {1} \phi_ {1}} = \sigma^ {(1)} _ {\phi_ {1} \phi_ {1}} = 0,
$$

$$
\sigma^ {(2)} r _ {2} r _ {3} = - (2 F / \pi r _ {2}) \cos \phi_ {2}, \quad \sigma^ {(2)} r _ {3} \phi_ {3} = \sigma^ {(2)} \phi_ {3} \phi_ {3} = 0,
$$

where $r_1, \phi_1$ and $r_2, \phi_2$ are the polar co-ordinates of an arbitrary point $P$ with origins at $A$ and $B$ respectively. These are the stresses due to a normal force $F$ applied to a point on the edge of a half-plane; see Problem 2. The third distribution, $\sigma^{(3)}_{ik} = (F / \pi R)\delta_{ik}$ , is a uniform extension of definite intensity. For, if the point $P$ is on the edge of the disc, we have $r_1 = 2R\cos \phi_1$ , $r_2 = 2R\cos \phi_2$ , so that $\sigma^{(1)}_{r_1r_1} = \sigma^{(3)}_{r_2r_2} = -F / \pi R$ . Since the directions of $r_1$ and $r_2$ at this point are perpendicular, we see that the first two stress distributions give a uniform compression on the edge of the disc. These forces can be just balanced by the uniform tension given by the third system, so that the edge of the disc is free from stress, as it should be.

![FIG. 8](../../../../ConvertedLatex%28EN%29/07Theory%20of%20Elasticity/images/p0067-1103.jpg)

---

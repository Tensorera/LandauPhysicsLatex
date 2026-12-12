## 题面

> [中文第 6 卷 · §10 · 第 6 题 · 原书 PDF 第 41 页 · TeX](../../../../ConvertedLatex%28CN%29/06Fluid%20Mechanics/chapters/ch01-ex-s10-problems.tex) / [英文第 6 卷 · §10 · 第 6 题 · 原书 PDF 第 35 页 · TeX](../../../../ConvertedLatex%28EN%29/06Fluid%20Mechanics/chapters/ch01-ex-s10-problems.tex)

两个平面相交形成一个棱角。求不可压缩流体在棱角顶点附近的势流。图 3 对应流体绕过凸角的情形，图 4 对应流体在角形区域内部流动的情形。

提示：离顶点的距离 $r$ 很小，取速度势展开中 $r$ 的最低正次幂。若把边界面视为无限延伸，局部条件不能确定解的系数；对于有限物体，系数由整体绕流条件决定。

## 解答

### 解题思路

两条固壁都沿径向伸展，因此不穿透条件要求角向速度在两壁上为零。把拉普拉斯方程分离成径向和角向两部分，先用两壁的条件确定允许的幂次，再由最低幂次判断尖端速度的行为。

### 求顶点附近的速度势

取垂直于两平面交线的横截面，考虑截面内的二维流动。在截面上以顶点为原点取极坐标 $(r,\theta)$，流体占据 $0<\theta<\alpha$。这里 $\alpha$ 是**流体一侧**的张角。若流体在凸角外侧，$\pi<\alpha<2\pi$。若流体在角形区域内部，$0<\alpha<\pi$。

设速度势为 $\varphi$，则 $\boldsymbol v=\nabla\varphi$。不可压缩条件和固壁不穿透条件给出

$$
\frac{1}{r}\frac{\partial}{\partial r}
\left(r\frac{\partial\varphi}{\partial r}\right)
+\frac{1}{r^2}\frac{\partial^2\varphi}{\partial\theta^2}=0,
\qquad
\left.\frac{\partial\varphi}{\partial\theta}\right|_{\theta=0,\alpha}=0.
$$

令 $\varphi=r^\lambda f(\theta)$，得到

$$
f''+\lambda^2 f=0,
\qquad f'(0)=f'(\alpha)=0.
$$

对 $\lambda>0$，第一条壁面条件选出 $f(\theta)\propto \cos(\lambda\theta)$，第二条要求 $\sin(\lambda\alpha)=0$，所以 $\lambda=m\pi/\alpha$，其中 $m=1,2,\ldots$。相应的负次幂和零阶的 $\ln r$ 项都会使顶点附近单位棱长的动能发散。在局部动能有限的条件下，去掉无关的常数，取最低正次幂，得到

$$
\varphi=A r^n\cos(n\theta),
\qquad n=\frac{\pi}{\alpha}.
$$

这里假定整体来流使 $A\ne 0$。若整体条件使该项消失，就由首个非零的更高次项决定近角流动。

### 速度与流线

极坐标中的角向速度是单位角向矢量上的分量，须在对 $\theta$ 求导后除以 $r$。因此

$$
v_r=nA r^{n-1}\cos(n\theta),
\qquad
v_\theta=-nA r^{n-1}\sin(n\theta),
\qquad
|\boldsymbol v|=|nA|r^{n-1}.
$$

中文材料把 $v_\theta$ 中的径向幂次写成了 $r^n$。由 $v_\theta=r^{-1}\partial_\theta\varphi$ 可知，正确幂次为 $n-1$，与英文式一致。图 3 中 $\alpha>\pi$，故 $n<1$，速率按 $r^{-(1-n)}$ 发散。图 4 中 $\alpha<\pi$，故 $n>1$，顶点处速率趋于零。平壁极限 $\alpha=\pi$ 给出沿壁的匀速流。

用横截面复坐标 $z=re^{\mathrm i\theta}$，在流体扇区内取相应的幂函数分支。复势及其流函数为

$$
w(z)=Az^n=\varphi+\mathrm i\psi,
\qquad
\psi=Ar^n\sin(n\theta).
$$

令 $\psi$ 为常数便得到流线，两条固壁都在 $\psi=0$ 上。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. Let us take polar coordinates $r$ , $\theta$ in the cross-sectional plane (perpendicular to the line of intersection), with the origin at the vertex of the angle; $\theta$ is measured from one of the arms of the angle. Let the angle be $\alpha$ radians; for $\alpha < \pi$ the flow takes place within the angle, for $\alpha > \pi$ outside it. The boundary condition that the normal velocity component vanish means that $\partial\phi/\partial\theta = 0$ for $\theta = 0$ and $\theta = \alpha$ . The solution of Laplace's equation satisfying these conditions can be written†

$$
\phi = A r ^ {n} \cos n \theta , \quad n = \pi / \alpha ,
$$

so that

$$
v _ {r} = n A r ^ {n - 1} \cos n \theta , \quad v _ {\theta} = - n A r ^ {n - 1} \sin n \theta .
$$

For $n < 1$ (flow outside an angle; Fig. 3), $v_r$ becomes infinite as $1 / r^{1 - n}$ at the origin. For $n > 1$ (flow inside an angle; Fig. 4), $v$ becomes zero for $r = 0$ .

The stream function, which gives the form of the streamlines, is $\psi = Ar^{n}\sin n\theta$ . The expressions obtained for $\phi$ and $\psi$ are the real and imaginary parts of the complex potential $w = Az^{n}.\ddagger$

<!-- Source PDF p. 36 -->

<!-- Source figure: PDF p. 36, v06_0001_0160, block 598, bbox [391, 241, 625, 431] -->
Fig. 3

<!-- Source figure: PDF p. 36, v06_0001_0160, block 599, bbox [397, 500, 605, 643] -->
FIG. 4

<!-- Source footnote, PDF p. 35 -->
† We take the solution which involves the lowest positive power of r, since r is small.

<!-- Source footnote, PDF p. 35 -->
‡ If the boundary planes are supposed infinite, Problems 5 and 6 involve degeneracy, in that the values of the constants A and B in the solutions are indeterminate. In actual cases of flow past finite bodies, they are determined by the general conditions of the problem.

---

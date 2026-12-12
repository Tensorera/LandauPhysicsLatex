## 题面

> [中文第 7 卷 · §8 · 第 1 题 · 原书 PDF 第 42 页 · TeX](../../../../ConvertedLatex%28CN%29/07Theory%20of%20Elasticity/chapters/ch01-ex-s08-problems.tex) / [英文第 7 卷 · §8 · 第 1 题 · 原书 PDF 第 39 页 · TeX](../../../../ConvertedLatex%28EN%29/07Theory%20of%20Elasticity/chapters/ch01-ex-s08-problems.tex)

无限大、均匀、各向同性的弹性介质中，一小块区域受到合力 $\boldsymbol F$。试确定在距该区域远大于其尺度的地方，介质发生的形变（W. 汤姆森，1848 年）。

题注指出，任意无限各向异性介质中的对应问题已由栗弗席兹和罗森茨韦格于 1947 年求解。

## 解答

### 解题思路

在远处可将小区域所受的合力视为点力。先求出由点源直接产生的 $1/r$ 位移，再加一个梯度场，抵消平衡方程中多出来的散度项。

### 将平衡方程化为两个泊松方程

把力的作用点取为原点，记 $r=|\boldsymbol r|$，$\boldsymbol n=\boldsymbol r/r$，$\delta(\boldsymbol r)=\delta(x)\delta(y)\delta(z)$。设 $E$ 为杨氏模量，$\sigma$ 为泊松比，$\mu=E/[2(1+\sigma)]$ 为剪切模量。在选定无穷远处位移趋于零的参考系后，带点力的平衡方程为

$$
\Delta\boldsymbol u+\frac{1}{1-2\sigma}\nabla(\nabla\cdot\boldsymbol u)
=-\frac{\boldsymbol F}{\mu}\delta(\boldsymbol r).
$$

写成 $\boldsymbol u=\boldsymbol u_0+\boldsymbol u_1$，其中 $\Delta\boldsymbol u_0=-\boldsymbol F\delta(\boldsymbol r)/\mu$。由分布恒等式 $\Delta(1/r)=-4\pi\delta(\boldsymbol r)$，有

$$
\boldsymbol u_0=\frac{\boldsymbol F}{4\pi\mu r}.
$$

剩下的方程是

$$
(1-2\sigma)\Delta\boldsymbol u_1+\nabla(\nabla\cdot\boldsymbol u_1)
=-\nabla(\nabla\cdot\boldsymbol u_0).
$$

对它取旋度可得 $\Delta(\nabla\times\boldsymbol u_1)=0$，这个等式在全空间按分布成立，因而旋度在原点也没有调和奇点。全空间调和且在无穷远处趋于零的函数恒为零，故可令 $\boldsymbol u_1=\nabla\phi$。代回上式，并用远处的衰减条件确定积分常数，得到

$$
\Delta\phi=-\frac{\nabla\cdot\boldsymbol u_0}{2(1-\sigma)}
=-\frac{\boldsymbol F\cdot\nabla(1/r)}{8\pi\mu(1-\sigma)}.
$$

### 求位移和格林张量

由于 $\Delta(r/2)=1/r$，可取

$$
\phi=-\frac{\boldsymbol F\cdot\nabla r}{16\pi\mu(1-\sigma)}.
$$

这里 $r/2$ 在原点不可微，但其梯度有界，通过半径趋于零的球面的通量也趋于零，所以 $\Delta(r/2)$ 没有额外的点源。利用 $\partial_i\partial_j r=(\delta_{ij}-n_i n_j)/r$，得到

$$
\boldsymbol u_1=\frac{(\boldsymbol F\cdot\boldsymbol n)\boldsymbol n-\boldsymbol F}
                       {16\pi\mu(1-\sigma)r}.
$$

加上 $\boldsymbol u_0$，点力产生的位移为

$$
\boxed{
\boldsymbol u(\boldsymbol r)=
\frac{1+\sigma}{8\pi E(1-\sigma)r}
\left[(3-4\sigma)\boldsymbol F+
      \boldsymbol n(\boldsymbol n\cdot\boldsymbol F)\right].
}
$$

对有限大小的受力区域，这给出远处由合力决定的位移项。写成 $u_i=G_{ij}F_j$，格林张量为

$$
\boxed{
G_{ij}(\boldsymbol r)
=\frac{(3-4\sigma)\delta_{ij}+n_i n_j}{16\pi\mu(1-\sigma)r}
=\frac{1}{4\pi\mu}\left[
    \frac{\delta_{ij}}{r}-\frac{\partial_i\partial_j r}{4(1-\sigma)}
  \right].
}
$$

格林张量关于坐标是 **$-1$ 次**齐次函数。英文注记中的 “first-order” 漏掉了负号。三维点源满足 $\delta(a\boldsymbol r)=a^{-3}\delta(\boldsymbol r)$，而平衡算符的二阶导数使齐次次数降低 $2$，故格林张量的次数为 $-1$。同样的尺度关系也适用于具有常数弹性系数的无限各向异性介质。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. If we consider the deformation at distances r which are large compared with the dimension of the region where the force is applied, we can suppose that the force is applied at a point. The equation of equilibrium is (cf. (7.2))

$$
\triangle \mathbf {u} + \frac {1}{1 - 2 \sigma} \mathbf {g r a d} \operatorname{div} \mathbf {u} = - \frac {2 (1 + \sigma)}{E} \mathbf {F} \delta (\mathbf {r}),\tag{1}
$$

where $\delta (\mathbf{r})\equiv \delta (x)\delta (y)\delta (z)$ , the origin being at the point where the force is applied. We seek the solution in the form $\mathbf{u} = \mathbf{u}_0 + \mathbf{u}_1$ , where $\mathbf{u}_0$ satisfies the Poisson-type equation

$$
\triangle \mathbf {u} _ {0} = - \frac {2 (1 + \sigma)}{E} \mathbf {F} \delta (\mathbf {r}).\tag{2}
$$

† The corresponding problem for an arbitrary infinite anisotropic medium has been solved by I. M. LIFSHITZ and L. N. ROZENTSVEIG (Zhurnal eksperimental'noï i teoreticheskoï fiziki 17, 783, 1947).

We then have for $u_{1}$ the equation

$$
\mathbf {g r a d} \operatorname{div} \mathbf {u} _ {1} + (1 - 2 \sigma) \triangle \mathbf {u} _ {1} = - \mathbf {g r a d} \operatorname{div} \mathbf {u} _ {0}.\tag{3}
$$

The solution of equation (2) which vanishes at infinity is $\mathbf{u}_{0} = (1 + \sigma)\mathbf{F}/2\pi Er$ . Taking the curl of equation (3), we have $\triangle$ curl $u_{1} = 0$ . At infinity we must have curl $u_{1} = 0$ . But a function harmonic in all space and zero at infinity must be zero identically. Thus curl $u_{1} = 0$ , and we can therefore write $u_{1} = grad \phi$ . From (3) we obtain grad $\{2(1 - \sigma)\triangle\phi + div u_{0}\} = 0$ . Hence it follows that the quantity in braces is a constant, and it must be zero at infinity; we therefore have in all space

$$
\triangle \phi = - \frac {\operatorname{div} \mathbf {u} _ {0}}{2 (1 - \sigma)} = - \frac {1 + \sigma}{4 \pi E (1 - \sigma)} \mathbf {F} \cdot \operatorname{grad} \left(\frac {1}{r}\right).
$$

If $\psi$ is a solution of the equation $\triangle \psi = 1 / r$ , then

$$
\phi = - \frac {1 + \sigma}{4 \pi E (1 - \sigma)} \mathbf {F} \cdot \mathbf {g r a d} \psi .
$$

Taking the solution $\psi = \frac{1}{2} r$ , which has no singularities, we obtain

$$
\mathbf {u} _ {1} = \operatorname{grad} \phi = \frac {1 + \sigma}{8 \pi E (1 - \sigma)} \frac {(\mathbf {F} \cdot \mathbf {n}) \mathbf {n} - \mathbf {F}}{r},
$$

where n is a unit vector parallel to the radius vector r. The final result is

$$
\mathbf {u} = \frac {1 + \sigma}{8 \pi E (1 - \sigma)} \cdot \frac {(3 - 4 \sigma) \mathbf {F} + \mathbf {n} (\mathbf {n} \cdot \mathbf {F})}{r}.
$$

On putting this formula into the form (8.13) we obtain the GREEN's tensor for the equations of equilibrium of an infinite isotropic medium:†

$$
\begin{array}{c} G _ {i k} = \frac {1 + \sigma}{8 \pi E (1 - \sigma)} [ (3 - 4 \sigma) \delta_ {i k} + n _ {i} n _ {k} ] \frac {1}{r} \\ = \frac {1}{4 \pi \mu} \left[ \frac {\delta_ {i k}}{r} - \frac {1}{4 (1 - \sigma)} \frac {\partial^ {2} r}{\partial x _ {i} \partial x _ {k}} \right]. \end{array}
$$

† The fact that the components of the tensor $G_{ik}$ are first-order homogeneous functions of the coordinates $x, y, z$ is evident from arguments of homogeneity applied to the form of equation (1), where the left-hand side is a linear combination of the second derivatives of the components of the vector $\mathbf{u}$ , and the right-hand side is a third-order homogeneous function $(\delta(\mathbf{ar}) = a^{-3}\delta(\mathbf{r}))$ .

This property remains valid in the general case of an arbitrary anisotropic medium.

---

## 题面

> [中文第 7 卷 · §27 · 第 3 题 · 原书 PDF 第 143 页 · TeX](../../../../ConvertedLatex%28CN%29/07Theory%20of%20Elasticity/chapters/ch04-ex-s27-problems.tex) / [英文第 7 卷 · §27 · 第 3 题 · 原书 PDF 第 139 页 · TeX](../../../../ConvertedLatex%28EN%29/07Theory%20of%20Elasticity/chapters/ch04-ex-s27-problems.tex)

求各向异性晶体中，一条垂直于晶体对称平面的直线螺型位错周围的内应力。取位错线为 $z$ 轴，位错线切向 $\boldsymbol\tau$ 指向 $z$ 轴负方向，伯格斯矢量为 $\mathbf b=b\,\mathbf e_z$。按此约定，从 $+z$ 一侧观察，沿逆时针方向绕线一周的位移增量为 $\mathbf b$。

## 解答

### 解题思路

晶体关于垂直于位错线的平面对称，因而沿位错线的位移只耦合到两种剪应力。用剪切刚度矩阵伸缩横截面坐标，就能把平衡方程化为二维拉普拉斯方程，再由伯格斯环量确定变换后坐标中的角函数。

### 对称性与截面平衡方程

取晶体对称平面为 $xy$ 平面，记弹性刚度张量为 $\lambda_{iklm}$。反射 $z\mapsto -z$ 使每个含奇数个 $z$ 指标的分量变号，而晶体刚度在反射下不变，所以这些分量为零。直线位错的场与 $z$ 无关，螺型位错可取 $u_z=u(x,y)$、$u_x=u_y=0$。其应变只有 $\varepsilon_{\beta z}=\varepsilon_{z\beta}=\partial_\beta u/2$，其中希腊指标取 $x,y$。本构关系 $\sigma_{ik}=\lambda_{iklm}\varepsilon_{lm}$ 给出两种独立的剪应力分量

$$
\sigma_{\alpha z}=\lambda_{\alpha\beta}\partial_\beta u,
\qquad
\lambda_{\alpha\beta}=\lambda_{\alpha z\beta z}.
$$

其余分量由应力对称性或反射对称性确定。记二维刚度矩阵为 $\boldsymbol\Lambda=(\lambda_{\alpha\beta})$。它由弹性稳定性保证为对称正定矩阵。在均匀晶体中，平衡方程和绕线条件为

$$
\partial_\alpha\sigma_{\alpha z}
=\lambda_{\alpha\beta}\partial_\alpha\partial_\beta u=0,
\qquad
\oint \nabla u\cdot\mathrm d\mathbf x=b,
$$

其中 $\mathbf x=(x,y)^{\mathsf T}$，环路取逆时针方向。

### 变换坐标并计算应力

令 $\mathbf y=\boldsymbol\Lambda^{-1/2}\mathbf x$，其中 $\boldsymbol\Lambda^{-1/2}$ 是对称正定的逆平方根矩阵。由链式法则 $\nabla_{\mathbf x}u=\boldsymbol\Lambda^{-1/2}\nabla_{\mathbf y}u$，因此

$$
\nabla_{\mathbf x}\cdot(\boldsymbol\Lambda\nabla_{\mathbf x}u)
=\Delta_{\mathbf y}u.
$$

该变换保持绕行方向，且 $\nabla_{\mathbf x}u\cdot\mathrm d\mathbf x=\nabla_{\mathbf y}u\cdot\mathrm d\mathbf y$。于是由环量条件得到孤立位错的位移 $u=(b/2\pi)\arg(y_1+\mathrm i y_2)$。记 $\boldsymbol R$ 为平面内逆时针旋转 $90^\circ$ 的矩阵，即 $\boldsymbol R(y_1,y_2)^{\mathsf T}=(-y_2,y_1)^{\mathsf T}$。对位移求导，

$$
\nabla_{\mathbf x}u
=\frac{b}{2\pi}
\frac{\boldsymbol\Lambda^{-1/2}\boldsymbol R
      \boldsymbol\Lambda^{-1/2}\mathbf x}
{\mathbf x^{\mathsf T}\boldsymbol\Lambda^{-1}\mathbf x}.
$$

对二维对称矩阵 $\boldsymbol M$，直接相乘可得 $\boldsymbol M\boldsymbol R\boldsymbol M=(\det\boldsymbol M)\boldsymbol R$。取 $\boldsymbol M=\boldsymbol\Lambda^{-1/2}$，再用 $(\boldsymbol R\mathbf x)_\beta=-e_{\beta\gamma z}x_\gamma$，便得到

$$
\boxed{
\sigma_{\alpha z}
=-\frac{b}{2\pi}
\frac{\lambda_{\alpha\beta}e_{\beta\gamma z}x_\gamma}
{\sqrt{\det\boldsymbol\Lambda}\,
(\boldsymbol\Lambda^{-1})_{\alpha'\beta'}x_{\alpha'}x_{\beta'}}.
}
$$

同时 $\sigma_{z\alpha}=\sigma_{\alpha z}$。英文材料的根号范围有误，根号只覆盖 $\det\boldsymbol\Lambda$，后面的二次型来自变换后的距离平方 $|\mathbf y|^2$。因此应力随到位错线的距离按 $1/r$ 衰减。在各向同性极限 $\boldsymbol\Lambda=\mu\mathbf 1$ 下，上式给出 $\sigma_{xz}=-\mu b y/(2\pi r^2)$、$\sigma_{yz}=\mu b x/(2\pi r^2)$，合成的方位剪应力为 $\sigma_{\varphi z}=\mu b/(2\pi r)$，与上一题一致。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. We take co-ordinates x, y, z so that the z-axis is along the dislocation line, and again write $b_{z} = b$ . The vector u again has only the component $u_{z} = u(x, y)$ . Since the xy-plane is a plane of symmetry, all the components of the tensor $\lambda_{iklm}$ are zero which contain the suffix z an odd number of times. Thus only two components of the tensor $\sigma_{ik}$ are non-zero:

$$
\sigma_ {x z} = \lambda_ {x z x z} \frac {\partial u}{\partial x} + \lambda_ {x z y z} \frac {\partial u}{\partial y},
$$

$$
\sigma_ {y z} = \lambda_ {y z x z} \frac {\partial u}{\partial x} + \lambda_ {y z y z} \frac {\partial u}{\partial y}.
$$

We define a two-dimensional vector $\sigma$ and a two-dimensional tensor $\lambda_{\alpha\beta}$ : $\sigma_{\alpha} = \sigma_{\alpha z}$ , $\lambda_{\alpha\beta} = \lambda_{\alpha z\beta z}$ ( $\alpha = 1, 2$ ). Then $\sigma_{\alpha} = \lambda_{\alpha\beta}\partial u/\partial x_{\beta}$ , and the equation of equilibrium becomes $\operatorname{div} \sigma = 0$ . The required solution of this equation must satisfy the condition (27.1): $\oint \operatorname{grad} u \cdot \mathrm{d}l = b$ .

In this form, the problem is the same as that of finding the magnetic induction and magnetic field (represented by $\sigma$ and $\text{grad } u$ ) in an anisotropic medium of magnetic permeability $\lambda_{\alpha\beta}$ near a straight current of strength $I = cb/4\pi$ . Using the solution derived in electrodynamics, we obtain§

$$
\sigma_ {\alpha z} = - \frac {b}{2 \pi} \frac {\lambda_ {\alpha \beta} e _ {\beta \gamma z} x _ {\gamma}}{\sqrt {| \lambda | . \lambda_ {\alpha} ^ {- 1} {} _ {\beta^ {\prime}} x _ {\alpha^ {\prime}} x _ {\beta^ {\prime}}}},
$$

where $|\lambda|$ is the determinant of the tensor $\lambda_{\alpha\beta}$ .

§ See Electrodynamics of Continuous Media, §29, Problem 5.

---

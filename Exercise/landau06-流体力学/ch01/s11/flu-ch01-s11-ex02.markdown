## 题面

> [中文第 6 卷 · §11 · 第 2 题 · 原书 PDF 第 49 页 · TeX](../../../../ConvertedLatex%28CN%29/06Fluid%20Mechanics/chapters/ch01-ex-s11-problems.tex) / [英文第 6 卷 · §11 · 第 2 题 · 原书 PDF 第 43 页 · TeX](../../../../ConvertedLatex%28EN%29/06Fluid%20Mechanics/chapters/ch01-ex-s11-problems.tex)

用偶极矢量 $\boldsymbol A$ 表示物体在无界、不可压缩理想流体中作定常平移时所受的流体力矩。以物体速度为 $\boldsymbol u$，流体在远处静止，绕流为势流。规定速度势远场的偶极项为 $\varphi\sim-\boldsymbol A\cdot\boldsymbol r/r^3$。

## 解答

### 解题思路

附加质量随物体的取向而变，所以固定平移速度、虚转物体时，流体动能也随之改变。把物体的虚转换成物体坐标内速度矢量的反向转动，就能用与平移速度共轭的流体动量写出力矩。

### 由虚转动得到力矩

记物体表面为 $S$，从物体指向流体的法向为 $\boldsymbol n$，流体密度为 $\rho$。在物体取向固定时，拉普拉斯方程和边界条件 $\partial_n\varphi=\boldsymbol u\cdot\boldsymbol n$ 都对 $\boldsymbol u$ 线性。用格林第一恒等式可将流体动能写成

$$
E_{\rm f}=\frac{\rho}{2}\int_{\rm 流体}|\nabla\varphi|^2\,\mathrm d^3x
=-\frac{\rho}{2}\int_S\varphi\,\boldsymbol u\cdot\boldsymbol n\,\mathrm dS.
$$

负号来自外部流体域在物面上的外法向 $-\boldsymbol n$。改变 $\boldsymbol u$ 时，格林第二恒等式给出 $\int_S\delta\varphi\,\partial_n\varphi\,\mathrm dS=\int_S\varphi\,\partial_n\delta\varphi\,\mathrm dS$。因此，记与 $\boldsymbol u$ 共轭的流体附加动量为 $\boldsymbol P$，则

$$
\delta E_{\rm f}=\boldsymbol P\cdot\delta\boldsymbol u,
\qquad
\boldsymbol P=-\rho\int_S\varphi\,\boldsymbol n\,\mathrm dS.
$$

在势流的有效拉格朗日函数中，流体动能是动能项。对定常纯平移，流体力矩由该项对取向的变分给出，即 $\delta E_{\rm f}=\boldsymbol M\cdot\delta\boldsymbol\theta$。保持空间中的 $\boldsymbol u$ 不变，将物体虚转 $\delta\boldsymbol\theta$，在随物体转动的坐标中等效于 $\delta\boldsymbol u=-\delta\boldsymbol\theta\times\boldsymbol u$。于是

$$
\delta E_{\rm f}
=-\boldsymbol P\cdot(\delta\boldsymbol\theta\times\boldsymbol u)
=-\delta\boldsymbol\theta\cdot(\boldsymbol u\times\boldsymbol P),
\qquad
\boldsymbol M=-\boldsymbol u\times\boldsymbol P.
$$

### 用远场偶极矢量消去附加动量

取包住物体的大球面 $S_L$，半径为 $L$。对调和函数 $r_i$ 和 $\varphi$ 在物面与大球面之间应用格林第二恒等式，得到

$$
\int_{S_L}\left(r_i\partial_r\varphi-\varphi\,\frac{r_i}{L}\right)\mathrm dS
=\int_S\left(r_i\,\boldsymbol u\cdot\boldsymbol n-\varphi n_i\right)\mathrm dS.
$$

当 $L\to\infty$ 时，设大球面上的径向单位矢量为 $\widehat{\boldsymbol r}$，则左侧的被积函数主项为 $3\widehat r_i(\boldsymbol A\cdot\widehat{\boldsymbol r})/L^2$，积分为 $4\pi A_i$。右侧第一项用散度定理得到 $\mathcal V u_i$，其中 $\mathcal V$ 是物体排开的流体体积。因此

$$
\boldsymbol P=4\pi\rho\boldsymbol A-\rho\mathcal V\,\boldsymbol u.
$$

平行于 $\boldsymbol u$ 的项在叉积中消失，所求力矩为

$$
\boxed{\boldsymbol M=4\pi\rho\,\boldsymbol A\times\boldsymbol u}.
$$

对球体，$\boldsymbol A=\tfrac12R^3\boldsymbol u$，所以力矩为零。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. As we know from mechanics, the moment $\mathbf{M}$ of the forces acting on a body is determined from its Lagrangian function (in this case, the energy $E$ ) by the relation $\delta E = \mathbf{M} \cdot \delta \theta$ , where $\delta \theta$ is the vector of an infinitesimal rotation of the body, and $\delta E$ is the resulting change in $E$ . Instead of rotating the body through an angle $\delta \theta$ (and correspondingly changing the components $m_{ik}$ ), we may rotate the fluid through an angle $-\delta \theta$ relative to the body (and correspondingly change the velocity $\mathbf{u}$ ). We have $\delta \mathbf{u} = -\delta \theta \times \mathbf{u}$ , so that

$$
\delta E = \mathbf {P} \cdot \delta \mathbf {u} = - \delta \theta \cdot \mathbf {u} \times \mathbf {P}.
$$

Using the expression (11.6) for $\mathbf{P}$ , we then obtain the required formula:

$$
\mathbf {M} = - \mathbf {u} \times \mathbf {P} = 4 \pi \rho \mathbf {A} \times \mathbf {u}.
$$

---

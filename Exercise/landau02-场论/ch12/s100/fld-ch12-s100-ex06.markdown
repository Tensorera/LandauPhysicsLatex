## 题面

> [中文第 2 卷 · §100 · 第 6 题 · 原书 PDF 第 353 页 · TeX](../../../../ConvertedLatex%28CN%29/02The%20Classical%20Theory%20of%20Fields/chapters/ch12-ex-s100-problems.tex)

求决定静止轴对称物体周围真空静态引力场的方程（H. Weyl，1917）。

## 解答

### 解题思路

在经线二维空间中先选取共形坐标。两个沿对称方向的真空方程之和表明，时间和方位角度规系数绝对值乘积的平方根是调和函数，可把它选为新的柱半径。这样时间度规系数的方程化为轴对称拉普拉斯方程，另一个度规函数可由一阶方程积分求出。

### 选取外部真空的柱坐标

取 $x^0=ct$，$\varphi$ 的周期为 $2\pi$。静态性允许取时间方向与空间正交，空间轴对称性允许在轴外局部采用与方位角方向正交的经线坐标。二维经线度规可取共形形式，于是先写成

$$
\mathrm ds^2=e^\nu(\mathrm dx^0)^2-e^\omega\mathrm d\varphi^2
-e^\mu(\mathrm d\xi^2+\mathrm d\eta^2).
$$

这里 $\nu,\omega,\mu$ 只依赖 $\xi,\eta$。以 $\nabla_2,\Delta_2$ 表示这两个坐标中的平面梯度和拉普拉斯算符。由联络公式，例如 $\Gamma^0_{0A}=\partial_A\nu/2$、$\Gamma^A_{00}=e^{\nu-\mu}\partial_A\nu/2$，可得时间方向的真空方程。方位角方向的联络具有相同的导数结构，两个方程为

$$
\begin{aligned}
0=R^0{}_0&=\frac14e^{-\mu}
\left[2\Delta_2\nu+\nabla_2\nu\cdot\nabla_2(\nu+\omega)\right],\\
0=R^\varphi{}_\varphi&=\frac14e^{-\mu}
\left[2\Delta_2\omega+\nabla_2\omega\cdot\nabla_2(\nu+\omega)\right].
\end{aligned}
$$

相加后，令 $\rho=e^{(\nu+\omega)/2}$。直接微分有

$$
\Delta_2\rho
=\frac{\rho}{4}
\left[2\Delta_2(\nu+\omega)+|\nabla_2(\nu+\omega)|^2\right]
=0.
$$

因此 $\rho$ 局部存在调和共轭 $z$，使 $\rho+\mathrm iz$ 是 $\xi+\mathrm i\eta$ 的解析函数。在 $\nabla_2\rho\ne0$ 处，这个共形变换可用作坐标变换，经线度规仍为一个共同因子乘以 $\mathrm d\rho^2+\mathrm dz^2$。同时 $e^\omega=\rho^2e^{-\nu}$。若变换后的经线共形因子写成 $e^\sigma$，定义 $\gamma=\sigma+\nu$，便得

$$
\boxed{
\mathrm ds^2=e^\nu c^2\mathrm dt^2
-\rho^2e^{-\nu}\mathrm d\varphi^2
-e^{\gamma-\nu}(\mathrm d\rho^2+\mathrm dz^2).
}
$$

这里进入 $\gamma$ 定义的是经线度规的指数 $\sigma$。题给材料写成 $\gamma=\omega+\nu$，但由柱半径的定义，$\omega+\nu$ 已被固定为 $2\ln\rho$，与上式中的经线度规函数含义不同。

### 拉普拉斯方程与经线度规的一阶方程

由于 $\nu+\omega=2\ln\rho$，时间方向的真空方程立即化为

$$
\boxed{
\nu_{\rho\rho}+\frac1\rho\nu_\rho+\nu_{zz}=0.
}
$$

这是三维欧氏柱坐标中对不依赖 $\varphi$ 的函数所写的拉普拉斯方程。方位角方向的方程也随之成立，因为在新坐标中 $\rho$ 满足二维平面拉普拉斯方程。

为求经线分量，令 $U=\nu/2$、$V=\ln\rho-\nu/2$。经线度规取正定形式 $e^\sigma\delta_{AB}$ 来计算联络，其中 $A,B=\rho,z$。时间和方位角方向的联络分别给 $R_{AB}$ 加上 $-\nabla_A\nabla_B U-U_AU_B$ 和 $-\nabla_A\nabla_B V-V_AV_B$，故

$$
R_{AB}=-\frac12\delta_{AB}\Delta_2\sigma
-\nabla_A\nabla_B(U+V)-U_AU_B-V_AV_B.
$$

这里的二阶协变导数用经线度规的联络。由于 $U+V=\ln\rho$，代入其二阶导数后，两个消去 $\Delta_2\sigma$ 的分量组合为

$$
R_{\rho\rho}-R_{zz}
=\frac{\sigma_\rho+\nu_\rho}{\rho}
-\frac12(\nu_\rho^2-\nu_z^2),
\qquad
R_{\rho z}
=\frac{\sigma_z+\nu_z}{2\rho}
-\frac12\nu_\rho\nu_z.
$$

令它们为零，并使用 $\gamma=\sigma+\nu$，得到

$$
\boxed{
\gamma_\rho=\frac{\rho}{2}\left(\nu_\rho^2-\nu_z^2\right),
\qquad
\gamma_z=\rho\,\nu_\rho\nu_z.
}
$$

### 相容性与远处边界条件

对两个一阶方程交叉求导，得到

$$
\partial_\rho\gamma_z-\partial_z\gamma_\rho
=\nu_z\left[\nu_\rho+\rho(\nu_{\rho\rho}+\nu_{zz})\right]=0.
$$

因此解出 $\nu$ 后，$\gamma$ 可在单连通的坐标区域内沿路径积分求得，局部只差一个加法常数。将同一组一阶方程分别对 $\rho$ 和 $z$ 求导后相加，并用拉普拉斯方程，有 $\Delta_2\gamma=-(\nu_\rho^2+\nu_z^2)/2$。经线里奇张量剩下的迹方程正是 $R_{\rho\rho}+R_{zz}=-\Delta_2\gamma-(\nu_\rho^2+\nu_z^2)/2=0$，所以这组方程满足全部真空场方程。对孤立物体，以远处平直度规为归一化，取 $\nu\to0$、$\gamma\to0$。

## 原始解答

> 本题按中文版收录，以下为中文原解的扫描识别文本。 公式和符号可对照上方原页链接核查。

解：假设空间柱坐标 $x^{1} = \varphi, x^{2} = \rho, x^{3} = z$ 中的静态线元具有形式

$$
\mathrm{d} s ^ {2} = \mathrm{e} ^ {\nu} c ^ {2} \mathrm{d} t ^ {2} - \mathrm{e} ^ {\omega} \mathrm{d} \varphi^ {2} - \mathrm{e} ^ {\mu} (\mathrm{d} \rho^ {2} + \mathrm{d} z ^ {2}),
$$

式中 $\nu, \omega, \mu$ 是 $\rho$ 和 $z$ 的函数；这样的表示把坐标的选择确定到形如 $\rho = \rho(\rho', z')$ , $z = z(\rho', z')$ 的变换之内，它仅给二次型 $\mathrm{d}\rho^2 + \mathrm{d}z^2$ 乘上一个共同的因子.

从方程

$$
R _ {0} ^ {0} = \frac {1}{4} \mathrm{e} ^ {- \mu} [ 2 \nu_ {, \rho , \rho} + \nu_ {, \rho} (\nu_ {, \rho} + \omega_ {, \rho}) + 2 \nu_ {, z, z} + \nu_ {, z} (\nu_ {, z} + \omega_ {, z}) ] = 0,
$$

$$
R _ {1} ^ {1} = \frac {1}{4} \mathrm{e} ^ {- \mu} [ 2 \omega_ {, \rho , \rho} + \omega_ {, \rho} (\nu_ {, \rho} + \omega_ {, \rho}) + 2 \omega_ {, z, z} + \omega_ {, z} (\nu_ {, z} + \omega_ {, z}) ] = 0
$$

(式中下标, $\rho$ 和,z表示对 $\rho$ 和z微分),取其和,我们得到:

$$
\rho_ {, \rho , \rho} ^ {\prime} + \rho_ {, z, z} ^ {\prime} = 0,
$$

式中

$$
\rho^ {\prime} (\rho , z) = \mathrm{e} ^ {(\nu + \omega) / 2}.
$$

因此 $\rho'(\rho, z)$ 是变量 $\rho$ 和 $z$ 的调和函数。按照这种函数的熟知性质，这意味着存在一个共轭调和函数 $z'(\rho, z)$ ，使得 $\rho' + \mathrm{i}z' = f(\rho + \mathrm{i}z)$ ，式中 $f$ 是复变量 $\rho + \mathrm{i}z$ 的解析函数。如果我们现在选择 $\rho', z'$ 为新坐标，由于变换 $\rho, z \to \rho', z'$ 的共形性，我们将有

$$
\mathrm{e} ^ {\mu} (\mathrm{d} \rho^ {2} + \mathrm{d} z ^ {2}) = \mathrm{e} ^ {\mu^ {\prime}} (\mathrm{d} \rho^ {\prime 2} + \mathrm{d} z ^ {\prime 2}),
$$

式中 $\mu'(\rho', z')$ 是某个新函数. 同时 $\mathrm{e}^{\omega} = \rho'^2\mathrm{e}^{-\nu}$ ; 记 $\omega + \nu = \gamma$ , 去掉撇号, 我们将 $\mathrm{ds}^2$ 写为如下形式:

$$
\mathrm{d} s ^ {2} = \mathrm{e} ^ {\nu} c ^ {2} \mathrm{d} t ^ {2} - \rho^ {2} \mathrm{e} ^ {- \nu} \mathrm{d} \varphi^ {2} - \mathrm{e} ^ {\gamma - \nu} (\mathrm{d} \rho^ {2} + \mathrm{d} z ^ {2}).\tag{1}
$$

对这个度规构建方程 $R_0^0 = 0, R_3^3 - R_2^2 = 0, R_2^3 = 0$ ，我们得到：

$$
\frac {1}{\rho} \frac {\partial}{\partial \rho} \left(\rho \frac {\partial \nu}{\partial \rho}\right) + \frac {\partial^ {2} \nu}{\partial z ^ {2}} = 0,\tag{2}
$$

$$
\frac {\partial \gamma}{\partial z} = \rho \frac {\partial \nu}{\partial \rho} \frac {\partial \nu}{\partial z}, \quad \frac {\partial \gamma}{\partial \rho} = \frac {\rho}{2} \left[ \left(\frac {\partial \nu}{\partial \rho}\right) ^ {2} - \left(\frac {\partial \nu}{\partial z}\right) ^ {2} \right].\tag{3}
$$

我们注意到，(2) 具有柱坐标中拉普拉斯方程的形式（对于不依赖于 $\varphi$ 的函数）。如果解出这个方程，那么函数 $\gamma(\rho, z)$ 就完全由方程 (2)，(3) 决定了。在离产生场的物体很远处，函数 $\nu$ 和 $\gamma$ 应当趋于零。

---

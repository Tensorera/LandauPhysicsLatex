## 题面

> [中文第 6 卷 · §128 · 第 1 题 · 原书 PDF 第 558 页 · TeX](../../../../ConvertedLatex%28CN%29/06Fluid%20Mechanics/chapters/ch14-ex-s128-problems.tex) / [英文第 6 卷 · §128 · 第 1 题 · 原书 PDF 第 500 页 · TeX](../../../../ConvertedLatex%28EN%29/06Fluid%20Mechanics/chapters/ch14-ex-s128-problems.tex)

研究缓慢燃烧中平面火焰阵面对无穷小扰动的稳定性。

## 解答

### 解题思路

把火焰的微小起伏分解为沿阵面的傅里叶模态，求每个波数对应的时间增长率。火焰下游除了由压强扰动驱动的流动，还允许有随气流带走的涡旋扰动，两者都要满足阵面的匹配条件。

### 阵面两侧的流动和边界条件

在未扰动火焰静止的参考系中，令阵面为 $x=0$，未燃气体占据 $x<0$，燃烧产物占据 $x>0$。以 $i=1,2$ 分别标记两侧，未扰动速度为 $v_i\boldsymbol e_x$，密度为 $\rho_i$，且 $v_i>0$。稳态质量通量为

$$
j=\rho_1v_1=\rho_2v_2.
$$

在缓慢燃烧的低马赫数近似下，两侧分别按均匀、不可压缩的流体处理。扰动速度 $\boldsymbol v_i'$ 和压强 $p_i'$ 满足

$$
\nabla\cdot\boldsymbol v_i'=0,\qquad
(\partial_t+v_i\partial_x)\boldsymbol v_i'
=-\frac{1}{\rho_i}\nabla p_i'.
$$

对动量方程取散度，得到 $\nabla^2p_i'=0$。取阵面位移为 $\zeta=D e^{iky+\Omega t}$，其中 $k>0$，$\Omega=-i\omega$，实际扰动取实部。速度和压强也含有公共因子 $e^{iky+\Omega t}$。记阵面处的法向、切向速度扰动振幅为 $u_i,w_i$，压强扰动振幅为 $P_i$。

局部燃烧速度取恒定，因此未燃气体相对于阵面的法向速度的一阶改变量为零。由质量通量连续且两侧密度各自恒定，燃烧产物的相对法向速度也保持不变。阵面的切向量一阶近似为 $(\partial_y\zeta,1,0)$，所以基流对切向速度的贡献为 $v_i\partial_y\zeta$。线性边界条件为

$$
u_1=u_2=\Omega D,\qquad
w_1+ikv_1D=w_2+ikv_2D,\qquad P_1=P_2.
$$

### 空间模态和色散关系

压强振幅随 $x$ 满足 $(\partial_x^2-k^2)\widehat p_i=0$。在两侧远处取有界解，故上游的压强空间因子为 $e^{kx}$，下游为 $e^{-kx}$。另外，令压强扰动为零，动量方程还允许速度扰动含有因子 $e^{-\Omega x/v_i}$。对于所寻找的增长模态，即 $\operatorname{Re}\Omega>0$，此因子在上游向远处发散，在下游向远处衰减。因此上游只保留压强驱动的模态，下游还要容许随流输运的模态。

上游的速度和压强振幅都正比于 $e^{kx}$。由不可压缩条件及 $x$ 方向动量方程，

$$
w_1=i u_1,\qquad
P_1=-\rho_1\left(v_1+\frac{\Omega}{k}\right)u_1.
$$

下游可直接用阵面处的方程求匹配关系。不可压缩条件给出 $\partial_x\widehat v_{2x}=-ik w_2$，而 $\partial_x\widehat p_2=-kP_2$，所以

$$
\Omega u_2-ikv_2w_2=\frac{kP_2}{\rho_2},
\qquad
w_2=-\frac{i\Omega}{kv_2}u_2+\frac{iP_2}{j}.
$$

这条关系包含了下游随流输运的速度分量。上游模态是有势流，下游的输运模态一般带有涡量，因此阵面受到扰动后，燃烧产物可以作有旋运动。

将 $u_1=u_2=\Omega D$ 代入，再用切向速度连续，可得

$$
\frac{P_1}{j}
=-\left(\Omega+\frac{\Omega^2}{kv_1}\right)D,\qquad
\frac{P_2}{j}
=\left(\Omega+\frac{\Omega^2}{kv_2}+k(v_1-v_2)\right)D.
$$

令 $P_1=P_2$，对非零位移振幅 $D$ 消元，得到

$$
(v_1+v_2)\Omega^2
+2kv_1v_2\Omega
+k^2v_1v_2(v_1-v_2)=0.
$$

### 稳定性和增长率

若 $v_1>v_2$，二次式三项系数都为正，因而没有实部为正的根。若 $v_1=v_2$，有一个零根，对应中性情形。若 $v_2>v_1$，常数项小于零，两个根都是实数且异号。令 $\mu=\rho_1/\rho_2=v_2/v_1$，正根为

$$
\boxed{
\Omega_+=kv_1\frac{\mu}{1+\mu}
\left(\sqrt{1+\mu-\frac{1}{\mu}}-1\right)
}.
$$

缓慢燃烧使气体受热膨胀，故 $\rho_2<\rho_1$、$\mu>1$，平面火焰阵面不稳定。$\Omega_+$ 为实数，起伏可写成 $e^{\Omega_+t}\cos(ky+\phi)$，波峰沿阵面的位置固定，振幅随时间增长。固定 $v_1$ 时，增长率正比于 $k$，也随 $\mu$ 增大而增大。设火焰厚度为 $\delta$，把火焰当作几何曲面只适用于 $k\delta\ll1$，因此这一结论适用于该长波范围内的所有非零波数。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. We take the plane of discontinuity (flame front) as the yz-plane in coordinates where it is at rest, with the unperturbed gas velocity in the positive x-direction. On the flow with constant velocities $v_{1}, v_{2}$ (on the two sides of the discontinuity) we superpose a perturbation periodic in the y-direction and in time. From the equations of motion

$$
\operatorname{div} \mathbf {v} ^ {\prime} = 0, \quad \partial \mathbf {v} ^ {\prime} / \partial t + (\mathbf {v} \cdot \mathbf {g r a d}) \mathbf {v} ^ {\prime} = - (1 / \rho) \mathbf {g r a d} p ^ {\prime}\tag{1}
$$

(v, $\rho$ being either $\mathbf{v}_1, \rho_1$ or $\mathbf{v}_2, \rho_2$ ), we obtain as in §29 the equation

$$
\triangle p ^ {\prime} = 0.\tag{2}
$$

On the surface of discontinuity (i.e. for $x \cong 0$ ) the following conditions must be satisfied: the equation of continuity of pressure

$$
p _ {1} ^ {\prime} = p _ {2} ^ {\prime},\tag{3}
$$

the condition of continuity of the velocity component tangential to the surface

$$
v _ {1 y} ^ {\prime} + v _ {1} \partial \zeta / \partial y = v _ {2 y} ^ {\prime} + v _ {2} \partial \zeta / \partial y\tag{4}
$$

(where $\zeta(y,t)$ is the small displacement of the surface of discontinuity along the x-axis due to the disturbance), and the condition that the gas velocity normal to the surface of discontinuity be unchanged,

$$
v _ {1 x} ^ {\prime} - \partial \zeta / \partial t = v _ {2 x} ^ {\prime} - \partial \zeta / \partial t = 0.\tag{5}
$$

In the region $x < 0$ (the unburnt gas 1), the solution of equations (1) and (2) can be written

$$
\left. \begin{array}{c} v _ {1 x} ^ {\prime} = A e ^ {i k y + k x - i \omega t}, \quad v _ {1 y} ^ {\prime} = i A e ^ {i k y + k x - i \omega t}, \\ p _ {1} ^ {\prime} = A \rho_ {1} \left(\frac {\mathrm{i} \omega}{k} - v _ {1}\right) e ^ {i k y + k x - i \omega t}. \end{array} \right\}\tag{6}
$$

In the region $x > 0$ (the combustion products, gas 2), besides the solution having the form constant $\times e^{iky - kx - iot}$ , we must take into account another particular solution of equations (1) and (2), in which the dependence on $y$ and $t$ is given by the same factor $e^{iky - iot}$ . This solution is obtained by putting $p' = 0$ ; then the right-hand side of Euler's equation is zero, and the resulting homogeneous equation has a solution in which $v_x'$ and $v_y'$ , are proportional to $e^{iky - iot + iox / i}$ . The reason why this solution need be taken into consideration only in gas 2, and not in gas 1, is that our ultimate purpose is to determine whether frequencies $\omega$ can exist having positive imaginary parts; for such $\omega$ , however, the factor $e^{iax / i}$ increases without limit with $|x|$ for $x < 0$ , and so such a solution is not possible in region 1. Again choosing appropriate values of the constant coefficients, we seek a solution for $x > 0$ in the form

$$
\left. \begin{array}{l} v _ {2 x} ^ {\prime} = B e ^ {i k y - k x - i \omega t} + C e ^ {i k y - i \omega t + i \omega x / v _ {2}}, \\ v _ {2 y} ^ {\prime} = - i B e ^ {i k y - k x - i \omega t} - (\omega / k v _ {2}) C e ^ {i k y - i \omega t + i \omega x / v _ {2}}, \\ p _ {2} ^ {\prime} = - B \rho_ {2} [ v _ {2} + (i \omega / k) ] e ^ {i k y - k x - i \omega t}. \end{array} \right\}\tag{7}
$$

Putting also

$$
\zeta = D e ^ {i k y - i \omega t},\tag{8}
$$

and substituting these expressions in the conditions (3)-(5), we obtain four homogeneous equations for the coefficients $A, B, C, D.$ A simple calculation (using the fact that $j \equiv \rho_1 v_1 = \rho_2 v_2$ ) gives the following condition for these equations to be compatible:

$$
\Omega^ {2} (v _ {1} + v _ {2}) + 2 \Omega k v _ {1} v _ {2} + k ^ {2} v _ {1} v _ {2} (v _ {1} - v _ {2}) = 0,\tag{9}
$$

where $\Omega = -i\omega$ . If $v_{1} > v_{2}$ , this equation has either two negative real roots or two complex conjugate roots with re $\Omega < 0$ ; in this case, the flow is stable. If $v_{1} < v_{2}$ (and accordingly $\rho_{1} > \rho_{2}$ ), both roots of (9) are real, and one is positive:

$$
\Omega = k v _ {1} \frac {\mu}{1 + \mu} [ \sqrt {(1 + \mu - \frac {1}{\mu})} - 1 ],
$$

<!-- Source PDF p. 501 -->

where $\mu = \rho_{1}/\rho_{2}$ , so that the flow is unstable. This case occurs for a combustion front, since the combustion product density $\rho_{2}$ is always less than the density $\rho_{1}$ of the unburnt gas, because of the considerable heating. It should be noted that im $\Omega = 0$ . This means that the disturbances are not propagated along the front, but are amplified as stationary waves. Instability occurs for disturbances with any wavelength; the growth rate increases with k, but it should be remembered that the analysis in which the front is treated as a geometrical surface is valid only for disturbances whose wavelengths are much greater than $\delta (k\delta \ll 1)$ . For given k, the growth rate increases with $\mu$ .

<!-- Source footnote, PDF p. 500 -->
† The flow described by (6) is a potential flow; that described by (7) has curl $v_{2}^{\prime} \neq 0$ . Thus the movement of the combustion products behind the perturbed front is rotational.

---

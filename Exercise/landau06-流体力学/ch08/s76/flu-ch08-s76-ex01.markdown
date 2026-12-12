## 题面

> [中文第 6 卷 · §76 · 第 1 题 · 原书 PDF 第 348 页 · TeX](../../../../ConvertedLatex%28CN%29/06Fluid%20Mechanics/chapters/ch08-ex-s76-problems.tex) / [英文第 6 卷 · §76 · 第 1 题 · 原书 PDF 第 306 页 · TeX](../../../../ConvertedLatex%28EN%29/06Fluid%20Mechanics/chapters/ch08-ex-s76-problems.tex)

一个声源在振动过程中体积保持不变。导出这种声源产生的偶极声辐射的互易关系。

## 解答

### 解题思路

体积不变使近区小球面上的净体积流量在所取近似下为零，因而互易积分中乘以常量声压的单极项消失。把另一个声源的声压在球心展开到一阶，剩下的压力梯度项可用接收点的流体速度表示。

### 两个声场的互易积分

比较同一静止介质中的两种单频声场。声场 $A$ 只在点 $A$ 有声源，声场 $B$ 只在点 $B$ 有声源，角频率均为 $\omega$。用 $p_A',p_B'$ 表示声压复振幅，用 $\boldsymbol v_A,\boldsymbol v_B$ 表示速度复振幅，时间因子均取 $\mathrm e^{-\mathrm i\omega t}$。线性动量方程给出
$$
\nabla p_j'=-\rho\dot{\boldsymbol v}_j
=\mathrm i\omega\rho\,\boldsymbol v_j,\qquad j=A,B.
$$
在无源区，两个压力场满足同一个线性声学方程。将各自的方程乘以另一声场的压力并相减，得到
$$
\nabla\cdot\left(
p_B'\frac{\nabla p_A'}{\rho}
-p_A'\frac{\nabla p_B'}{\rho}
\right)=0.
$$
这里两个声场直接相乘。积分区域挖去包围声源的小球，两个小球面记为 $C_A,C_B$。在相同的齐次边界条件下，外边界上的互易积分为零。对无界流体，两个场均为出射波，远球面上两项的主导径向导数同为相应声压乘以 $\mathrm i k$，也相互抵消。把两个小球面的面积矢量都取为从球心向外，便有
$$
J_A+J_B=0,\qquad
J_j=\oint_{C_j}
\left(p_B'\frac{\nabla p_A'}{\rho}
-p_A'\frac{\nabla p_B'}{\rho}\right)
\cdot\mathrm d\boldsymbol S.
$$

### 计算偶极项

取 $C_A$ 的半径 $a$ 大于声源尺寸，同时远小于波长以及声场 $B$ 在 $A$ 附近的变化尺度。近区可按不可压缩流动处理，源体积不变意味着 $\oint_{C_A}\boldsymbol v_A\cdot\mathrm d\boldsymbol S=0$。令 $\boldsymbol r$ 从 $A$ 指向球面，展开
$$
p_B'(\boldsymbol r)\simeq p_B'(A)
+\boldsymbol r\cdot\nabla p_B'(A).
$$
常数项 $p_B'(A)$ 乘以净流量，因而不贡献。保留其余主阶项并用动量方程代换 $\nabla p_B'(A)$，得到
$$
J_A\simeq \rho_A\dot{\boldsymbol v}_B(A)\cdot
\oint_{C_A}\left[
\frac{p_A'}{\rho}\,\mathrm d\boldsymbol S
-\boldsymbol r\left(\frac{\nabla p_A'}{\rho}\cdot\mathrm d\boldsymbol S\right)
\right],
$$
其中 $\rho_A$ 是 $A$ 附近的平衡密度。设 $\boldsymbol D_A$ 为按近区速度势 $\varphi_A=-\boldsymbol D_A\cdot\boldsymbol r/r^3$ 定义的偶极矢量。于是 $p_A'/\rho=\dot{\boldsymbol D}_A\cdot\boldsymbol r/r^3$。在小球面上令 $\boldsymbol n=\boldsymbol r/a$，将近区密度按局部常量处理，有
$$
\frac{p_A'}{\rho}=\frac{\dot{\boldsymbol D}_A\cdot\boldsymbol n}{a^2},
\qquad
\frac{\nabla p_A'}{\rho}\cdot\boldsymbol n
=-\frac{2\dot{\boldsymbol D}_A\cdot\boldsymbol n}{a^3}.
$$
代入 $\mathrm d\boldsymbol S=a^2\boldsymbol n\,\mathrm d\Omega$，括号内的积分等于
$$
3\int \boldsymbol n(\dot{\boldsymbol D}_A\cdot\boldsymbol n)\,\mathrm d\Omega
=4\pi\dot{\boldsymbol D}_A.
$$
因此 $J_A=-4\pi\omega^2\rho_A\,\boldsymbol v_B(A)\cdot\boldsymbol D_A$。在 $C_B$ 上，平滑场是 $p_A'$，偶极场是 $p_B'$，被积式的顺序相反，故 $J_B=4\pi\omega^2\rho_B\,\boldsymbol v_A(B)\cdot\boldsymbol D_B$。

### 互易关系

由 $J_A+J_B=0$ 得到
$$
\rho_A\,\boldsymbol v_B(A)\cdot\boldsymbol D_A
=\rho_B\,\boldsymbol v_A(B)\cdot\boldsymbol D_B.
$$
把两个源归一到相同的复偶极强度，即 $\boldsymbol D_A=D_0\boldsymbol n_A$、$\boldsymbol D_B=D_0\boldsymbol n_B$，其中 $\boldsymbol n_A,\boldsymbol n_B$ 为各自的振动方向，则
$$
\rho_A\,\boldsymbol v_B(A)\cdot\boldsymbol n_A
=\rho_B\,\boldsymbol v_A(B)\cdot\boldsymbol n_B.
$$
在均匀介质中，交换声源和接收点，同时交换发射与接收的方向，所测得的速度投影复振幅相等。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. In this case the integral

$$
\oint_ {C _ {A}} \mathbf {v} _ {A} \cdot \mathrm{d} \mathbf {f} = 0,\tag{1}
$$

and the next approximation must be taken in calculating the integrals in (76.3). To do so, we write, as far as the first-order terms,

$$
p _ {B} ^ {\prime} = p _ {B} ^ {\prime} (A) + \mathbf {r} \cdot \mathbf {g r a d} p _ {B} ^ {\prime},\tag{2}
$$

where $\mathbf{r}$ is the radius vector from $A$ . In the integral

$$
\oint_ {C _ {A}} \left(p _ {B} ^ {\prime} \frac {\operatorname{grad} p _ {A} ^ {\prime}}{\rho} - p _ {A} ^ {\prime} \frac {\operatorname{grad} p _ {B} ^ {\prime}}{\rho}\right) \cdot \mathrm{df},\tag{3}
$$

the two terms are now of the same order of magnitude. Substituting here for $p_B'$ from (2) and using (1), we get

$$
\oint_ {C _ {A}} \left\{(\mathbf {r} \cdot \operatorname{grad} p _ {B} ^ {\prime}) \frac {\operatorname{grad} p _ {A} ^ {\prime}}{\rho} - p _ {A} ^ {\prime} \frac {\operatorname{grad} p _ {B} ^ {\prime}}{\rho} \right\} \cdot \mathrm{df}.
$$

Next, we take the almost constant quantity $grad p'_{B} = -\rho \dot{v}_{B}$ outside the integral, replacing it by its value at A:

$$
\rho_ {A} \dot {\mathbf {v}} _ {B} (A) \cdot \oint_ {C _ {A}} \left\{\frac {p ^ {\prime} {} _ {A}}{\rho} \mathrm{d} \mathbf {f} - \mathbf {r} \left(\frac {\text { grad } p ^ {\prime} {} _ {A}}{\rho} \cdot \mathrm{d} \mathbf {f}\right) \right\},
$$

where $\rho_{A}$ is the density of the medium at the point $A$ . To calculate this integral, we notice that near a source the fluid can be supposed incompressible (see §74), and hence we can write for the pressure inside the small sphere $C_{A}$ , by (11.1), $\dot{p}_{A}^{\prime} = -\rho \dot{\phi} = \rho \hat{\mathbf{A}} \cdot \mathbf{r}/r^{3}$ . In a monochromatic wave $\dot{\nu} = -i\omega \nu$ , $\hat{\mathbf{A}} = -i\omega \mathbf{A}$ ; introducing also the unit vector $\mathbf{n}_{A}$ in the direction of the vector $\mathbf{A}$ for a source at $A$ , we find that the integral (3) is proportional to $\rho_{A}\mathbf{v}_{B}(A)\cdot \mathbf{n}_{A}$ . Similarly, the integral over the sphere $C_{B}$ is proportional to $-\rho_{B}\mathbf{v}_{A}(B)\cdot \mathbf{n}_{B}$ , with the same factor of proportionality. Equating the sum to zero, we find the required relation

$$
\rho_ {A} \mathbf {v} _ {B} (A) \cdot \mathbf {n} _ {A} = \rho_ {B} \mathbf {v} _ {A} (B) \cdot \mathbf {n} _ {B},
$$

which expresses the reciprocity principle for dipole emission of sound.

---

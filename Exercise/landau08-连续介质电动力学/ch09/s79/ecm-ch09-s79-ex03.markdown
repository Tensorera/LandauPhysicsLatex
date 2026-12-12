## 题面

> [中文第 8 卷 · §79 · 第 3 题 · 原书 PDF 第 354 页 · TeX](../../../../ConvertedLatex%28CN%29/08Electrodynamics%20of%20Continuous%20Media/chapters/ch09-ex-s79-problems.tex) / [英文第 8 卷 · §79 · 第 3 题 · 原书 PDF 第 285 页 · TeX](../../../../ConvertedLatex%28EN%29/08Electrodynamics%20of%20Continuous%20Media/chapters/ch09-ex-s79-problems.tex)

求无界、均匀磁化的单轴易轴型铁磁介质中静磁振动的色散关系。采用高斯单位制，无外加恒定磁场，磁导率取本节第 1 题由无耗散朗道–栗弗席兹方程得到的张量。

## 解答

### 解题思路

静磁近似下，动态磁场可以用一个标势表示。将平面波代入 $\nabla\cdot\mathbf B'=0$，即可得到波矢方向对横向磁导率的限制，再用磁导率的频率依赖求出色散关系。

### 静磁方程与波矢方向

取平衡磁化和易轴沿 $z$ 轴。对动态场使用静磁近似，忽略位移电流，且无自由电流，于是 $\nabla\times\mathbf H'=0$，可以写成 $\mathbf H'=-\nabla\psi$。介质均匀，故 $\nabla\cdot\mathbf B'=0$ 给出

$$
\mu_{ik}(\omega)\partial_i\partial_k\psi=0.
$$

反对称分量 $\mu_{xy}=-\mu_{yx}$ 与对称的混合偏导数相乘后相消。用 $\mu_{xx}=\mu_{yy}=\mu(\omega)$、$\mu_{zz}=1$，得到

$$
\mu(\omega)(\partial_x^2+\partial_y^2)\psi+\partial_z^2\psi=0.
$$

代入平面波 $\psi=\psi_0 e^{\mathrm i(\mathbf k\cdot\mathbf r-\omega t)}$。若 $\psi_0\ne 0$，记 $k_\perp^2=k_x^2+k_y^2$，$\theta$ 为 $\mathbf k$ 与 $z$ 轴的夹角，则对于 $k_\perp\ne0$，

$$
\mu(\omega)k_\perp^2+k_z^2=0,
\qquad
\mu(\omega)=-\cot^2\theta.
$$

### 代入动态磁导率

无界的均匀平衡态没有宏观退磁场，加上无外场，故 $H_0=0$。设 $\omega_M=\gamma\beta M$，其中 $M$ 是平衡磁化强度，$\gamma$ 是旋磁系数，$\beta>0$ 是各向异性系数。第 1 题给出

$$
\mu(\omega)=1-\frac{4\pi}{\beta}
\frac{\omega_M^2}{\omega^2-\omega_M^2}.
$$

结合 $\mu(\omega)=-\cot^2\theta$ 和 $1+\cot^2\theta=1/\sin^2\theta$，得到

$$
\frac{\omega^2-\omega_M^2}{\omega_M^2}
=\frac{4\pi}{\beta}\sin^2\theta.
$$

因此正频率为

$$
\boxed{
\omega(\theta)
=\gamma M\sqrt{\beta\bigl(\beta+4\pi\sin^2\theta\bigr)}.
}
$$

中英材料所列的末式都在根号内漏了一个因子 $\beta$。上面的代入给出 $\omega^2=\omega_M^2(1+4\pi\sin^2\theta/\beta)$，也保证沿易轴的极限频率为 $\omega_M=\gamma\beta M$。

### 平行传播与长波极限

若 $\mathbf k$ 严格平行于易轴，磁化扰动在一阶下垂直于 $\mathbf k$，故 $\mathbf k\cdot\mathbf M'=0$。此时动态磁场可为零，标势方程中假定 $\psi_0\ne0$ 的步骤不适用。磁化仍可在各向异性场中自由进动，其频率为 $\omega_M$，与上述色散关系的 $\theta\to0$ 极限一致。

在这一静磁模型中，频率只依赖波矢方向。沿固定方向取 $|\mathbf k|\to0$ 时，交换作用带来的波数修正消失，所得结果即为相应方向的自旋波长波极限。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. With the tensor $\mu_{ik}$ from (1), equation (79.6) becomes

$$
\mu \left(\frac {\partial^ {2} \psi}{\partial x ^ {2}} + \frac {\partial^ {2} \psi}{\partial y ^ {2}}\right) + \frac {\partial^ {2} \psi}{\partial z ^ {2}} = 0.\tag{2}
$$

Putting $\psi \propto e^{\mathbf{k}\cdot \mathbf{T}}$ , we find $\mu (\omega) = -\cot^2\theta$ , where $\theta$ is the angle between $\mathbf{k}$ and the easy-magnetization axis (the $z$ -axis). With $\mu (\omega)$ from (1) ( $\mathfrak{H} = 0$ ), the oscillation frequency is

$$
\omega = \gamma M (\beta + 4 \pi \sin^ {2} \theta) ^ {\frac {1}{2}}.
$$

This depends only on the direction of the wave vector, not on its magnitude. The result agrees, as it should, with the limit (as $k \to 0$ ) of the dispersion relation for spin waves in a ferromagnet; see SP 2, §70.

<!-- Source footnote, PDF p. 285 -->
† In Problems 2–4 the permeability of the substance is assumed to be given by the equations (1).

---

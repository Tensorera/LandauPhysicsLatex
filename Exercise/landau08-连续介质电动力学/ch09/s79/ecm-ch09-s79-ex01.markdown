## 题面

> [中文第 8 卷 · §79 · 第 1 题 · 原书 PDF 第 352 页 · TeX](../../../../ConvertedLatex%28CN%29/08Electrodynamics%20of%20Continuous%20Media/chapters/ch09-ex-s79-problems.tex) / [英文第 8 卷 · §79 · 第 1 题 · 原书 PDF 第 284 页 · TeX](../../../../ConvertedLatex%28EN%29/08Electrodynamics%20of%20Continuous%20Media/chapters/ch09-ex-s79-problems.tex)

在无耗散的宏观磁矩运动方程，即朗道–栗弗席兹方程的框架内，求均匀磁化的单轴易轴型铁磁体的磁导率张量。采用高斯单位制。恒定磁场可取沿易磁化轴，交变小磁场可以有任意方向。这一取向也用于后续习题。（朗道、栗弗席兹，1935 年）

## 解答

### 解题思路

进动方程保持磁化强度的大小，因此线性响应由两个横向分量决定。先在沿易轴的平衡态附近写出这两个分量的耦合方程，再由 $\mathbf B'=\mathbf H'+4\pi\mathbf M'$ 将磁化响应换算成磁导率。

### 线性化磁化进动方程

取易磁化轴为 $z$ 轴。设 $\beta>0$ 为各向异性系数，$\gamma=g|e|/(2mc)>0$ 为本题约定的旋磁系数，其中 $g$ 为 $g$ 因子，$|e|$ 和 $m$ 分别为电子电荷的绝对值和电子质量。无耗散的进动方程为

$$
\dot{\mathbf M}
=\gamma\bigl(\mathbf H+\beta M_z\hat{\mathbf z}\bigr)
\times\mathbf M.
$$

写 $\mathbf H=H_0\hat{\mathbf z}+\mathbf H'$，$\mathbf M=M\hat{\mathbf z}+\mathbf M'$。由于 $\mathbf M\cdot\dot{\mathbf M}=0$，磁化强度的大小保持固定，故 $M_z'=0$ 到一阶成立。又因 $H_z'\hat{\mathbf z}$ 与平衡磁化平行，$H_z'$ 在一阶下不产生力矩。

取时间因子 $e^{-\mathrm i\omega t}$，定义

$$
\omega_M=\gamma\beta M,\qquad
\omega_H=\gamma H_0,\qquad
\omega_0=\omega_M+\omega_H.
$$

保留一阶项，得到

$$
\begin{aligned}
-\mathrm i\omega M_x'&=-\omega_0 M_y'+\gamma M H_y',\\
-\mathrm i\omega M_y'&=\omega_0 M_x'-\gamma M H_x'.
\end{aligned}
$$

### 磁化率与磁导率张量

横向方程组的行列式为 $\omega_0^2-\omega^2$。解得

$$
\begin{pmatrix} M_x'\\ M_y'\end{pmatrix}
=\frac{\gamma M}{\omega_0^2-\omega^2}
\begin{pmatrix}
\omega_0&-\mathrm i\omega\\
\mathrm i\omega&\omega_0
\end{pmatrix}
\begin{pmatrix} H_x'\\ H_y'\end{pmatrix}.
$$

定义 $M_i'=\chi_{ik}H_k'$、$B_i'=\mu_{ik}H_k'$。在高斯单位制中 $\mu_{ik}=\delta_{ik}+4\pi\chi_{ik}$，因此

$$
\boxed{
(\mu_{ik})=
\begin{pmatrix}
\mu&\mathrm i G&0\\
-\mathrm i G&\mu&0\\
0&0&1
\end{pmatrix},
\qquad
\begin{aligned}
\mu&=1-\frac{4\pi}{\beta}
\frac{\omega_M\omega_0}{\omega^2-\omega_0^2},\\
G&=\frac{4\pi}{\beta}
\frac{\omega\omega_M}{\omega^2-\omega_0^2}.
\end{aligned}
}
$$

英文材料把横向对角元的首项识成了 $\mathrm i$，由 $\mu_{ik}=\delta_{ik}+4\pi\chi_{ik}$ 可知应为 $1$。在静态极限，横向磁化率为 $M/(H_0+\beta M)$，与微小横场使磁化方向偏转的结果一致。反对称的横向分量使两种圆偏振具有不同的磁响应，体现了介质的旋磁性。无耗散模型的响应在 $\omega^2=\omega_0^2$ 处有极点。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. The equation of motion of the magnetization in a ferromagnet is

$$
\dot {\mathbf {M}} = \gamma (\mathbf {H} + \beta M _ {z} v) \times \mathbf {M}.
$$

where $\gamma = g|e| / 2mc$ ( $g$ being the gyromagnetic ratio), $\beta > 0$ the anisotropy coefficient, and $v$ a unit vector along the axis of easy magnetization (the $z$ -axis). We write $\mathbf{H} = \mathbf{H}_0 + \mathbf{H}'$ , where $\mathbf{H}'$ is a small variable field in any direction, and $\mathbf{H}_0$ a constant field which we take to be along the $z$ -axis. The transverse magnetization $M_x, M_y$ due

<!-- Source PDF p. 285 -->

to $\mathbf{H}'$ is also small; $M_{z} \cong M = \text{constant}$ . Neglecting second-order small quantities, we find the equations

$$
\begin{array}{r} - i \omega M _ {x} = - \gamma (H _ {0} + \beta M) M _ {y} + \gamma M H _ {y} ^ {\prime}, \\ - i \omega M _ {y} = \gamma (H _ {0} + \beta M) M _ {x} - \gamma M H _ {x} ^ {\prime}. \end{array}
$$

On determining $M_{x}$ and $M_{y}$ from these equations, we find the susceptibility (as the coefficients in the relations $M^{\prime}_{i} = \chi_{ik}H^{\prime}_{k}$ ), and hence the permeability

$$
\left. \begin{array}{l} \mu_ {x x} = \mu_ {y y} = i - \frac {4 \pi}{\beta} \frac {\omega_ {M} (\omega_ {M} + \omega_ {H})}{\omega^ {2} - (\omega_ {M} + \omega_ {H}) ^ {2}} \equiv \mu , \mu_ {z z} = 1, \\ \mu_ {x y} = - \mu_ {y x} = i \frac {4 \pi}{\beta} \frac {\omega \omega_ {M}}{\omega^ {2} - (\omega_ {M} + \omega_ {H}) ^ {2}}, \mu_ {x z} = \mu_ {y z} = 0, \end{array} \right\}\tag{1}
$$

where $\omega_{M} = \gamma \beta M$ , $\omega_{H} = \gamma H_{0}$ . A ferromagnetic medium is thus gyrotropic, in the sense defined in §101.

<!-- Source footnote, PDF p. 284 -->
† This field is used here with a view to applying the results in the subsequent Problems.

---

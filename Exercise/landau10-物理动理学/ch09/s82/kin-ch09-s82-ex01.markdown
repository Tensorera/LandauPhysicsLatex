## 题面

> [中文第 10 卷 · §82 · 第 1 题 · 原书 PDF 第 339 页 · TeX](../../../../ConvertedLatex%28CN%29/10Physical%20Kinetics/chapters/ch09-ex-s82-problems.tex) / [英文第 10 卷 · §82 · 第 1 题 · 原书 PDF 第 361 页 · TeX](../../../../ConvertedLatex%28EN%29/10Physical%20Kinetics/chapters/ch09-ex-s82-problems.tex)

计算低温下具有闭合费米面的金属的温差电系数 $\alpha$。忽略倒逆过程（Umklapp 过程）。按立方对称晶体求标量系数，取 $\hbar=k_{\mathrm B}=1$，记电子电荷为 $-e$，其中 $e>0$。开路时采用 $e\boldsymbol E=\alpha\nabla T$ 的符号约定。

## 解答

### 解题思路

开路电场可由电子和声子的总准动量平衡求出。先分别取两条动理方程的准动量矩，利用正常碰撞的守恒律消去碰撞积分，再计算电场项以及电子、声子各自的温度梯度项。

### 总准动量平衡

记电子能量和速度为 $\varepsilon$、$\boldsymbol v=\partial\varepsilon/\partial\boldsymbol p$，平衡分布为 $n_0=(e^{(\varepsilon-\mu)/T}+1)^{-1}$，其中 $\mu$ 是化学势。声子能量、群速度和平衡分布分别为 $\omega$、$\boldsymbol u=\partial\omega/\partial\boldsymbol k$ 和 $N_0=(e^{\omega/T}-1)^{-1}$。声子的温度梯度项可以改写为

$$
\boldsymbol u\,\frac{\partial N_0}{\partial T}
=-\frac{\omega}{T}\frac{\partial N_0}{\partial\boldsymbol k}.
$$

所以电子和声子的线性化动理方程为

$$
\begin{aligned}
-e\boldsymbol E\cdot\frac{\partial n_0}{\partial\boldsymbol p}
-\frac{\varepsilon-\mu}{T}
\frac{\partial n_0}{\partial\varepsilon}\,
\boldsymbol v\cdot\nabla T&=C_{\mathrm{e,ph}},\\
-\frac{\omega}{T}
\frac{\partial N_0}{\partial\boldsymbol k}\cdot\nabla T
&=C_{\mathrm{ph,e}},
\end{aligned}
$$

其中 $C_{\mathrm{e,ph}}$、$C_{\mathrm{ph,e}}$ 为相应的电子—声子碰撞积分。先把两式分别乘以 $\boldsymbol p$、$\boldsymbol k$，再用 $\mathrm d\Gamma_{\mathrm e}=2\,\mathrm d^3p/(2\pi)^3$ 和 $\mathrm d\Gamma_{\mathrm{ph}}=\mathrm d^3k/(2\pi)^3$ 积分。电子测度中的 $2$ 是自旋简并度，以下电子和声子积分分别对相关能带和声子支求和。由于没有倒逆过程，碰撞项给出的准动量转移相互抵消。立方对称性使二阶张量积分等于其迹的三分之一乘单位张量，于是

$$
\begin{aligned}
0={}&
e\int \boldsymbol p\left(\boldsymbol E\cdot
\frac{\partial n_0}{\partial\boldsymbol p}\right)\mathrm d\Gamma_{\mathrm e}\\
&+\frac{\nabla T}{3}\int\frac{\varepsilon-\mu}{T}
\frac{\partial n_0}{\partial\varepsilon}\,
\boldsymbol v\cdot\boldsymbol p\,\mathrm d\Gamma_{\mathrm e}\\
&+\frac{\nabla T}{3T}\int\omega\,
\boldsymbol k\cdot\frac{\partial N_0}{\partial\boldsymbol k}\,
\mathrm d\Gamma_{\mathrm{ph}} .
\end{aligned}
$$

### 电场项与电子温度梯度项

对每个电子型闭合口袋，可在口袋之外取积分边界，此处 $n_0$ 可视为零。对空穴型口袋，取趋于零的空穴分布 $1-n_0$ 来分部积分，且 $\partial_{\boldsymbol p}n_0=-\partial_{\boldsymbol p}(1-n_0)$。因此

$$
\int p_i\frac{\partial n_0}{\partial p_j}\,\mathrm d\Gamma_{\mathrm e}
=-\delta_{ij}(N_{\mathrm e}-N_{\mathrm h}),
$$

其中 $N_{\mathrm e}$ 和 $N_{\mathrm h}$ 分别是电子型和空穴型口袋的载流子数密度，均含自旋简并度。电场项于是为 $-e\boldsymbol E(N_{\mathrm e}-N_{\mathrm h})$。

为计算电子温度梯度项，定义包含自旋简并度的等能面积分

$$
F(\varepsilon)=2\int_{\varepsilon(\boldsymbol p)=\varepsilon}
\boldsymbol v\cdot\boldsymbol p\,\frac{\mathrm dS}{v(2\pi)^3},
\qquad v=|\boldsymbol v|.
$$

其中利用了 $\mathrm d^3p=\mathrm dS\,\mathrm d\varepsilon/v$。在 $\varepsilon=\mu$ 附近展开 $F$。由于 $-\partial n_0/\partial\varepsilon$ 关于 $\varepsilon-\mu$ 为偶函数，常数项乘上 $\varepsilon-\mu$ 后积分为零。用二阶矩 $\int(\varepsilon-\mu)^2(-\partial n_0/\partial\varepsilon)\,\mathrm d\varepsilon=\pi^2T^2/3$，得到

$$
\frac13\int\frac{\varepsilon-\mu}{T}
\frac{\partial n_0}{\partial\varepsilon}F(\varepsilon)\,\mathrm d\varepsilon
=-AT+O(T^3),
\qquad
A=\frac{\pi^2}{9}F'(\varepsilon_{\mathrm F}),
$$

其中 $\varepsilon_{\mathrm F}$ 是零温费米能。按题给动理方程的计数，若把 $F$ 写成单自旋积分，则 $A$ 的前因子应为 $2\pi^2/9$。所附中英文里的 $A$ 都写成 $\pi^2/9$ 乘表面导数，只有在表面积分本身已包含两种自旋时才与前面的相空间测度一致。

### 声子温度梯度项与开路结果

对声子项分部积分。低温下倒易格胞边界上的声子占据数指数小，且 $\nabla_{\boldsymbol k}\cdot(\omega\boldsymbol k)=3\omega+\boldsymbol k\cdot\boldsymbol u$，因此该项等于

$$
-\frac{\nabla T}{3T}\sum_{\lambda=1}^3
\int N_0\left(3\omega_\lambda+\boldsymbol k\cdot\boldsymbol u_\lambda\right)
\frac{\mathrm d^3k}{(2\pi)^3}.
$$

长波声学支满足 $\omega_\lambda=s_\lambda(\hat{\boldsymbol k})k$。这里 $\lambda$ 标记三个声学支，$\hat{\boldsymbol k}=\boldsymbol k/k$，$s_\lambda$ 是该方向的相速。定义 $\kappa_\lambda=k/\omega_\lambda=1/s_\lambda$。色散对 $\boldsymbol k$ 是一次齐次函数，故 $\boldsymbol k\cdot\boldsymbol u_\lambda=\omega_\lambda$，即使群速度与波矢不平行也成立。此外，在固定方向上有 $k^2\mathrm dk=\kappa_\lambda^3\omega_\lambda^2\mathrm d\omega_\lambda$。利用 $\int_0^\infty y^3/(e^y-1)\,\mathrm dy=\pi^4/15$，声子项的首项为 $-BT^3\nabla T$，其中

$$
B=\frac{4\pi^4}{45}\sum_{\lambda=1}^3
\int\frac{\mathrm d\Omega_{\hat{\boldsymbol k}}}{(2\pi)^3}\,
\frac{1}{s_\lambda(\hat{\boldsymbol k})^3}.
$$

材料中 $B$ 的角积分写了 $\kappa^2$。由径向体积元可知应为 $\kappa^3$。分部积分给出的角因子是 $1+\boldsymbol k\cdot\boldsymbol u/(3\omega)$，对线性色散等于 $4/3$。

将三项相加，分别保留电子项与声子项的低温首项，便得

$$
-e\boldsymbol E(N_{\mathrm e}-N_{\mathrm h})
=(AT+BT^3)\nabla T,
\qquad
\boxed{\alpha\simeq\frac{AT+BT^3}{N_{\mathrm h}-N_{\mathrm e}}.}
$$

这里 $BT^3$ 是声子拖曳的首项。若要得到 $\alpha$ 的完整三次阶展开，还须保留电子积分及化学势随温度变化给出的同阶修正。

正常碰撞允许在解中叠加电子和声子的共同漂移，因为总准动量在碰撞中守恒。共同漂移速度为 $\boldsymbol w$ 时，电子分布的附加项为 $-(\boldsymbol p\cdot\boldsymbol w)\,\partial n_0/\partial\varepsilon$，由前面的分部积分可得其电流为 $-e(N_{\mathrm e}-N_{\mathrm h})\boldsymbol w$。因此未补偿金属可以选取 $\boldsymbol w$ 使总电流为零。完全补偿时 $N_{\mathrm e}=N_{\mathrm h}$，电场项和共同漂移电流同时消失。若温度梯度仍提供非零净准动量驱动，严格忽略倒逆过程的模型便没有稳态开路解，式中的发散正反映了这一点。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. The electron transport equation is

$$
- e \mathbf {E} \cdot \frac {\partial n _ {0}}{\partial p} - \frac {\epsilon - \mu}{T} \frac {\partial n _ {0}}{\partial \epsilon} \mathbf {v}, \nabla T = C _ {e, p h} (n).\tag{1}
$$

The phonon transport equation may be written

$$
- \frac {\omega}{T} \frac {\partial N _ {0}}{\partial \mathbf {k}} \cdot \nabla T = C _ {\mathrm{ph}, e} (N),\tag{2}
$$

since

$$
\mathbf {u} \frac {\partial N _ {0}}{\partial T} = - \frac {\omega}{T} \frac {\partial N _ {0}}{\partial \omega} \mathbf {u} = - \frac {\omega}{T} \frac {\partial N _ {0}}{\partial \mathbf {k}}.
$$

Multiplying equations (1) and (2) by p and k respectively, and integrating them over $2d^{3}pl(2\pi)^{3}$ and $d^{3}kl(2\pi)^{3}$ respectively, we add them term by term; the right-hand side is zero, by the conservation of the total quasi-momentum of electrons and phonons in the absence of Umklapp processes. The result is

$$
\int \epsilon {\bf E} \cdot \frac {\partial n _ {0}}{\partial p} p \frac {2 d ^ {3} p}{(2 \pi) ^ {3}} + \frac {1}{3} \nabla T \int \frac {\epsilon - \mu}{T} \frac {\partial n _ {0}}{\partial \epsilon} {\bf v} \cdot p \frac {2 d ^ {3} p}{(2 \pi) ^ {3}} + \frac {1}{3} \nabla T \int \frac {\omega}{T} \left(\frac {\partial N _ {0}}{\partial {\bf k}} \cdot {\bf k}\right) \frac {d ^ {3} k}{(2 \pi) ^ {2}} = 0;\tag{3}
$$

the second and third integrals are written on the assumption that the crystal has cubic symmetry.

The first integral in (3) is transformed as in the derivation of (81.4), and gives $-e\mathbf{E}(N_e - N_h)$ . The second integral is calculated as in the derivation of (78.12), and is $-AT\nabla T$ , where

$$
A = \frac {\pi^ {2}}{9} \left[ \frac {\partial}{\partial \epsilon} \int \mathbf {v} \cdot \mathbf {p} \frac {d S}{v (2 \pi) ^ {3}} \right] _ {\epsilon = \epsilon_ {F}};
$$

the integral is taken over a surface of constant energy $\epsilon$ . The third integral, after integration by parts, becomes

$$
- \frac {\nabla T}{3 T} \int N _ {0} (3 \omega + \mathbf {k}, \mathbf {u}) \frac {d ^ {3} \mathbf {k}}{(2 \pi) ^ {3}}:
$$

the integral over the faces of the reciprocal lattice cell is zero, because of the rapid decrease of $N_{0}$ with increasing $\omega$ at low temperatures. For long-wavelength acoustic phonons (the only ones that are important at low temperatures), the velocity u and the ratio $k = k/\omega$ depend only on the directions of k, not on $\omega$ . Using for the integral with respect to $\omega$ the usual expression, we find that the third integral in (3) is -BT $^{WT}$ , where

$$
B = \frac {\pi^ {4}}{1 5} \sum \int (1 + \frac {1}{2} \kappa , u) \kappa^ {2} \frac {d c _ {u}}{(2 \pi) ^ {3}},
$$

and the summation is over the three acoustic branches of the phonon spectrum.

Equation (3) thus becomes

$$
- \epsilon \mathbf {E} (N _ {e} - N _ {b}) = \nabla T (A T + B T ^ {3}).
$$

<!-- Source PDF p. 362 -->

Comparison with (78.1) (for j=0) gives the thermoelectric coefficient

$$
\alpha = (A T + B T ^ {1}) / (N _ {h} - N _ {e}).\tag{4}
$$

The condition $j = 0$ can be met by means of a suitably chosen term of the form (81.1) in the solution of the transport equation. In accordance with the discussion in §81, the expression (4) is finite for an uncompensated metal, but becomes infinite when $N_{e} = N_{b}$ .

---

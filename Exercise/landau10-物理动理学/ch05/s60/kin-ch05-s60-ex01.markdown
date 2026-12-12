## 题面

> [中文第 10 卷 · §60 · 第 1 题 · 原书 PDF 第 258 页 · TeX](../../../../ConvertedLatex%28CN%29/10Physical%20Kinetics/chapters/ch05-ex-s60-problems.tex) / [英文第 10 卷 · §60 · 第 1 题 · 原书 PDF 第 272 页 · TeX](../../../../ConvertedLatex%28EN%29/10Physical%20Kinetics/chapters/ch05-ex-s60-problems.tex)

在漂移近似下，确定等离子体的霍尔系数 $\mathcal R$ 和横向电导率 $\sigma_\perp$。（С. Т. Беляев，1955）

## 解答

### 解题思路

令电场和温度梯度为零，只保留电子密度梯度。密度梯度产生两个方向不同的电流分量：垂直于梯度的分量给出霍尔系数，沿横向梯度的分量由碰撞引起的电子扩散决定。求扩散系数时，以碰撞距离相对于电子回旋半径的大小来区分两类碰撞。

### 由密度梯度求输运系数

采用高斯单位制，温度以能量为单位。记电子电荷为 $-e$，离子电荷为 $ze$，电子、离子数密度分别为 $N_e,N_i$，质量分别为 $m,M$。令 $\boldsymbol b=\boldsymbol B/B$，并记 $\nabla_\perp N_e=\nabla N_e-\boldsymbol b(\boldsymbol b\cdot\nabla N_e)$。

对局部麦克斯韦分布，等温电子的压力为 $p_e=N_eT$。电子压力梯度产生横向抗磁电流 $c\,\boldsymbol b\times\nabla p_e/B$。碰撞使电子以粒子通量 $-D_\perp\nabla_\perp N_e$ 扩散，乘上电子电荷 $-e$ 即得扩散电流。因此在无电场时，

$$
\boldsymbol j_\perp
=\frac{cT}{B}\boldsymbol b\times\nabla N_e
+eD_\perp\nabla_\perp N_e.
$$

电场与等温压力梯度在电子受力方程中通过同一个组合出现。令

$$
\boldsymbol{\mathcal E}_\perp
=\boldsymbol E_\perp+\frac{T}{eN_e}\nabla_\perp N_e.
$$

把上面的电流写成对 $\boldsymbol{\mathcal E}_\perp$ 的响应，并求逆，得到

$$
\begin{aligned}
\boldsymbol j_\perp
&=A\boldsymbol{\mathcal E}_\perp
+H\boldsymbol b\times\boldsymbol{\mathcal E}_\perp,
&
A&=\frac{e^2N_eD_\perp}{T},
&
H&=\frac{eN_ec}{B},\\
\boldsymbol{\mathcal E}_\perp
&=\frac{A}{A^2+H^2}\boldsymbol j_\perp
-\frac{H}{A^2+H^2}\boldsymbol b\times\boldsymbol j_\perp .
\end{aligned}
$$

若把霍尔项写成 $\mathcal R\,\boldsymbol B\times\boldsymbol j$，并以 $1/\sigma_\perp$ 表示横向电阻率，那么在 $A\ll H$ 的强磁场近似下，

$$
\boxed{
\mathcal R=-\frac{1}{eN_ec},
\qquad
\sigma_\perp=\frac{T}{e^2N_e\mathcal R^2B^2D_\perp}
=\frac{TN_ec^2}{B^2D_\perp}.
}
$$

若将霍尔项写成 $\mathcal R\,\boldsymbol j\times\boldsymbol B$，则 $\mathcal R=+1/(eN_ec)$。上式中的 $\sigma_\perp$ 是从电阻率关系定义的。直接在电导张量中乘以 $\boldsymbol{\mathcal E}_\perp$ 的对角系数是 $A=e^2N_eD_\perp/T$。

### 范围Ⅰ的扩散贡献

记 $\omega_{Be}=eB/(mc)$，$v_{Te}=\sqrt{T/m}$，$R_{Be}\sim v_{Te}/\omega_{Be}$，并用 $a$ 表示库仑相互作用的屏蔽尺度。一次短程碰撞使电子速度改变 $\Delta\boldsymbol v$，相应的回旋中心横向跳跃满足

$$
|\Delta\boldsymbol R_\perp|^2
=\frac{|\Delta\boldsymbol v_\perp|^2}{\omega_{Be}^2}.
$$

对各向同性的入射速度方向平均，$\overline{|\Delta\boldsymbol v_\perp|^2}$ 等于总速度改变量平方的 $2/3$。忽略重离子反冲时，若散射角为 $\chi$，则 $|\Delta\boldsymbol v|^2=2v^2(1-\cos\chi)$。以 $N_i v\,d\sigma$ 计入每单位时间的碰撞次数，再用二维随机游走关系 $d\langle|\Delta\boldsymbol R_\perp|^2\rangle/dt=4D_\perp$，有

$$
D_\perp^{\mathrm I}
=\frac{N_i}{3\omega_{Be}^2}\,
\overline{v^3\sigma_t(v)},
\qquad
\sigma_t(v)=\int(1-\cos\chi)\,d\sigma .
$$

经典库仑散射在对数精度下给出 $\sigma_t(v)\simeq 4\pi(ze^2/mv^2)^2\ln\Lambda_{\mathrm I}$。在 $R_{Be}\ll a$ 时，范围Ⅰ的碰撞参数上限为 $R_{Be}$，下限约为 $ze^2/(mv_{Te}^2)$。由麦克斯韦分布的平均值 $\overline{1/v}=\sqrt{2m/(\pi T)}$ 得

$$
\boxed{
D_\perp^{\mathrm I}
=\frac{4\sqrt{2\pi m}\,z^2e^2c^2N_i}{3\sqrt T\,B^2}
\ln\frac{m v_{Te}^3}{ze^2\omega_{Be}}.
}
$$

这里假定上下限之间有足够宽的区间，可以采用库仑对数近似。

### 范围Ⅱ的扩散贡献

在 $R_{Be}\ll\rho\ll a$ 的碰撞参数区间，电子在经过离子时已绕磁场旋转多周，应计算整个回旋中心的漂移。若碰撞过程中可把离子视为静止，电子以平行速率 $|v_\parallel|$ 掠过离子，库仑力横向分量的时间积分大小为 $2ze^2/(\rho|v_\parallel|)$。乘以力漂移系数 $c/(eB)$，得到跳跃大小 $2zec/(B\rho |v_\parallel|)$。于是

$$
\begin{aligned}
D_\perp^{\mathrm{II}}
&=\frac{N_i}{4}\,
\overline{\int_{R_{Be}}^a
2\pi\rho\,d\rho\,|v_\parallel|
\left(\frac{2zec}{B\rho|v_\parallel|}\right)^2}\\
&=\frac{2\pi z^2e^2c^2N_i}{B^2}
\ln\frac{a}{R_{Be}}\,
\overline{\frac{1}{|v_\parallel|}} .
\end{aligned}
$$

一维麦克斯韦平均在 $v_\parallel=0$ 处有对数发散，说明把离子视为静止并沿未扰动轨道积分的近似对极慢电子会失效。若相关机制给出的低速截断为 $v_{\min}$，则

$$
\overline{\frac{1}{|v_\parallel|}}
\simeq
2\sqrt{\frac{m}{2\pi T}}\,
\ln\frac{v_{Te}}{v_{\min}}.
$$

例如，若由离子的热运动截断，且电子与离子具有共同温度 $T$，则 $v_{\min}\sim v_{Ti}=\sqrt{T/M}$，故

$$
\boxed{
D_\perp^{\mathrm{II}}
=\frac{\sqrt{2\pi m}\,z^2e^2c^2N_i}{\sqrt T\,B^2}
\ln\frac{M}{m}\,\ln\frac{a}{R_{Be}}.
}
$$

将存在的各范围贡献相加后代入 $\sigma_\perp$。若反过来满足条件（59.10），即 $a\ll R_{Be}$，则没有范围Ⅱ。此时范围Ⅰ的上限改为屏蔽尺度 $a$，用通常的库仑对数 $\ln\Lambda$ 代替上式中的碰撞对数。在准中性条件 $N_e=zN_i$ 下，这给出

$$
\sigma_\perp
=\frac{3T^{3/2}}{4\sqrt{2\pi m}\,ze^2\ln\Lambda},
$$

即相应的通常库仑碰撞结果。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. Considering a plasma with an electron density gradient (but with no electric field or temperature gradient), we assume the distribution function $f$ , Maxwellian in (60.16) and (60.21), obtaining

$$
\mathbf {j} = (c T / B) \mathbf {b} \times \nabla N _ {e} + e D _ {1} \nabla_ {1} N _ {e},
$$

the transverse diffusion coefficient being

$$
D = \frac {1}{4} N \overline {{\langle (\Delta R _ {1}) ^ {2} \rangle}},
$$

where the bar denotes averaging over the Maxwellian distribution of the electrons. On comparing with the general expression (58.13), we find in the first approximation with respect to $1/B$ the previous expression (59.8) for $\mathcal{R}$ . In the next approximation,

$$
\sigma_ {z} = T \hbar e ^ {2} N _ {c} \mathcal {R} B ^ {2} D _ {z}.\tag{1}
$$

In range II (see (60.17)), we take $(\Delta R_{1})^{2}$ from (60.34). With logarithmic accuracy,

$$
\begin{array}{r l} \widehat {| v | ^ {- 1}} & = (m / 2 \pi T) ^ {n / 2} \int_ {- x} ^ {x} \exp (- m v _ {1} ^ {2} / 2 T) d v _ {3} / | v _ {1} | \\ & = 2 (m / 2 \pi T) ^ {n / 2} \log (v _ {T e} / v _ {\infty}), \end{array}
$$

where $v_{mn}$ is determined by one of the mechanisms mentioned at the end of the section. For example, putting $v_{mn} - v_{Tn}$ we find

$$
D _ {z} ^ {0 1} = [ (2 \pi m) ^ {1 / 2} z ^ {2} e ^ {2} c ^ {2} N _ {d} / T ^ {- 1 / 2} B ^ {2} ] \log (M / m) \log (a / r _ {\mathrm{Be}}).\tag{2}
$$

<!-- Source PDF p. 273 -->

Similarly, taking $\langle (\Delta R_1)^2\rangle$ from (60.27), we find the contribution to the diffusion coefficient from range 1:

$$
D _ {1} ^ {1} = [ 4 (2 \pi m) ^ {1 / 2} z ^ {2} e ^ {2} c ^ {2} N _ {i} / 3 T ^ {1 / 2} B ^ {2} ] \log (m v _ {r e} ^ {1} / z e ^ {2} \omega_ {b r}).\tag{3}
$$

If the inequality (59.10) opposite to (60.1) is assumed to be satisfied, then range II does not exist, and the logarithm in (3) is replaced by its ordinary Coulomb value (41.10). Then substitution of (3) in (1) gives formula (59.15) for $\alpha$ .

---

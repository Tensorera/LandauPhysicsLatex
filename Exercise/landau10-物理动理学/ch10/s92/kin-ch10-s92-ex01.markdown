## 题面

> [中文第 10 卷 · §92 · 第 1 题 · 原书 PDF 第 381 页 · TeX](../../../../ConvertedLatex%28CN%29/10Physical%20Kinetics/chapters/ch10-ex-s92-problems.tex) / [英文第 10 卷 · §92 · 第 1 题 · 原书 PDF 第 409 页 · TeX](../../../../ConvertedLatex%28EN%29/10Physical%20Kinetics/chapters/ch10-ex-s92-problems.tex)

求液体中声子气体处于均匀定态时的格林函数。

## 解答

### 解题思路

把液体的密度涨落展开为声子的产生和湮灭算符，先计算两种算符次序下的密度关联函数。均匀性和定态性使关联函数只依赖时空坐标之差，再按时间先后组合这两个关联函数，就能得到时序和反时序格林函数。

### 密度涨落与两种非时序格林函数

采用无相互作用的声子近似，取 $\hbar=1$。设 $\rho_0$ 为液体的未扰动密度，$u$ 为声速，$V$ 为归一化体积。记 $k=|\boldsymbol k|$，声子频率为 $\Omega_k=uk$。厄米的密度涨落算符为

$$
\hat\rho'(t,\boldsymbol r)
=\sum_{\boldsymbol k}\mathrm i
\left(\frac{\rho_0 k}{2uV}\right)^{1/2}
\left[
\hat c_{\boldsymbol k}e^{\mathrm i(\boldsymbol k\cdot\boldsymbol r-\Omega_k t)}
-\hat c_{\boldsymbol k}^{\dagger}e^{-\mathrm i(\boldsymbol k\cdot\boldsymbol r-\Omega_k t)}
\right].
$$

令 $t=t_1-t_2$、$\boldsymbol r=\boldsymbol r_1-\boldsymbol r_2$，以 $\hat\rho'_j$ 表示点 $j$ 处的密度涨落。沿用本节的指标约定，

$$
\mathrm iD^{(0)+-}_{12}=\langle\hat\rho'_1\hat\rho'_2\rangle,
\qquad
\mathrm iD^{(0)-+}_{12}=\langle\hat\rho'_2\hat\rho'_1\rangle.
$$

其中上标 $(0)$ 表示无相互作用。均匀性使 $\langle\hat c_{\boldsymbol k}^{\dagger}\hat c_{\boldsymbol q}\rangle$ 只在 $\boldsymbol q=\boldsymbol k$ 时非零，其值为占有数 $N_{\boldsymbol k}$。由玻色对易关系，反过来排列时有 $\langle\hat c_{\boldsymbol k}\hat c_{\boldsymbol k}^{\dagger}\rangle=1+N_{\boldsymbol k}$。两个湮灭算符的平均值在自由演化下带有频率 $\Omega_k+\Omega_q$，所以对正频率声子，定态性要求该平均值为零。两个产生算符的平均值也为零。

将密度算符代入 $\mathrm iD^{(0)-+}$，用 $\sum_{\boldsymbol k}/V\to\int \mathrm d^3 k/(2\pi)^3$，得到

$$
\mathrm iD^{(0)-+}(t,\boldsymbol r)
=\int \frac{\mathrm d^3 k}{(2\pi)^3}\,A_k
\left[
N_{\boldsymbol k}e^{\mathrm i(\boldsymbol k\cdot\boldsymbol r-\Omega_k t)}
+(1+N_{\boldsymbol k})e^{-\mathrm i(\boldsymbol k\cdot\boldsymbol r-\Omega_k t)}
\right],
\qquad A_k=\frac{\rho_0 k}{2u}.
$$

在第二项中换元 $\boldsymbol k\mapsto-\boldsymbol k$，即可提取共同的空间因子 $e^{\mathrm i\boldsymbol k\cdot\boldsymbol r}$。采用逆变换

$$
D(t,\boldsymbol r)=
\int\frac{\mathrm d\omega}{2\pi}\frac{\mathrm d^3 k}{(2\pi)^3}\,
e^{\mathrm i\boldsymbol k\cdot\boldsymbol r-\mathrm i\omega t}
D(\omega,\boldsymbol k),
$$

所得两种非时序格林函数为

$$
\begin{aligned}
\mathrm iD^{(0)-+}(\omega,\boldsymbol k)
&=2\pi A_k\left[
N_{\boldsymbol k}\delta(\omega-\Omega_k)
+(1+N_{-\boldsymbol k})\delta(\omega+\Omega_k)
\right],\\
\mathrm iD^{(0)+-}(\omega,\boldsymbol k)
&=2\pi A_k\left[
(1+N_{\boldsymbol k})\delta(\omega-\Omega_k)
+N_{-\boldsymbol k}\delta(\omega+\Omega_k)
\right].
\end{aligned}
$$

第二式也可由交换两点直接得到，即 $D^{(0)+-}(\omega,\boldsymbol k)=D^{(0)-+}(-\omega,-\boldsymbol k)$。均匀定态允许有方向依赖的声子分布，因此一般应保留 $N_{\boldsymbol k}$ 和 $N_{-\boldsymbol k}$。

### 时序与反时序格林函数

记 $T$ 为时序算符，$\widetilde T$ 为反时序算符，并定义

$$
\mathrm iD^{(0)--}_{12}=\langle T\hat\rho'_1\hat\rho'_2\rangle,
\qquad
\mathrm iD^{(0)++}_{12}=\langle\widetilde T\hat\rho'_1\hat\rho'_2\rangle.
$$

对空间坐标作傅里叶变换后，按 $t$ 的符号组合前面求出的两个关联函数。记 $\theta$ 为阶跃函数，有

$$
\begin{aligned}
\mathrm iD^{(0)--}(t,\boldsymbol k)=A_k\big[
&\theta(t)e^{-\mathrm i\Omega_k t}
+\theta(-t)e^{\mathrm i\Omega_k t}\\
&+N_{\boldsymbol k}e^{-\mathrm i\Omega_k t}
+N_{-\boldsymbol k}e^{\mathrm i\Omega_k t}
\big].
\end{aligned}
$$

对前两项引入收敛因子 $e^{-\epsilon|t|}$，其中 $\epsilon\to0^+$。乘上 $e^{\mathrm i\omega t}$ 后，正时间半轴的积分给出 $\mathrm i/(\omega-\Omega_k+\mathrm i0)$，负时间半轴的积分给出 $-\mathrm i/(\omega+\Omega_k-\mathrm i0)$。后两项在整条时间轴上积分，给出狄拉克 $\delta$ 函数。因此

$$
\begin{aligned}
D^{(0)--}(\omega,\boldsymbol k)
=A_k\bigg\{&
\frac{1}{\omega-\Omega_k+\mathrm i0}
-\frac{1}{\omega+\Omega_k-\mathrm i0}\\
&-2\pi\mathrm i\left[
N_{\boldsymbol k}\delta(\omega-\Omega_k)
+N_{-\boldsymbol k}\delta(\omega+\Omega_k)
\right]\bigg\}.
\end{aligned}
$$

占有数项和两个极点项来自同一个密度关联函数，均带有归一化因子 $A_k$。中文版所给原解的式 (8) 漏将这个因子乘到占有数项上。

对厄米密度算符取共轭会反转算符次序，因而 $D^{(0)++}(t,\boldsymbol r)=-[D^{(0)--}(t,\boldsymbol r)]^*$。时序和反时序乘积都在交换两点时保持不变，所以

$$
D^{(0)--}(-\omega,-\boldsymbol k)=D^{(0)--}(\omega,\boldsymbol k),
\qquad
D^{(0)++}(\omega,\boldsymbol k)=-[D^{(0)--}(\omega,\boldsymbol k)]^*.
$$

### 坐标空间中的波动方程

算符 $\partial_t^2-u^2\Delta$ 在傅里叶空间中对应 $-(\omega^2-\Omega_k^2)$。这个因子乘上占有数项时，在两个 $\delta$ 函数的支撑处都为零。乘上极点项则有

$$
-(\omega^2-\Omega_k^2)D^{(0)--}(\omega,\boldsymbol k)
=-A_k\big[(\omega+\Omega_k)-(\omega-\Omega_k)\big]
=-\rho_0 k^2.
$$

逆变换后得到

$$
\left(\frac{\partial^2}{\partial t^2}-u^2\Delta\right)
D^{(0)--}(t,\boldsymbol r)
=\rho_0\,\delta(t)\,\Delta\delta^{(3)}(\boldsymbol r).
$$

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. Similarly to the definitions (92.4), we have for the phonon field

$$
i D _ {1 2} ^ {\prime} = \left\langle \hat {\rho} _ {1} ^ {\prime} \hat {\rho} _ {2} ^ {\prime}\right), i D _ {1 2} ^ {\prime} = \left\langle \hat {\rho} ^ {\prime} \hat {\rho} _ {1} ^ {\prime}\right),\tag{1}
$$

where $\dot{\rho}' = \dot{\rho}''$ is the operator of the variable part of the density of the medium. Since this operator is self-conjugate, the functions (1) are related by

$$
D _ {1 2} ^ {*} = D _ {2 1}.\tag{2}
$$

and they of course again have the property (92.9).

For a gas of non-interacting phonons (see SP 2 (24,10)).

$$
\dot {\rho} ^ {\prime} = \dot {\rho} ^ {\prime *} = \sum_ {k} i \left(\frac {\rho u k}{2 \pi V}\right) ^ {1 / 2} (\dot {c} _ {k} e ^ {i k \cdot r \cdot a t}) - \dot {c} _ {k} ^ {\prime} e ^ {- i k \cdot r \cdot a t}),\tag{3}
$$

where $\rho_{i}$ is the unperturbed density and u the speed of sound. Substituting (3) in (1) and changing from summation to integration, we have

$$
\begin{array}{r l} & i D ^ {1 0} \cdot (t, r) - \frac {\rho_ {0}}{2 k} \int \left\{\left(\dot {c} _ {k} \cdot \dot {c} _ {k}\right) e ^ {i (k, r) \sin t} + \left(\dot {c} _ {k} \dot {c} _ {k}\right) e ^ {- i (k, r) \sin t} \right\} \frac {k d ^ {3} k}{(2 \pi) ^ {4}}, \end{array}
$$

or, replacing the variable of integration k by -k in the second term and expressing the mean values in terms of the occupation numbers $N_{k}$ of the phonon states,

$$
i D ^ {m} \cdot (t, r) = \int \frac {\rho_ {c} k}{2 u} \left\{N _ {k} e ^ {- m t} + (1 + N _ {k}) e ^ {m t} \right\} e ^ {i k \cdot r} \frac {d ^ {3} k}{(2 \pi) ^ {3}}.
$$

The integrand (without the factor $e^{a_{1}r})$ is the Fourier component with respect to the coordinates. Expansion with respect to time, also, gives

$$
i D ^ {0 1 \dots} (\omega , k) = \frac {1}{M} \pi \rho_ {0} k \left\{N _ {k} \delta (\omega - u k) + (1 + N _ {k}) \delta (\omega + u k) \right\}.\tag{4}
$$

For the function $D^{10}$ , we have, according to (2),

$$
D ^ {(0) \dots} (\omega , k) = D ^ {[ 0 ] \dots} (- \omega_ {s} - k).\tag{5}
$$

Two further Green's functions are defined by

$$
i D _ {1 2} = \left(T \hat {\rho} _ {1} ^ {\prime} \hat {\rho} _ {2} ^ {\prime}\right), \quad i D _ {1 2} ^ {*} = \left(\bar {T} \hat {\rho} _ {1} ^ {\prime} \hat {\rho} _ {2} ^ {\prime}\right),\tag{6}
$$

with

$$
D _ {1 2} ^ {-} = D _ {2 1} ^ {-}, \quad D _ {1 2} ^ {\bullet +} \approx D _ {2 1} ^ {\bullet +}.\tag{7}
$$

For non-interacting phonons, a similar calculation gives (cf. SP 2, §31, Problem)

$$
\begin{array}{r l} D ^ {(0) - - } (\omega , \mathbf {k}) & = - [ D ^ {(0) + +} (\omega , \mathbf {k}) ] ^ {*} \\ & = \frac {\rho_ {0} k}{2 u} \left\{\left[ \frac {1}{\omega - u k + i 0} - \frac {1}{\omega + u k - i 0} \right] - 2 \pi i [ N _ {k} \delta (\omega - u k) + N _ {- k} \delta (\omega + u k) ] \right\}. \end{array}\tag{8}
$$

In accordance with (7), $D^{10 - \cdot}(\omega ,\mathbf{k}) = D^{10 - \cdot}(-\omega , - \mathbf{k})$

It follows from (8) that in the coordinate representation the function $D^{(01 - \infty)}(t, r)$ satisfies the equation

$$
\left(\frac {\partial^ {2}}{\partial t ^ {2}} - u ^ {2} \triangle\right) D ^ {(0) - 1} (t, \mathbf {r}) = \rho_ {0} \delta (t) \triangle \delta (\mathbf {r}),\tag{9}
$$

which replaces (92.14) for the Green's functions of ordinary particles.

---

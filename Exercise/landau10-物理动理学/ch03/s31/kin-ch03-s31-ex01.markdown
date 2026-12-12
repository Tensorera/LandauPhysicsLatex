## 题面

> [中文第 10 卷 · §31 · 第 1 题 · 原书 PDF 第 133 页 · TeX](../../../../ConvertedLatex%28CN%29/10Physical%20Kinetics/chapters/ch03-ex-s31-problems.tex) / [英文第 10 卷 · §31 · 第 1 题 · 原书 PDF 第 140 页 · TeX](../../../../ConvertedLatex%28EN%29/10Physical%20Kinetics/chapters/ch03-ex-s31-problems.tex)

在均匀的麦克斯韦等离子体中，原点处有一个静止的小试验点电荷 $e_1$。求此电荷产生的静电势，取无穷远处电势为零。采用高斯单位制。

## 解答

### 解题思路

试验电荷会改变附近电子和离子的数密度。在线性近似下，感应电荷密度正比于局部电势，可把泊松方程化为带有德拜屏蔽长度的方程，再用点电荷的通量条件固定解的系数。

### 静态响应与德拜长度

设组分 $s$ 的电荷为 $q_s$，远处数密度为 $n_s$，温度 $T_s$ 以能量为单位。麦克斯韦组分在弱静电势中的密度满足玻尔兹曼响应

$$
n_s(\boldsymbol r)=n_s e^{-q_s\varphi(\boldsymbol r)/T_s}
\simeq n_s-\frac{n_sq_s}{T_s}\varphi(\boldsymbol r).
$$

远处的等离子体电中性，因此感应电荷密度为 $\rho_{\mathrm{ind}}=-\varphi\sum_s n_s q_s^2/T_s$。代入高斯单位制的泊松方程得

$$
(\nabla^2-a^{-2})\varphi=-4\pi e_1\delta^{(3)}(\boldsymbol r),
\qquad
a^{-2}=4\pi\sum_s\frac{n_sq_s^2}{T_s}
=a_{\mathrm e}^{-2}+a_{\mathrm i}^{-2}.
$$

这里 $a$ 是总德拜长度，$a_{\mathrm e}$ 和 $a_{\mathrm i}$ 分别对应电子和离子贡献。空间傅里叶变换把 $\nabla^2$ 换成 $-k^2$，故

$$
\varphi_{\boldsymbol k}=\frac{4\pi e_1}{k^2+a^{-2}},
\qquad
\varepsilon_\ell(0,k)=1+\frac{1}{k^2a^2}.
$$

### 点电荷的屏蔽势

在 $r>0$ 处，球对称方程可写为 $\mathrm d^2(r\varphi)/\mathrm dr^2=a^{-2}(r\varphi)$。由无穷远处的边界条件，取 $\varphi=Ae^{-r/a}/r$。对包住原点的半径趋于零的小球积分，屏蔽项的体积分随球半径平方趋于零，而 $\nabla^2\varphi$ 的通量趋于 $-4\pi A$。因此 $A=e_1$，所求电势为

$$
\boxed{\varphi(r)=\frac{e_1}{r}e^{-r/a}}.
$$

在线性解中，$r\ll a$ 时主导项为库仑势，$r\gtrsim a$ 时出现显著的指数屏蔽。若 $N$ 是等离子体粒子的典型数密度、$e$ 是典型电荷量，则德拜尺度上弱扰动的量级条件为 $|e_1|\ll Na^3e$。理想点电荷的势在原点发散，若极近处达到 $|q_s\varphi|\gtrsim T_s$，该处的密度响应须超出线性近似处理。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. When the plasma polarization is taken into account, the field is determined by the equation $\mathrm{div}D = 4\pi e_{\mathrm{f}}\delta (\mathbf{r})$ . For a constant field, the Fourier components of the induction and the potential arc related to $\mathbf{D}_{\mathrm{k}} = \mathbf{e}_{\mathrm{f}}(0,k)\mathbf{E}_{\mathrm{k}} = -i\mathbf{k}\mathbf{e}_{\mathrm{f}}(0,k)\varphi_{\mathrm{k}}$ . Hence we have for $\varphi_{\mathrm{k}}$ the equation

$$
\mathbf {i k} \cdot \mathbf {D _ {k}} = k ^ {2} \epsilon_ {l} (0, k) \varphi_ {k} = 4 \pi e _ {l}.
$$

Taking $\mathfrak{e}(0,k)$ from (31.13), we have

$$
\varphi_ {k} = \frac {4 \pi e _ {1}}{k ^ {2} + 1 / a ^ {2}}, \quad t / a ^ {2} = 1 / a _ {e} ^ {2} + 1 / a _ {i} ^ {2}.
$$

The corresponding function of the coordinates is

$$
\varphi = (e _ {1} / r) e ^ {- \pi / e};
$$

thus the permittivity (31.13) describes the screening of a static charge in accordance with SP 1, §78. The condition for the charge to be small is $e_1 \ll Na^3 e$ , i.e. $e_1$ must be small in comparison with the charge on the plasma particles in a volume $\sim a^3$ .

---

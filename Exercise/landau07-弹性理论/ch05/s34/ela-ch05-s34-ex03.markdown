## 题面

> [中文第 7 卷 · §34 · 第 3 题 · 原书 PDF 第 173 页 · TeX](../../../../ConvertedLatex%28CN%29/07Theory%20of%20Elasticity/chapters/ch05-ex-s34-problems.tex) / [英文第 7 卷 · §35 · 第 3 题 · 原书 PDF 第 170 页 · TeX](../../../../ConvertedLatex%28EN%29/07Theory%20of%20Elasticity/chapters/ch05-ex-s35-problems.tex)

求细杆横向固有振动的阻尼系数。振动角频率 $\omega$ 满足 $\omega\gg\chi/h^2$，其中 $\chi$ 为热扩散率，$h$ 为杆的厚度。

## 解答

### 解题思路

弯曲使中性层两侧分别受拉和受压，因而产生横截面内的温度梯度。先由弯曲应变求出近绝热的温度场，再用热传导损失率除以振动能量，求出振幅的衰减率。

### 弯曲产生的温度梯度

取杆轴为 $z$ 轴，弯曲发生在 $xz$ 平面。令 $X(z,t)$ 为横向位移，撇号表示对 $z$ 求导。按 $u_{zz}=x/R$ 的曲率符号约定，小挠度下 $1/R=X''$。细杆的弯曲应力以轴向分量为主，所以应变为

$$
u_{zz}=xX'',\qquad
u_{xx}=u_{yy}=-\sigma_{\mathrm{ad}}xX'',\qquad
u_{ii}=(1-2\sigma_{\mathrm{ad}})xX''.
$$

这里 $\sigma_{\mathrm{ad}}$ 为绝热泊松比。以下用 $T$ 表示平衡温度，$\alpha$ 表示体膨胀系数，$C_p$ 表示单位体积的定压热容，$\varkappa$ 表示热导率。绝热温度扰动 $\tau$ 与体积应变的关系为

$$
\tau=-\frac{T\alpha K_{\mathrm{ad}}}{C_p}u_{ii}
=-\frac{T\alpha E_{\mathrm{ad}}}{3C_p}xX'',
$$

其中 $K_{\mathrm{ad}}$ 和 $E_{\mathrm{ad}}$ 分别为绝热体积模量和杨氏模量，且 $3K_{\mathrm{ad}}(1-2\sigma_{\mathrm{ad}})=E_{\mathrm{ad}}$。

热扩散在一个振动周期内只来得及跨越量级为 $\sqrt{\chi/\omega}$ 的距离，远小于 $h$，因此可用杆内部的绝热温度场计算热传导耗散的主项。细杆弯曲的轴向变化尺度远大于横截面尺寸，故有

$$
|\nabla\tau|^2\simeq
\left(\frac{\partial\tau}{\partial x}\right)^2
=\left(\frac{T\alpha E_{\mathrm{ad}}}{3C_p}\right)^2(X'')^2.
$$

### 能量损失与阻尼系数

用上横线表示周期平均，$S$ 表示横截面面积。热传导引起的平均能量变化率为

$$
\overline{\dot{\mathcal E}}
=-\int \frac{\varkappa}{T}\overline{|\nabla\tau|^2}\,\mathrm dV
=-\frac{\varkappa T\alpha^2 E_{\mathrm{ad}}^2 S}{9C_p^2}
\int\overline{(X'')^2}\,\mathrm dz.
$$

令 $I_y=\int_S x^2\,\mathrm dS$。弯曲势能由应力与应变的乘积的一半积分得到，故平均势能为 $\tfrac12 E_{\mathrm{ad}}I_y\int\overline{(X'')^2}\,\mathrm dz$。简谐固有模态的平均动能等于平均势能，因此

$$
\overline{\mathcal E}
=E_{\mathrm{ad}}I_y\int\overline{(X'')^2}\,\mathrm dz.
$$

若振幅随时间按 $\mathrm e^{-\beta t}$ 衰减，能量就按 $\mathrm e^{-2\beta t}$ 衰减。由 $\overline{\dot{\mathcal E}}=-2\beta\overline{\mathcal E}$ 得

$$
\boxed{\beta=\frac{\varkappa T\alpha^2 S E_{\mathrm{ad}}}{18I_y C_p^2}.}
$$

该式给出题中采用的热弹性阻尼主项，适用于热传导主导耗散的细杆。原解中写成 $E_{\mathrm{ad}}I_y$ 乘曲率平方积分的量已经是平均总能量。若把它当作平均势能再乘二，阻尼系数会少一半。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. The damping is due mainly to thermal conduction. According to §17, we have for each volume element in the rod $u_{zz} = x / R$ , $u_{xx} = u_{yy} = -\sigma_{\mathrm{ad}}x / R$ (for bending in the $xx$ -plane); for $\omega \gg \chi / h^2$ , the vibrations are adiabatic. For small deflections the radius of curvature $R = 1 / X''$ , so that $u_{ii} = (1 - 2\sigma_{\mathrm{ad}})xX''$ , the prime denoting differentiation with respect to $z$ . The temperature varies most rapidly across the rod, and so (grad $T$ ) $^2$ $\approx (\partial T / \partial x)^2$ . Using (35.1) and (35.2), we obtain for the total mean energy dissipation in the rod $-(\kappa T\alpha^2 E_{\mathrm{ad}}^2 S / 9C_s^2) \int X^{''/2} \, \mathrm{d}z$ , where $S$ is the cross-sectional area of the rod. The mean total energy is twice the potential energy $E_{\mathrm{ad}}I_y \int X^{''/2} \, \mathrm{d}z$ . The damping coefficient is

$$
\beta = \kappa T \alpha^ {2} S E _ {\mathrm{ad}} / 1 8 I _ {y} C _ {p} ^ {2}.
$$

---

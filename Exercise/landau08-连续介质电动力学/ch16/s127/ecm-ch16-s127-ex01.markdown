## 题面

> [中文第 8 卷 · §127 · 第 1 题 · 原书 PDF 第 571 页 · TeX](../../../../ConvertedLatex%28CN%29/08Electrodynamics%20of%20Continuous%20Media/chapters/ch16-ex-s127-problems.tex)

计及密度的量子涨落，求结构散射线附近的 X 射线漫散射强度。

## 解答

### 解题思路

在倒格矢 $\mathbf b$ 附近，长波位移引起的密度涨落，一阶上正比于位移沿 $\mathbf b$ 的投影。把这个位移写成声子产生与湮灭算符，对能量转移积分后，每个声学支的贡献由其热占据数和零点振动共同决定。

### 位移算符与量子方差

设动量转移为 $\mathbf q=\mathbf b+\mathbf K$，其中 $\mathbf K$ 很小，且 $\mathbf K\ne\mathbf 0$。取晶体体积为 $V$，含有 $N$ 个质量为 $M$ 的基本单元，总质量为 $MN$。设 $\omega_\alpha(\mathbf K)$ 和 $\mathbf e_{\mathbf K\alpha}$ 分别为第 $\alpha$ 个声学支的频率和单位偏振矢量。采用位移中波矢 $\pm\mathbf K$ 的一对分量写成 $\operatorname{Re}(\hat{\mathbf u}_0e^{i\mathbf K\cdot\mathbf r})$ 的约定，将量子位移场中的这两项归并，得

$$
\hat{\mathbf u}_0
=\sum_\alpha
\left(\frac{2\hbar}{MN\omega_\alpha(\mathbf K)}\right)^{1/2}
\mathbf e_{\mathbf K\alpha}
\left(\hat c_{\mathbf K\alpha}+\hat c^\dagger_{-\mathbf K\alpha}\right).
$$

$\hat c$ 和 $\hat c^\dagger$ 分别是声子湮灭和产生算符。上式用到了 $\omega_\alpha(-\mathbf K)=\omega_\alpha(\mathbf K)$，并选取 $\mathbf e_{-\mathbf K\alpha}=\mathbf e_{\mathbf K\alpha}^*$。由于 $\hat{\mathbf u}_0$ 是复傅里叶振幅，散射强度取它与厄米共轭的乘积。温度 $T$ 取能量单位，玻色占据数为 $\bar n_{\mathbf K\alpha}=[\exp(\hbar\omega_\alpha/T)-1]^{-1}$。不同模的交叉平均为零，同一个声学支给出两项

$$
\left\langle\hat c^\dagger_{\mathbf K\alpha}\hat c_{\mathbf K\alpha}\right\rangle
=\bar n_{\mathbf K\alpha},
\qquad
\left\langle\hat c_{-\mathbf K\alpha}\hat c^\dagger_{-\mathbf K\alpha}\right\rangle
=\bar n_{\mathbf K\alpha}+1.
$$

两项分别对应湮灭与产生声子。相加得到

$$
\boxed{
\left\langle
(\mathbf b\cdot\hat{\mathbf u}_0)^\dagger
(\mathbf b\cdot\hat{\mathbf u}_0)
\right\rangle
=
\frac{4\hbar}{MN}\sum_\alpha
\frac{|\mathbf b\cdot\mathbf e_{\mathbf K\alpha}|^2}
{\omega_\alpha(\mathbf K)}
\left(\bar n_{\mathbf K\alpha}+\frac12\right)
}.
$$

### 结构散射线附近的截面

以 $n_{\mathbf b}$ 表示未变形晶体的电子数密度傅里叶系数。展开密度谐波 $n_{\mathbf b}e^{i\mathbf b\cdot(\mathbf r-\mathbf u)}$ 到位移的一阶，有

$$
\delta n(\mathbf r)
\simeq-i n_{\mathbf b} e^{i\mathbf b\cdot\mathbf r}\,\mathbf b\cdot\mathbf u(\mathbf r).
$$

由于 $+\mathbf K$ 分量的系数是 $\hat{\mathbf u}_0/2$，在 $\mathbf q=\mathbf b+\mathbf K$ 处，散射振幅的密度因子为 $-iVn_{\mathbf b}\,\mathbf b\cdot\hat{\mathbf u}_0/2$。对声子能量转移积分，并在光学因子中忽略声子能量相对于 X 射线能量的微小变化。记 $\vartheta$ 为散射角，$r_e=e^2/(mc^2)$ 为高斯单位制下的经典电子半径。对非偏振入射光，领先的一声子漫散射为

$$
\boxed{
\frac{d\sigma_{\mathrm{diff}}}{d\Omega'}
=
\frac{r_e^2}{2}(1+\cos^2\vartheta)\,
\frac{\hbar V^2|n_{\mathbf b}|^2}{MN}
\sum_\alpha
\frac{|\mathbf b\cdot\mathbf e_{\mathbf K\alpha}|^2}{\omega_\alpha(\mathbf K)}
\left(\bar n_{\mathbf K\alpha}+\frac12\right)
}.
$$

### 零温极限与经典极限

在 $T=0$ 时，$\bar n_{\mathbf K\alpha}=0$，只余零点项。对长波声学模，$\omega_\alpha(\mathbf K)\simeq c_\alpha(\hat{\mathbf K})K$，其中 $K=|\mathbf K|$，$c_\alpha$ 为相应声速。只要声学支的投影 $\mathbf b\cdot\mathbf e_{\mathbf K\alpha}$ 非零，它就给出 $1/K$ 的截面贡献。

在经典极限 $T\gg\hbar\omega_\alpha(\mathbf K)$ 下，

$$
\bar n_{\mathbf K\alpha}+\frac12
=\frac12\coth\frac{\hbar\omega_\alpha(\mathbf K)}{2T}
\simeq\frac{T}{\hbar\omega_\alpha(\mathbf K)}.
$$

原解称这个展开适用于条件 $T\gg\hbar cK$ 的“相反极限”，而余切双曲函数的小参数展开表明，它正适用于该高温条件。代入量子方差可得经典结果

$$
\left\langle|\mathbf b\cdot\mathbf u_0|^2\right\rangle_{\mathrm{cl}}
=
\frac{4T}{MN}\sum_\alpha
\frac{|\mathbf b\cdot\mathbf e_{\mathbf K\alpha}|^2}{\omega_\alpha^2(\mathbf K)}.
$$

为写成弹性矩阵形式，记质量密度为 $\rho_m=MN/V$，弹性模量为 $C_{ij\ell m}$，并定义

$$
\Gamma_{i\ell}(\mathbf K)=\frac{C_{ij\ell m}K_jK_m}{\rho_m}.
$$

平面弹性波方程是 $\Gamma_{i\ell}e_{\alpha\ell}=\omega_\alpha^2e_{\alpha i}$。因此 $\Gamma^{-1}\mathbf e_\alpha=\mathbf e_\alpha/\omega_\alpha^2$。这就是原材料中含有错读叉乘符号的本征矢关系。对实对称的 $\Gamma$，偏振矢量可取为实正交单位矢量，由完备性得

$$
(\Gamma^{-1})_{ij}
=\sum_\alpha\frac{e_{\alpha i}e_{\alpha j}}{\omega_\alpha^2},
\qquad
\left\langle|\mathbf b\cdot\mathbf u_0|^2\right\rangle_{\mathrm{cl}}
=\frac{4T}{MN}\,b_i(\Gamma^{-1})_{ij}b_j.
$$

由于 $\Gamma$ 正比于 $K^2$，经典漫散射在固定方向上按 $T/K^2$ 增长。对任一非零温度，足够小的 $K$ 最终都会进入这一经典范围。

## 原始解答

> 本题按中文版收录，以下为中文原解的扫描识别文本。 公式和符号可对照上方原页链接核查。

解: 位移矢量分量乘积平均值的经典公式 (126.6), 仅在条件

$$
T \gg \hbar c K\tag{1}
$$

下才是正确的, 其中 $c$ 为晶体内声速的数量级. 如果上述条件不满足, 则应当把振幅 $\pmb{u}_0$ 当作算符, 并用本节正文中的公式算出平均值. 比较 (126.3) 式与 (127.5) 式的定义, 归并波矢为 $\pmb{K}$ 的各项, 我们得到

$$
u _ {0} = \sum_ {\alpha} \left(\frac {2 \hbar}{M N \omega_ {\alpha} (\pmb {K})}\right) ^ {1 / 2} \pmb {e} _ {\pmb {K} \alpha} \cdot (\hat {c} _ {\pmb {K} \alpha} + \hat {c} _ {- \pmb {K} \alpha} ^ {+}).
$$

像在推导 (127.8) 式时一样求平均值, 我们得到

$$
b _ {i} b _ {k} \langle u _ {0 i} u _ {0 k} \rangle = \sum_ {\alpha} \frac {4 \hbar}{M N \omega_ {\alpha} (\pmb {K})} | \pmb {b} \cdot \pmb {e} _ {\pmb {K} \alpha} | ^ {2} \left(N _ {\pmb {K} \alpha} + \frac {1}{2}\right).\tag{2}
$$

将 (2) 式代入 (126.4) 式即可求出问题的解.

当 $T = 0$ 时，(2)式中只剩下零点振动的项.对于很小的 $K$ 值，截面与 $1 / \omega_{\alpha}(\pmb {K})\sim 1 / K$ 成正比.在条件(1)的相反极限情况下，可以近似地令

$$
N _ {\boldsymbol {K} \alpha} + \frac {1}{2} \approx \frac {T}{\hbar \omega_ {\alpha} (\boldsymbol {K})},
$$

于是 (2) 式右边变为

$$
\frac {4 T}{M N} \sum_ {\alpha} \frac {| \pmb {b} \cdot \pmb {e} _ {\alpha K} | ^ {2}}{\omega_ {\alpha} ^ {2} (\pmb {K})}.
$$

现在利用本教程第七卷弹性理论中的振动传播公式 (23.1), 对平面波, 这个公式可以改写为以下形式:

$$
\frac {1}{\omega_ {\alpha} ^ {2} (\pmb {K})} \pmb {e} _ {\alpha} \times \pmb {K} _ {i} = g _ {i l} ^ {- 1} \pmb {e} _ {\alpha} \times \pmb {K} _ {l},
$$

而且可以将偏振矢量 $e_{\alpha}$ 当作实数. 最后借用对于三个相互垂直的单位矢量适用的恒等式

$$
\sum_ {\alpha} e _ {\alpha i} e _ {\alpha k} = \delta_ {i k},\tag{3}
$$

把 (2) 式化为对应于 (126.6) 的形式.

---

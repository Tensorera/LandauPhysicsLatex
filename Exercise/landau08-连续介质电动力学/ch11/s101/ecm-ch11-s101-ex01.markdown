## 题面

> [中文第 8 卷 · §101 · 第 1 题 · 原书 PDF 第 453 页 · TeX](../../../../ConvertedLatex%28CN%29/08Electrodynamics%20of%20Continuous%20Media/chapters/ch11-ex-s101-problems.tex) / [英文第 8 卷 · §101 · 第 1 题 · 原书 PDF 第 367 页 · TeX](../../../../ConvertedLatex%28EN%29/08Electrodynamics%20of%20Continuous%20Media/chapters/ch11-ex-s101-problems.tex)

试通过直接计算证明，在透明旋性介质中传播的波，其时间平均坡印廷矢量与群速度同向。

## 解答

### 解题思路

比较同一传播分支上两个无穷接近的平面波。将麦克斯韦方程的变分分别与原波的共轭场作内积，利用介电张量的厄米性消去场振幅的变分，留下能流和波矢变分之间的关系。

### 消去场振幅的变分

采用高斯单位制和时间因子 $e^{-\mathrm i\omega t}$。在本节的局域介电模型中，磁导率取 $1$，$\mathbf D=\boldsymbol\varepsilon(\omega)\mathbf E$。透明性使 $\boldsymbol\varepsilon^\dagger=\boldsymbol\varepsilon$。平面波的麦克斯韦方程为
$$
\mathbf H=\mathbf n\times\mathbf E,\qquad
\mathbf D=-\mathbf n\times\mathbf H,\qquad
\mathbf n=\frac{c\mathbf k}{\omega}.
$$
对这两个方程作变分。分别将 $\delta\mathbf D$ 与 $\mathbf E^*$、$\delta\mathbf H$ 与 $\mathbf H^*$ 作内积，并用原方程化简三重积，得到
$$
\begin{aligned}
\mathbf E^*\cdot\delta\mathbf D
&=\mathbf H^*\cdot\delta\mathbf H
  +(\mathbf E^*\times\mathbf H)\cdot\delta\mathbf n,\\
\mathbf H^*\cdot\delta\mathbf H
&=\mathbf D^*\cdot\delta\mathbf E
  +(\mathbf E\times\mathbf H^*)\cdot\delta\mathbf n.
\end{aligned}
$$
令 $\mathbf R=\operatorname{Re}(\mathbf E^*\times\mathbf H)$。将两式相加，并代入
$\delta\mathbf D=\boldsymbol\varepsilon\,\delta\mathbf E+ (\partial_\omega\boldsymbol\varepsilon)\mathbf E\,\delta\omega$。厄米性给出
$\mathbf E^*\cdot\boldsymbol\varepsilon\,\delta\mathbf E =\mathbf D^*\cdot\delta\mathbf E$，所以
$$
2\mathbf R\cdot\delta\mathbf n
=\mathbf E^*\cdot(\partial_\omega\boldsymbol\varepsilon)\mathbf E\,\delta\omega.
$$
固定频率时右端为零，因此 $\mathbf R$ 垂直于波矢面的任一切向变分。这一步确定了共同的法线，还需确定两矢量的指向。

### 确定比例系数的正负

用 $\delta\mathbf n=(c/\omega)\delta\mathbf k-(\mathbf n/\omega)\delta\omega$，并注意到 $\mathbf n\cdot\mathbf R=|\mathbf H|^2=\mathbf E^*\cdot\mathbf D$，上式化为
$$
2c\mathbf R\cdot\delta\mathbf k
=\left[|\mathbf H|^2+
\mathbf E^*\cdot\frac{\partial(\omega\boldsymbol\varepsilon)}{\partial\omega}
\mathbf E\right]\delta\omega.
$$
在可微的传播分支上，$\delta\omega=\mathbf v_{\mathrm g}\cdot\delta\mathbf k$。时间平均坡印廷矢量为 $\overline{\mathbf S}=c\mathbf R/(8\pi)$，因而
$$
\overline{\mathbf S}=W\mathbf v_{\mathrm g},\qquad
W=\frac{1}{16\pi}
\left[|\mathbf H|^2+
\mathbf E^*\cdot\frac{\partial(\omega\boldsymbol\varepsilon)}{\partial\omega}
\mathbf E\right].
$$
$W$ 是透明频段中波的平均能量密度，包含可逆地储存在介质中的部分。对于通常的无源、稳定透明介质，非零波有 $W>0$，故 $\overline{\mathbf S}$ 与 $\mathbf v_{\mathrm g}$ 同向。忽略频率色散时，$W=|\mathbf H|^2/(8\pi)$，正号也可直接看出。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. According to (59.9a),

$$
\mathbf {\bar {S}} = c \operatorname{re} \mathbf {E} ^ {*} \times \mathbf {H} / 8 \pi ,
$$

E and H being expressed in complex form. Proceeding as in the derivation of (97.16), we multiply equations (97.15) by $E^{*}$ and $H^{*}$ respectively:

$$
\mathbf {E} ^ {*} \cdot \delta \mathbf {D} = \mathbf {H} ^ {*} \cdot \delta \mathbf {H} + (\mathbf {E} ^ {*} \times \mathbf {H}) \cdot \delta \mathbf {n},
$$

$$
\mathbf {H} ^ {*} \cdot \delta \mathbf {H} = \mathbf {D} ^ {*} \cdot \delta \mathbf {E} + (\mathbf {E} \times \mathbf {H} ^ {*}) \cdot \delta \mathbf {n}.
$$

Adding these and noting that $E^{*}\cdot\delta D=D^{*}\cdot\delta E$ , since the tensor $\varepsilon_{ik}$ is Hermitian, we find the required result:

$$
\delta \mathbf {n} \cdot \mathrm{re} (\mathbf {E} ^ {*} \times \mathbf {H}) = 0.
$$

---

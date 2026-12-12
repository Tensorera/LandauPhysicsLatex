## 题面

> [中文第 8 卷 · §126 · 第 1 题 · 原书 PDF 第 567 页 · TeX](../../../../ConvertedLatex%28CN%29/08Electrodynamics%20of%20Continuous%20Media/chapters/ch16-ex-s126-problems.tex)

求二维晶体膜在散射波矢 $\mathbf q$ 接近 $\mathbf b$ 时的散射角分布，其中 $\mathbf b$ 是零温晶体的一个倒格矢。

## 解答

### 解题思路

长波热位移会给倒格矢 $\mathbf b$ 对应的电子密度谐波加上相位。先求相距 $r$ 的两点间这个相位差的方差，再把所得实空间关联作二维傅里叶变换。

### 长波位移给出的密度关联

设 $\mathbf r$ 为膜内坐标，$\mathbf u(\mathbf r)$ 为膜内位移。对长波谐弹性涨落，零温密度谐波 $n_{\mathbf b}e^{i\mathbf b\cdot\mathbf r}$ 在变形后近似为 $n_{\mathbf b}e^{i\mathbf b\cdot[\mathbf r-\mathbf u(\mathbf r)]}$。因此，控制 $\mathbf q\simeq\mathbf b$ 的关联项正比于

$$
|n_{\mathbf b}|^2 e^{i\mathbf b\cdot\mathbf r}
\exp\!\left\{
-\frac12\left\langle
[\mathbf b\cdot(\mathbf u(\mathbf r)-\mathbf u(\mathbf 0))]^2
\right\rangle
\right\}.
$$

这里使用了谐弹性理论中的高斯平均。把 $\mathbf b$ 与 $-\mathbf b$ 的项合并，便得到实关联中的 $\cos(\mathbf b\cdot\mathbf r)$。

设 $C_{iajb}$ 为二维弹性模量张量，并用 $D_{ij}(\hat{\mathbf p})=C_{iajb}\hat p_a\hat p_b$ 表示方向 $\hat{\mathbf p}$ 上的弹性矩阵。膜内波矢 $\mathbf p$ 的弹性能二次型含有 $p^2D$，所以等分配给出的位移协方差在波矢空间正比于 $T D^{-1}/p^2$，其中 $T$ 以能量为单位。相位差方差的一半为

$$
T\int\frac{d^2p}{(2\pi)^2}
\frac{1-\cos(\mathbf p\cdot\mathbf r)}{p^2}\,
b_i[D^{-1}(\hat{\mathbf p})]_{ij}b_j.
$$

记微观长度截断为 $a_0$。在 $r\gg a_0$ 时，径向波数从约 $1/r$ 到 $1/a_0$ 的积分给出 $\ln(r/a_0)$。对数的系数为 $T\alpha_{\mathbf b}$，其中

$$
\alpha_{\mathbf b}
=\frac{1}{2\pi}
\int_0^{2\pi}\frac{d\phi}{2\pi}\,
b_i[D^{-1}(\hat{\mathbf p})]_{ij}b_j.
$$

于是长距离关联的振荡项具有 $|n_{\mathbf b}|^2\cos(\mathbf b\cdot\mathbf r)(a_0/r)^{T\alpha_{\mathbf b}}$ 的形式。弹性各向异性还可使幂律前的振幅随 $\hat{\mathbf r}$ 变化。

### 倒格点附近的角分布

记 $\boldsymbol{\varkappa}_\parallel=(\mathbf q-\mathbf b)_\parallel$ 为波矢失配在膜面内的投影，$\varkappa_\parallel=|\boldsymbol{\varkappa}_\parallel|$，并令 $\eta_{\mathbf b}=T\alpha_{\mathbf b}$。在 $\mathbf q\simeq\mathbf b$ 处，傅里叶相位中的 $\mathbf b$ 被密度谐波抵消。对剩余的二维变换令 $\mathbf x=\varkappa_\parallel\mathbf r$，面积元给出 $\varkappa_\parallel^{-2}$，而 $r^{-\eta_{\mathbf b}}$ 给出 $\varkappa_\parallel^{\eta_{\mathbf b}}$。因此，在 $0<\eta_{\mathbf b}<2$ 时，散射的奇异部分为

$$
\boxed{
\left\langle|\delta n_{\mathbf q}|^2\right\rangle_{\mathrm{sing}}
\ \propto\
\frac{|n_{\mathbf b}|^2}{\varkappa_\parallel^{\,2-T\alpha_{\mathbf b}}}
}.
$$

这里 $\delta n_{\mathbf q}$ 是波矢 $\mathbf q$ 处的密度涨落傅里叶分量。散射强度还乘以随角度平滑变化的光学因子，弹性各向异性可在上式乘上随面内失配方向变化的因子。有限膜的线尺寸 $L$ 会在 $\varkappa_\parallel\lesssim 1/L$ 时截断峰顶的发散。若 $\eta_{\mathbf b}=2$，长距离项给出对数峰。若 $\eta_{\mathbf b}>2$，长距离关联在二维面积上可积，峰顶强度有限。

## 原始解答

> 本题按中文版收录，以下为中文原解的扫描识别文本。 公式和符号可对照上方原页链接核查。

解: 二维系统的电子密度涨落关联函数 $\langle \delta n(r_1) \delta n(r_2) \rangle$ , 可以像在本教程第五卷 §138 中求密度涨落关联函数一样求出. 引起 $q \approx b$ 的散射的项的形式为

$$
\frac {\left| n _ {\boldsymbol {b}} \right| ^ {2}}{r ^ {T \alpha_ {\boldsymbol {b}}}} \cos (\boldsymbol {b} \cdot \boldsymbol {r}),\tag{1}
$$

其中 $n_b$ 为 $T = 0$ 时电子密度的傅里叶分量, $\alpha_{b}$ 为依赖于晶体弹性模量的指数 (见本教程第五卷 (138.7) 式), 计算函数 (1) 的傅里叶分量, 得到涨落的方均值为

$$
\langle | \delta n _ {\boldsymbol {b}} | ^ {2} \rangle \sim \frac {| n _ {\boldsymbol {b}} | ^ {2}}{\varkappa_ {| |} ^ {2 - T \alpha_ {\boldsymbol {b}}}},\tag{2}
$$

其中 $\varkappa_{\parallel}$ 为 $\pmb{x} = \pmb{q} - \pmb{b}$ 在膜平面上的投影. 公式 (2) 解决了所提问题.

---

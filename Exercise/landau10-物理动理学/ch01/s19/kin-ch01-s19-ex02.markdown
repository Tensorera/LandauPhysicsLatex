## 题面

> [中文第 10 卷 · §19 · 第 2 题 · 原书 PDF 第 90 页 · TeX](../../../../ConvertedLatex%28CN%29/10Physical%20Kinetics/chapters/ch01-ex-s19-problems.tex) / [英文第 10 卷 · §19 · 第 2 题 · 原书 PDF 第 92 页 · TeX](../../../../ConvertedLatex%28EN%29/10Physical%20Kinetics/chapters/ch01-ex-s19-problems.tex)

求均匀平衡单原子气体的数密度涨落关联函数及其傅里叶谱。分子服从麦克斯韦平衡分布，线性化碰撞算符取为 $\hat I_1g=-g/\tau$，其中 $\tau$ 是恒定的弛豫时间。

## 解答

### 解题思路

给定算符使每个自由飞行的相空间涨落以同一个时间常数衰减。先求正时间的关联，由平衡态的平稳性确定负时间的关联，再看指数衰减怎样改变自由飞行的共振谱。

### 时空关联和频谱

记 $G=\langle\delta f(t,\boldsymbol r,\boldsymbol p_1)\delta f(0,\boldsymbol 0,\boldsymbol p_2)\rangle$，并设 $\boldsymbol v_1=\boldsymbol p_1/m$。对 $t>0$，$G$ 沿自由飞行轨迹满足

$$
\left(\partial_t+\boldsymbol v_1\cdot\nabla_{\boldsymbol r}\right)G
=-\frac{G}{\tau}.
$$

经典稀薄气体的等时关联为 $\bar f(\boldsymbol p_1)\delta^{(3)}(\boldsymbol r)\delta^{(3)}(\boldsymbol p_1-\boldsymbol p_2)$。沿轨迹解方程，再利用平稳性将负时间的关联写为交换两观测点后的正时间关联，得到

$$
G=e^{-|t|/\tau}\bar f(\boldsymbol p_1)
\delta^{(3)}(\boldsymbol r-\boldsymbol v_1t)
\delta^{(3)}(\boldsymbol p_1-\boldsymbol p_2).
$$

设 $u=\sqrt{T/m}$，$\bar N$ 为平均数密度。对动量积分后，$t\ne0$ 时的密度关联为

$$
C(t,\boldsymbol r)=
\frac{\bar N e^{-|t|/\tau}}{(2\pi u^2t^2)^{3/2}}
\exp\!\left[-\frac{r^2}{2u^2t^2}\right].
$$

采用变换核 $e^{i(\omega t-\boldsymbol k\cdot\boldsymbol r)}$，对 $\boldsymbol r$ 积分后，时间积分为

$$
\int_{-\infty}^{\infty}e^{-|t|/\tau+i(\omega-\boldsymbol k\cdot\boldsymbol v_1)t}\,\mathrm dt
=\frac{2\tau}{1+\tau^2(\omega-\boldsymbol k\cdot\boldsymbol v_1)^2}.
$$

所以相空间关联谱是这个洛伦兹因子乘以 $\bar f(\boldsymbol p_1)\delta^{(3)}(\boldsymbol p_1-\boldsymbol p_2)$。再对动量积分，得到所求密度谱

$$
\boxed{
S_{NN}(\omega,\boldsymbol k)=
\bar N\int_{-\infty}^{\infty}
\frac{e^{-v_\parallel^2/(2u^2)}}{\sqrt{2\pi}\,u}\,
\frac{2\tau}{1+\tau^2(\omega-kv_\parallel)^2}\,
\mathrm dv_\parallel
}.
$$

英文转写式中的分子 $2\pi$ 应为 $2\tau$。按上述傅里叶约定，洛伦兹因子在 $\tau\to\infty$ 时趋于 $2\pi\delta(\omega-kv_\parallel)$，其频率积分始终为 $2\pi$。

### 高频渐近式

固定 $k$ 和有限的 $\tau$，当 $|\omega|\gg ku$ 且 $|\omega|\tau\gg1$ 时，热速度范围内的洛伦兹因子可近似为 $2/(\tau\omega^2)$。接近共振速度 $\omega/k$ 的分子受到麦克斯韦分布的指数抑制。因此

$$
\boxed{
S_{NN}(\omega,\boldsymbol k)\sim\frac{2\bar N}{\tau\omega^2}
}.
$$

有限弛豫时间产生了 $\omega^{-2}$ 谱尾。若先令 $\tau\to\infty$，则恢复上一题的高斯谱。题给算符对所有涨落分量统一弛豫，包括 $k=0$ 的密度模，因此这个结果属于所指定的弛豫模型。用于封闭气体的粒子数守恒碰撞算符会保留该均匀密度模。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. Equation (19,16) reduces to an algebraic equation, from which we determine $(\delta f_1\delta f_2)^{(1)}$ and then find from (19,14)

$$
(\delta f _ {1} \delta f _ {2}) _ {\mathrm{ek}} = \frac {2 \pi \tilde {f} (\mathbf {p} _ {1})}{1 + \tau^ {2} (\mathbf {k} \cdot \mathbf {v} _ {1} - \omega) ^ {2}} \delta (\mathbf {p} _ {1} - \mathbf {p} _ {2}).\tag{3}
$$

<!-- Source PDF p. 93 -->

The presence of even a small number of collisions changes the asymptotic behaviour of the spectral correlation function of the density at high frequencies, $\omega \gg k\bar{u}$ , i.e. for fluctuations with a phase velocity much greater than the thermal speed of the molecules: in this limit,

$$
(\delta N ^ {2}) _ {\omega \lambda} = 2 \tilde {N} / \tau \omega^ {2},\tag{4}
$$

i.e. the correlation function decreases with increasing frequency according to a power law, instead of exponentially as in (2).

---

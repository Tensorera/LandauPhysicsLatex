## 题面

> [中文第 7 卷 · §42 · 第 1 题 · 原书 PDF 第 204 页 · TeX](../../../../ConvertedLatex%28CN%29/07Theory%20of%20Elasticity/chapters/ch06-ex-s42-problems.tex)

求向列相液晶中的声吸收系数。将该系数记为 $\Gamma$，以区别于转动黏度 $\gamma$。计算耗散的平方项时，使用实数形式的平面波，对相位 $\boldsymbol k\cdot\boldsymbol r-\omega t$ 取周期平均。

## 解答

### 解题思路

声速和波矢确定介质的纵向应变率。把应变率按平行、垂直于指向矢的方向分解，就能求出黏性耗散的角度依赖，再用绝热声波的密度变化求温度梯度和热传导耗散。

### 纵波的黏性耗散

令 $\boldsymbol n$ 为平衡指向矢，$\theta$ 为它与波矢 $\boldsymbol k$ 的夹角，$k=|\boldsymbol k|$，$c=\omega/k$ 为声速。在长波近似中，速度振动沿 $\boldsymbol k$。取实数速度为 $\boldsymbol v=v_{\mathrm m}\hat{\boldsymbol k}\cos\phi$，其中 $\phi=\boldsymbol k\cdot\boldsymbol r-\omega t$，$v_{\mathrm m}$ 是速度峰值。应变率张量为

$$
D_{ij}=\frac12(\partial_i v_j+\partial_j v_i)
=d\,\hat k_i\hat k_j,\qquad
d=-kv_{\mathrm m}\sin\phi.
$$

设 $P=\mathbf 1-\boldsymbol n\boldsymbol n^{\mathsf T}$ 是垂直于指向矢的投影，记 $A=PDP$、$\boldsymbol b=PD\boldsymbol n$、$q=\boldsymbol n\cdot D\boldsymbol n$、$p=\operatorname{tr}A$。用题中的五个黏性系数表示，单位体积黏性耗散功率可写为

$$
2\mathcal R_{\mathrm v}
=2\eta_1 A:A+(\eta_2-\eta_1)p^2+
2\eta_3|\boldsymbol b|^2+2\eta_4pq+\eta_5q^2.
$$

分子场项 $|\boldsymbol h|^2/\gamma$ 可在这里略去。声波引起的线性分子场含两个空间导数，故其平方为 $k^4$ 阶，而所求的吸收主项为 $k^2$ 阶。

令 $u=\cos^2\theta$。纵波的 $A$ 为秩一张量，故 $A:A=p^2=d^2(1-u)^2$，而 $|\boldsymbol b|^2=d^2u(1-u)$、$q=du$。代入并作周期平均，得到

$$
2\overline{\mathcal R}_{\mathrm v}
=\frac{k^2v_{\mathrm m}^2}{2}
\left[(\eta_1+\eta_2)(1-u)^2+
2(\eta_3+\eta_4)(1-u)u+\eta_5u^2\right].
$$

### 热传导耗散和吸收系数

记平行、垂直于指向矢的热导率分别为 $\varkappa_\parallel$、$\varkappa_\perp$。由于声波的温度梯度沿 $\boldsymbol k$，它所对应的热导率为

$$
\varkappa_\theta=\varkappa_\perp+(\varkappa_\parallel-\varkappa_\perp)u.
$$

设 $\rho$ 为平衡密度，$T$ 为平衡温度，$c_v,c_p$ 为单位质量热容。由连续性方程，密度振幅为 $\delta\rho_{\mathrm m}=\rho v_{\mathrm m}/c$。在耗散的一阶近似中，用绝热关系求温度振幅。令 $s$ 为单位质量熵，$p_T=(\partial p/\partial T)_\rho$，由 $\mathrm ds=(c_v/T)\,\mathrm dT-(p_T/\rho^2)\,\mathrm d\rho$ 得

$$
\tau_{\mathrm m}=\frac{Tp_T}{\rho^2c_v}\delta\rho_{\mathrm m}.
$$

若 $c_T^2=(\partial p/\partial\rho)_T$，则 $c^2=c_T^2+Tp_T^2/(\rho^2c_v)$，且 $c^2/c_T^2=c_p/c_v$。因此

$$
\frac{\tau_{\mathrm m}^2}{T}
=v_{\mathrm m}^2\,\frac{c^2-c_T^2}{c_vc^2}
=v_{\mathrm m}^2\left(\frac1{c_v}-\frac1{c_p}\right).
$$

热传导的平均耗散功率为 $2\overline{\mathcal R}_{\mathrm{th}}=\varkappa_\theta k^2\tau_{\mathrm m}^2/(2T)$。声波的平均能流为 $\bar I=c\rho v_{\mathrm m}^2/2$。振幅沿传播距离 $\ell$ 按 $\mathrm e^{-\Gamma\ell}$ 衰减时，能流的相对衰减率为 $2\Gamma$。于是 $\Gamma=\overline{\mathcal R}/\bar I$，整理得

$$
\boxed{\begin{aligned}
\Gamma=\frac{\omega^2}{2\rho c^3}\Bigg\{&
(\eta_1+\eta_2)
+2(\eta_3+\eta_4-\eta_1-\eta_2)\cos^2\theta\\
&+(\eta_1+\eta_2+\eta_5-2\eta_3-2\eta_4)\cos^4\theta\\
&+\left[\varkappa_\perp+
(\varkappa_\parallel-\varkappa_\perp)\cos^2\theta\right]
\left(\frac1{c_v}-\frac1{c_p}\right)\Bigg\}.
\end{aligned}}
$$

给定比式 $\overline{\mathcal R}/(c\rho v^2)$ 中的 $v$ 应理解为速度的均方根值 $v_{\mathrm m}/\sqrt2$。沿指向矢传播时，黏性组合退化为 $\eta_5$。垂直传播时，该组合为 $\eta_1+\eta_2$。

## 原始解答

> 本题按中文版收录，以下为中文原解的扫描识别文本。 公式和符号可对照上方原页链接核查。

解: 声吸收系数 $^{①}$ 由比值

$$
\Gamma = \frac {\bar {R}}{c \rho v ^ {2}}
$$

算出(参见§34)，同时耗散函数由公式(41.5)给出.在此情况下，式(41.5)中的 $h^{2}/\gamma$ 项可忽略不计.实际上如正文所述，分子场 $h\propto k^{2}$ ，因此 $h^{2}/\gamma\propto k^{4}$ ，而R中其余各项均正比于波矢量的较低阶—— $k^{2}$ 阶.简单的计算导出以下结果②：

$$
\begin{array}{l} \Gamma = \frac {\omega^ {2}}{2 \rho c ^ {3}} \left\{\left(\eta_ {1} + \eta_ {2}\right) + 2 \left(\eta_ {3} + \eta_ {4} - \eta_ {1} - \eta_ {2}\right) \cos^ {2} \theta + \right. \\ \left. + \left(\eta_ {1} + \eta_ {2} + \eta_ {5} - 2 \eta_ {3} - 2 \eta_ {4}\right) \cos^ {4} \theta + \left[ x _ {\perp} + \left(x _ {\parallel} - x _ {\perp}\right) \cos^ {2} \theta \right] \left(\frac {1}{c _ {v}} - \frac {1}{c _ {p}}\right) \right\}, \end{array}
$$

其中 $\theta$ 是波矢 $k$ （也是速度 $\pmb{v}$ ）与指向矢 $\pmb{n}$ 之间的夹角. 吸收系数中热传导部分的计算与对通常流体所作的计算完全相似——参见本教程第六卷 §79 (式中 $c_{v}, c_{p}$ 为质量热容).

① 这里我们把这个量记为 $\Gamma$ ，以避免与耗散系数 $\gamma$ 混淆.

② 计算平方项时, 所有的振动项当然都应写为实数形式, 这些项与 $t$ 和 $\pmb{r}$ 的关系由 $\cos (\pmb{k} \cdot \pmb{r} - \omega t)$ 给出.

---

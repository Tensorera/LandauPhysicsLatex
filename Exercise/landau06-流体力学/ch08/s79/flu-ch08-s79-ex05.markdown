## 题面

> [中文第 6 卷 · §79 · 第 5 题 · 原书 PDF 第 363 页 · TeX](../../../../ConvertedLatex%28CN%29/06Fluid%20Mechanics/chapters/ch08-ex-s79-problems.tex) / [英文第 6 卷 · §79 · 第 5 题 · 原书 PDF 第 317 页 · TeX](../../../../ConvertedLatex%28EN%29/06Fluid%20Mechanics/chapters/ch08-ex-s79-problems.tex)

设一个小球吸收声波。小球半径远小于 $\sqrt{\nu/\omega}$，其中 $\nu$ 为气体的运动黏度，$\omega$ 为声波的角频率。求小球的有效吸收截面。

## 解答

### 解题思路

有效吸收截面等于小球引起的平均耗散功率除以入射声强。小球附近的流动可用准定常斯托克斯阻力处理，热传导部分则由气体与球面的温差和传热率求得。

### 黏性耗散

设球半径为 $R$，气体的平衡密度和温度为 $\rho,T$，绝热声速为 $c$。采用小球固定的模型，并取 $R\ll c/\omega$，使入射声场在小球尺度上近似均匀。记球附近未受小球扰动的入射速度为 $u(t)$。在弱声波的线性响应范围内，$R\ll\sqrt{\nu/\omega}$ 表明动量扩散时间 $R^2/\nu$ 远短于声振荡时间，故可用瞬时斯托克斯阻力，大小为 $6\pi\eta R|u|$，其中 $\eta=\rho\nu$。

维持相对流动所需的功率转化为黏性耗散。对平面行波，$p'=\rho c u$，平均入射声强为 $I=\rho c\,\overline{u^2}$。于是

$$
\overline P_\nu=6\pi\eta R\,\overline{u^2},
\qquad
\sigma_\nu=\frac{\overline P_\nu}{I}
=\frac{6\pi R\nu}{c}.
$$

### 热传导耗散与总截面

采用球面温度的振荡可忽略、球面与气体热接触良好的近似。要用准定常传热，还需 $R\ll\sqrt{\chi/\omega}$，其中 $\chi=\varkappa/(\rho c_p)$ 为气体的热扩散率，$\varkappa$ 为热导率。若 $\chi$ 与 $\nu$ 同量级，题给半径条件也保证这一点。仅由黏性尺度条件无法确定实际球面的温度响应，也无法对任意热扩散率保证准定常传热。

令 $T'(t)$ 为远离球面但仍在局部声场内的气体相对于球面的温差。距球心 $r$ 处的气体温度扰动 $\vartheta$ 满足径向拉普拉斯方程，边界值为 $\vartheta(R)=0$、$\vartheta(\infty)=T'$。由 $(r^2\partial_r\vartheta)'=0$ 得

$$
\vartheta(r)=T'\left(1-\frac{R}{r}\right),
\qquad
q=4\pi R^2\varkappa\left.\frac{\partial\vartheta}{\partial r}\right|_{r=R}
=4\pi\varkappa R T',
$$

其中 $q$ 以流入球体为正。传热造成的熵产生率到二阶为 $q(1/T-1/(T+T'))\simeq qT'/T^2$，因此平均声能耗散功率为

$$
\overline P_\chi=\frac{\overline{qT'}}{T}
=\frac{4\pi\varkappa R}{T}\overline{(T')^2}.
$$

入射声波在小球扰动区外近似绝热。定义体膨胀系数 $\alpha=-\rho^{-1}(\partial\rho/\partial T)_p$，由 $s'=c_p T'/T-\alpha p'/\rho=0$ 和 $p'=\rho c u$ 得 $T'=\alpha T c u/c_p$。于是

$$
\sigma_\chi=\frac{\overline P_\chi}{I}
=\frac{4\pi R\chi}{c}\frac{\alpha^2T c^2}{c_p}.
$$

等温声速 $c_T$ 满足 $1/c_T^2-1/c^2=\alpha^2T/c_p$，且 $c^2/c_T^2=c_p/c_v$。因而总有效吸收截面为

$$
\boxed{
\sigma=\sigma_\nu+\sigma_\chi
=\frac{2\pi R}{c}
\left[3\nu+2\chi\left(\frac{c_p}{c_v}-1\right)\right]
}.
$$

两项均具有面积量纲，分别来自球周围的黏性摩擦和振荡传热。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. The total absorption is composed of the effects of the viscosity and thermal conductivity of the gas. The former is given by the work done by the Stokes frictional force when gas moving in a sound wave flows round a sphere; as in §78, Problem 3, it is assumed that the sphere is not moved by this force. The effect of conductivity is given by the amount of heat $q$ transferred from the gas to the sphere per unit time (§78, Problem 3): the energy dissipation when an amount of heat $q$ is transferred, the temperature difference between the gas (far from the sphere) and the sphere being $T'$ , is $qT'/T$ . The total absorption cross-section is found to be

$$
\sigma = \frac {2 \pi R}{c} \left[ 3 v + 2 \chi \left(\frac {c _ {p}}{c _ {v}} - 1\right) \right].
$$

---

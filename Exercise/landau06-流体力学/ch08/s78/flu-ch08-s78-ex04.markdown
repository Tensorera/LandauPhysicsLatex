## 题面

> [中文第 6 卷 · §78 · 第 4 题 · 原书 PDF 第 356 页 · TeX](../../../../ConvertedLatex%28CN%29/06Fluid%20Mechanics/chapters/ch08-ex-s78-problems.tex) / [英文第 6 卷 · §78 · 第 4 题 · 原书 PDF 第 312 页 · TeX](../../../../ConvertedLatex%28EN%29/06Fluid%20Mechanics/chapters/ch08-ex-s78-problems.tex)

一个固体小球散射平面声波。设声波波长 $\lambda$ 远大于球半径 $R$，且球的密度远大于气体密度。沿用第 1 题的固定刚球散射近似，求小球所受的时间平均作用力。

## 解答

### 解题思路

按每个散射方向计算轴向动量的改变量。散射到角度 $\theta$ 的能量原来沿入射方向输运动量，散射后其轴向动量只剩相应的 $\cos\theta$ 投影。

### 动量平衡与角积分

设入射方向为 $\boldsymbol e$，平均入射能量密度为 $\overline E_0$，声速为 $c$。入射声强为 $c\overline E_0$，散射进立体角元 $\mathrm d\Omega$ 的平均功率为 $c\overline E_0\,\mathrm d\sigma$。此处散射近似无吸收。相应的声波动量流大小为散射功率除以 $c$。因此，这部分能量在散射前后沿入射方向的动量流之差为 $\overline E_0(1-\cos\theta)\mathrm d\sigma$。横向分量由轴对称性相互抵消，故

$$
\overline{\boldsymbol F}
=\overline E_0\boldsymbol e\int(1-\cos\theta)\,\mathrm d\sigma.
$$

第 1 题给出刚球的微分截面。令 $\mu=\cos\theta$，代入并展开

$$
\begin{aligned}
\int(1-\cos\theta)\,\mathrm d\sigma
&=\frac{2\pi\omega^4R^6}{9c^4}
\int_{-1}^{1}(1-\mu)\left(1-\frac32\mu\right)^2\,\mathrm d\mu,\\
(1-\mu)\left(1-\frac32\mu\right)^2
&=1-4\mu+\frac{21}{4}\mu^2-\frac94\mu^3.
\end{aligned}
$$

奇次项的积分为零，偶次项给出 $2+(21/4)(2/3)=11/2$。因此

$$
\boxed{
\overline{\boldsymbol F}
=\frac{11\pi\omega^4R^6}{9c^4}\,\overline E_0\,\boldsymbol e.
}
$$

系数 $11\pi\omega^4R^6/(9c^4)$ 的量纲是面积。它大于总散射截面 $7\pi\omega^4R^6/(9c^4)$，因为后向散射较强，散射波带走的轴向净动量指向入射传播方向的反向。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. The momentum transmitted per unit time from the incident wave to the sphere, i.e. the required force, is the difference between the momentum in the incident wave and the total momentum flux in the scattered wave. From the incident wave an energy flux $\sigma c\overline{E_0}$ is scattered, where $E_0$ is the energy density in the incident wave; the corresponding momentum flux is obtained by dividing by $c$ , and is therefore $\sigma \overline{E_0}$ . In the scattered wave, the momentum flux into the solid angle element $do$ is $\overline{E_{sc}} r^2 d o = \overline{E_0} d \sigma$ ; projecting this on the direction of propagation of the incident wave (which is obviously the direction of the required force), and integrating over all angles, we obtain

$$
\overline {{{E}}} _ {0} \int \cos \theta d \sigma .
$$

Thus the force on the sphere is

$$
F = \overline {{{E}}} _ {0} \int (1 - \cos \theta) d \sigma .
$$

Substituting for $d\sigma$ from Problem 1, we obtain $F = 11\pi\omega^{4}R^{6}\overline{E}_{0}/9c^{4}$ .

---

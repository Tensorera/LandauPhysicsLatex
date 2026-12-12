## 题面

> [中文第 2 卷 · §78 · 第 6 题 · 原书 PDF 第 258 页 · TeX](../../../../ConvertedLatex%28CN%29/02The%20Classical%20Theory%20of%20Fields/chapters/ch09-ex-s78-problems.tex) / [英文第 2 卷 · §78 · 第 6 题 · 原书 PDF 第 230 页 · TeX](../../../../ConvertedLatex%28EN%29/02The%20Classical%20Theory%20of%20Fields/chapters/ch09-ex-s78-problems.tex)

一束线偏振平面波被一个沿波的传播方向以速度 $v$ 运动的自由电荷散射。求实验室系中的散射角分布，以单位立体角的散射功率相对于入射能流给出微分截面。采用高斯单位制和经典弱波近似。

## 解答

### 解题思路

先用入射波的电场和磁场求电荷的横向加速度。随后用运动电荷的远区辐射场求观察者接收的功率，保留随观察方向变化的迟滞因子，再除以实验室系中的入射能流。

### 求入射波驱动的加速度

取 $x$ 轴沿电荷速度和入射波传播方向，$z$ 轴沿入射电场的偏振方向。记 $\beta=v/c$、$\gamma=(1-\beta^2)^{-1/2}$。平面波满足 $\boldsymbol H=\hat{\boldsymbol x}\times\boldsymbol E$，因此

$$
e\left(\boldsymbol E+\frac{\boldsymbol v}{c}\times\boldsymbol H\right)
=e(1-\beta)\boldsymbol E.
$$

力沿 $z$ 轴，与零阶速度垂直。这时横向动量变化率为 $\gamma m\boldsymbol w$，故

$$
\boldsymbol w=\frac{e(1-\beta)}{\gamma m}\boldsymbol E,
$$

其中 $e$、$m$ 为电荷和质量，$\boldsymbol w$ 为加速度。

### 求远区角功率和微分截面

以 $z$ 轴为极轴、从 $x$ 轴起算方位角，设散射方向 $\boldsymbol n'$ 的极角和方位角分别为 $\theta$、$\varphi$。于是 $\boldsymbol n'\cdot\hat{\boldsymbol z}=\cos\theta$，$\boldsymbol n'\cdot\hat{\boldsymbol x}=\sin\theta\cos\varphi$。令

$$
\boldsymbol\beta=\beta\hat{\boldsymbol x},\qquad
q=1-\boldsymbol n'\cdot\boldsymbol\beta
=1-\beta\sin\theta\cos\varphi.
$$

运动电荷的远区辐射场含有 $q^{-3}$，故按观察者的接收时间计算，单位立体角的功率为

$$
\frac{dP_{\mathrm{obs}}}{d\Omega}
=\frac{e^2}{4\pi c^3q^6}
\left|\boldsymbol n'\times
[(\boldsymbol n'-\boldsymbol\beta)\times\boldsymbol w]\right|^2.
$$

展开三重积有

$$
\boldsymbol n'\times[(\boldsymbol n'-\boldsymbol\beta)\times\boldsymbol w]
=(\boldsymbol n'-\boldsymbol\beta)(\boldsymbol n'\cdot\boldsymbol w)-q\boldsymbol w.
$$

利用 $\boldsymbol\beta\cdot\boldsymbol w=0$ 和 $|\boldsymbol n'-\boldsymbol\beta|^2-2q=-(1-\beta^2)$，其模平方化为

$$
w^2\bigl[q^2-(1-\beta^2)\cos^2\theta\bigr].
$$

对辐射功率作周期平均。固定观察方向下，接收时间与粒子运动时间满足 $dt_{\mathrm{obs}}=q\,dt$，而 $q$ 在所用近似下为常数，所以两种时间给出的归一化周期平均相同。代入 $w^2=e^2(1-\beta)^2(1-\beta^2)|\boldsymbol E|^2/m^2$，再除以平均入射能流 $c\langle|\boldsymbol E|^2\rangle/(4\pi)$，得

$$
\boxed{
d\sigma=
\left(\frac{e^2}{mc^2}\right)^2
\frac{(1-\beta^2)(1-\beta)^2}
{(1-\beta\sin\theta\cos\varphi)^6}
\left[(1-\beta\sin\theta\cos\varphi)^2
-(1-\beta^2)\cos^2\theta\right]d\Omega.
}
$$

取 $v=0$，分布化为 $(e^2/mc^2)^2\sin^2\theta\,d\Omega$，与静止自由电荷的线偏振散射结果一致。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

Solution: The velocity of the particle is perpendicular to the fields E and H of the incident wave, and is therefore also perpendicular to the acceleration w given to the particle. The scattered intensity is given by (73.14), where the acceleration w of the particle must be expressed in terms of the fields E and H of the incident wave by the formulas obtained in the problem in § 17. Dividing the intensity dI by the Poynting vector of the incident wave, we get the following expression for the scattering cross-section:

$$
d \sigma = \left(\frac {e ^ {2}}{m c ^ {2}}\right) ^ {2} \frac {\left(1 - \frac {v ^ {2}}{c ^ {2}}\right) \left(1 - \frac {v}{c}\right) ^ {2}}{\left(1 - \frac {v}{c} \sin \theta \cos \phi\right) ^ {6}} \left[ \left(1 - \frac {v}{c} \sin \theta \cos \phi\right) ^ {2} - \left(1 - \frac {v ^ {2}}{c ^ {2}}\right) \cos^ {2} \theta \right] d o,
$$

where $\theta$ and $\phi$ are the polar angle and azimuth of the direction n relative to a system of coordinates with Z axis along E, and X axis along v (cos(n, E) = cos $\theta$ ; cos(n, v) = sin $\theta$ cos $\phi$ ).

[Source: The Classical Theory of Fields, §78, Problem 6, English PDF pp. 230–231.]

---

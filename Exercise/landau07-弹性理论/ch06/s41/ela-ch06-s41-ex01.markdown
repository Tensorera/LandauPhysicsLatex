## 题面

> [中文第 7 卷 · §41 · 第 1 题 · 原书 PDF 第 200 页 · TeX](../../../../ConvertedLatex%28CN%29/07Theory%20of%20Elasticity/chapters/ch06-ex-s41-problems.tex)

弗朗克指标 $n=1$ 的直线向错沿垂直于其轴线的方向运动。求作用在向错上的力。（H. Imura、K. Okano，1973）

## 解答

### 解题思路

在向错的静止系中，相对流动使流体元不断经过不同取向的区域，指向矢必须随之转动。由转动黏度求出这一过程的耗散功率，再用功率平衡确定阻力。

### 分子场和耗散功率

取向错沿 $z$ 轴。按题解采用的均匀相对流近似，在向错静止系中令液晶速度为 $v\boldsymbol e_x$。取图 27(a) 的径向向错，$\boldsymbol n=(\cos\varphi,\sin\varphi,0)$，其中 $\varphi$ 为 $xy$ 平面内的极角。稳态下 $\partial_t\boldsymbol n=0$，且均匀流的应变率和涡量均为零。指向矢动力学由此化为

$$
v\partial_x\boldsymbol n=\frac{\boldsymbol h}{\gamma},
$$

其中 $\boldsymbol h$ 是垂直于指向矢的分子场，$\gamma$ 为转动黏度。在线性阻力计算中，用静止向错的指向矢场计算等式左边的一阶项。由

$$
\partial_x\boldsymbol n
=(\boldsymbol e_z\times\boldsymbol n)\,\partial_x\varphi,
\qquad
\partial_x\varphi=-\frac{y}{x^2+y^2},
$$

得到单位体积耗散功率

$$
2\mathcal R=\frac{|\boldsymbol h|^2}{\gamma}
=\gamma v^2\frac{\sin^2\varphi}{r^2},
\qquad r=\sqrt{x^2+y^2}.
$$

令 $a$ 为向错芯的内截断尺度，$R$ 为运动区域的横向尺度。单位向错长度的耗散功率为

$$
P_\ell=\gamma v^2\int_a^R\frac{\mathrm dr}{r}
\int_0^{2\pi}\sin^2\varphi\,\mathrm d\varphi
=\pi\gamma v^2\ln\frac Ra.
$$

图 27(b) 的环形向错可写成 $\boldsymbol n=(-\sin\varphi,\cos\varphi,0)$。它仍满足 $\partial_x\boldsymbol n=(\boldsymbol e_z\times\boldsymbol n)\partial_x\varphi$，因此两种向错的耗散相同。

### 阻力的大小和方向

在静止液晶中，若向错以速度 $\boldsymbol U$ 运动，则 $|\boldsymbol U|=v$。维持匀速运动的外力对单位长度做功的功率为 $f_\ell v$，等于上面的耗散功率。液晶对向错的阻力方向与 $\boldsymbol U$ 相反，故单位长度上的阻力为

$$
\boxed{\boldsymbol f_{\mathrm{阻}}=-\pi\gamma\ln\frac Ra\,\boldsymbol U.}
$$

维持匀速所需的外力与此等大反向。对数来自芯外的取向梯度，结果给出了均匀相对流近似下的对数项。

## 原始解答

> 本题按中文版收录，以下为中文原解的扫描识别文本。 公式和符号可对照上方原页链接核查。

解:考虑向错在坐标系内静止且与 z 轴重合,而液体以恒定速度 v 沿 x 轴运动.在此坐标系内,向错中的分布 $\boldsymbol{n}(\boldsymbol{r})$ 是稳恒的,且由以下公式(图 27(a) 所示具有径向指向矢流线的向错)给出:

$$
n _ {x} = \cos \varphi , \quad n _ {y} = \sin \varphi ,
$$

其中极角 $\varphi = \arctan (y / x)$ . 由于是均匀流动，在方程(40.3)中，我们有 $\partial n / \partial t = 0$ 及 $v_{ik} = 0$ ，于是该方程成为：

$$
v \frac {\partial \boldsymbol {n}}{\partial x} = \frac {\boldsymbol {h}}{\gamma}.
$$

由此,我们求得因运动而产生的弱分子场

$$
\boldsymbol {h} = \gamma v \boldsymbol {v} \times \boldsymbol {n} \frac {\partial \varphi}{\partial x},
$$

其中 $\pmb{v}$ 为 $z$ 轴方向的单位矢量（不存在运动时，分子场 $\pmb{h} = 0$ ，因为静止向错是介质的平衡态).耗散函数为

$$
2 R = \frac {\boldsymbol {h} ^ {2}}{\gamma} = \gamma v ^ {2} \left(\frac {\partial \varphi}{\partial x}\right) ^ {2} = \gamma v ^ {2} \frac {y ^ {2}}{\left(x ^ {2} + y ^ {2}\right) ^ {2}}.
$$

单位长度的向错在单位时间内耗散的能量由以下积分给出：

$$
\int 2 R \mathrm{d} x \mathrm{d} y = \pi \gamma v ^ {2} L, \quad L = \ln \frac {R}{a},
$$

其中 $R$ 为运动区域的横向尺度, $a$ 为分子尺度. 这一耗散应由作用于向错的力 $\pmb{f}$ 所作的功 $vf$ 来补偿. 因此我们求出

$$
f = \pi \gamma v L.
$$

对于具有圆形流线的向错(见图27(b)),也可得到同样结果.

---

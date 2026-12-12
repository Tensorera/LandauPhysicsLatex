## 题面

> [中文第 2 卷 · §78 · 第 5 题 · 原书 PDF 第 257 页 · TeX](../../../../ConvertedLatex%28CN%29/02The%20Classical%20Theory%20of%20Fields/chapters/ch09-ex-s78-problems.tex) / [英文第 2 卷 · §78 · 第 5 题 · 原书 PDF 第 230 页 · TeX](../../../../ConvertedLatex%28EN%29/02The%20Classical%20Theory%20of%20Fields/chapters/ch09-ex-s78-problems.tex)

设入射光在实验室系中的角频率为 $\omega$，自由电荷在该系中以速度 $\boldsymbol v$ 运动。求散射光在实验室系中的角频率 $\omega'$。在经典弱波散射近似下，以同一个平均速度描述散射前后的电荷，在它的静止系中散射保持频率不变。

## 解答

### 解题思路

入射和出射波在电荷静止系中的频率相同。用波四矢量和电荷四速度的内积分别表示这两个频率，即可直接得到实验室系中的频率比。

### 用频率的洛伦兹变换求解

令入射、散射方向的单位矢量分别为 $\boldsymbol n$、$\boldsymbol n'$，它们与 $\boldsymbol v$ 的夹角分别为 $\theta$、$\theta'$。取 $U=\gamma(1,\boldsymbol v/c)$ 为电荷的无量纲四速度，$k=(\omega/c)(1,\boldsymbol n)$ 为入射波四矢量，$k'=(\omega'/c)(1,\boldsymbol n')$ 为散射波四矢量。采用度规号差 $(+,-,-,-)$，电荷静止系中测得的入射频率为

$$
\omega_* = c\,k\cdot U
=\gamma\omega\left(1-\frac{v}{c}\cos\theta\right).
$$

对出射波也用同一个 $U$，并令 $\omega'_*=\omega_*$。消去共同的 $\gamma$，得到

$$
\boxed{
\omega'=\omega\,
\frac{1-(v/c)\cos\theta}{1-(v/c)\cos\theta'}.
}
$$

当 $v=0$ 或 $\cos\theta'=\cos\theta$ 时，实验室系中的频率也保持不变。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

Solution: In a system of coordinates in which the charge is at rest, the frequency of the light does not change on scattering $(\omega = \omega')$ . This relation can be written in invariant form as

$$
k _ {i} ^ {\prime} u ^ {\prime i} = k _ {i} u ^ {i},
$$

where $u^i$ is the four-velocity of the charge. From this we find without difficulty

$$
\omega^ {\prime} \left(1 - \frac {v}{c} \cos \theta^ {\prime}\right) = \omega \left(1 - \frac {v}{c} \cos \theta\right),
$$

where $\theta$ and $\theta'$ are the angles made by the incident and scattered waves with the direction of motion ( $v$ is the velocity of the charge).

[Source: The Classical Theory of Fields, §78, Problem 5, English PDF p. 230.]

---

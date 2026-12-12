## 题面

> [中文第 1 卷 · §41 · 第 1 题 · 原书 PDF 第 153 页 · TeX](../../../../ConvertedLatex%28CN%29/01Mechanics/chapters/ch07-ex-s41-problems.tex) / [英文第 1 卷 · §41 · 第 1 题 · 原书 PDF 第 161 页 · TeX](../../../../ConvertedLatex%28EN%29/01Mechanics/chapters/ch07-ex-s41-problems.tex)

对称陀螺处在势能为 $U(\varphi,\theta)$ 的外力场中，其中 $\psi,\varphi,\theta$ 为欧拉角。消去循环坐标 $\psi$，求罗斯函数。

## 解答

### 解题思路

势能与 $\psi$ 无关，而动能只含 $\dot\psi$，所以它的共轭动量 $p_\psi$ 守恒。先由 $p_\psi$ 解出 $\dot\psi$，再仅对这一个速度作勒让德变换。

### 消去自转角速度

记 $I_1'$ 为关于垂直于对称轴的主轴的转动惯量，$I_3$ 为关于对称轴的转动惯量。按欧拉角表示，陀螺的横向角速度平方为 $\dot\theta^2+\dot\varphi^2\sin^2\theta$，沿对称轴的角速度为 $\dot\psi+\dot\varphi\cos\theta$。因此

$$
L=\frac{I_1'}2
\left(\dot\theta^2+\dot\varphi^2\sin^2\theta\right)
+\frac{I_3}2(\dot\psi+\dot\varphi\cos\theta)^2
-U(\varphi,\theta).
$$

英文材料写动能时漏掉了欧拉角上的时间导数点。动能中的这些量是角速度分量，因而必须由欧拉角的时间导数组成。

由于 $\partial L/\partial\psi=0$，欧拉–拉格朗日方程给出 $\dot p_\psi=0$。由共轭动量的定义，

$$
p_\psi=I_3(\dot\psi+\dot\varphi\cos\theta),
\qquad
\dot\psi=\frac{p_\psi}{I_3}-\dot\varphi\cos\theta.
$$

按本节的符号约定，罗斯函数为 $R=p_\psi\dot\psi-L$。将上式代入，轴向动能变为 $p_\psi^2/(2I_3)$，而 $p_\psi\dot\psi=p_\psi^2/I_3-p_\psi\dot\varphi\cos\theta$。合并得

$$
\boxed{
R=\frac{p_\psi^2}{2I_3}
-p_\psi\dot\varphi\cos\theta
-\frac{I_1'}2\left(\dot\theta^2+\dot\varphi^2\sin^2\theta\right)
+U(\varphi,\theta)
}.
$$

对给定的守恒动量 $p_\psi$，第一项是常数，求 $\theta,\varphi$ 的运动方程时可以略去。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. The Lagrangian is $L = \frac{1}{2} I'_{1}(\theta^{2} + \phi^{2} \sin^{2}\theta) + \frac{1}{2} I_{3}(\psi + \phi \cos \theta)^{2} - U(\phi, \theta)$ ; see §35, Problem 1. The Routhian is

$$
R = p _ {\psi} \dot {\psi} - L = \frac {p _ {\psi} ^ {2}}{2 I _ {3}} - p _ {\psi} \dot {\phi} \cos \theta - \frac {1}{2} I _ {1} ^ {\prime} (\dot {\theta} ^ {2} + \dot {\phi} ^ {2} \sin^ {2} \theta) + U (\phi , \theta);
$$

the first term is a constant and may be omitted.

[Source: Mechanics, §41, Problem 1, English PDF pp. 161–162.]

---

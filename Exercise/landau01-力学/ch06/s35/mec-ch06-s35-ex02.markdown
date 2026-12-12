## 题面

> [中文第 1 卷 · §35 · 第 2 题 · 原书 PDF 第 130 页 · TeX](../../../../ConvertedLatex%28CN%29/01Mechanics/chapters/ch06-ex-s35-problems.tex) / [英文第 1 卷 · §35 · 第 2 题 · 原书 PDF 第 140 页 · TeX](../../../../ConvertedLatex%28EN%29/01Mechanics/chapters/ch06-ex-s35-problems.tex)

在第 1 题的下端点固定的对称重陀螺中，试求陀螺轴保持竖直、绕自身对称轴转动的稳定条件。

## 解答

### 解题思路

对质心在固定点正上方的竖直自转，体轴与竖直轴重合，因而两个守恒角动量分量相等。将这个关系代入有效势，再比较小倾角时自转项与重力项的二次系数，临界等号则继续检查高阶项。

### 竖直向上自转的临界转速

沿用第 1 题的记号。$\theta$ 为由固定点指向质心的对称轴与竖直向上的夹角，$\mu$ 为质量，$l$ 为质心到固定点的距离，$I_1'=I_1+\mu l^2$ 和 $I_3$ 分别为对固定点的横向和轴向主转动惯量。竖直向上自转时 $\theta=0$，有

$$
M_Z=M_3,\qquad M_3=I_3\Omega_3,\qquad E'=0,
$$

其中 $\Omega_3$ 为陀螺的轴向角速度。记 $G=\mu gl$，令 $u=\cos\theta$。在 $M_Z=M_3$ 的条件下，有效势可化为

$$
U_{\mathrm{eff}}(\theta)
=\frac{M_3^2}{2I_1'}\frac{(1-u)^2}{1-u^2}-G(1-u)
=(1-u)\left(\frac{M_3^2}{2I_1'(1+u)}-G\right).
$$

靠近 $\theta=0$ 时，$1-u=\theta^2/2+O(\theta^4)$，所以

$$
U_{\mathrm{eff}}(\theta)
=\left(\frac{M_3^2}{8I_1'}-\frac{G}{2}\right)\theta^2
+O(\theta^4).
$$

二次系数为正时，有效势在竖直位置有二次极小值，小扰动下的倾角有界。二次系数为负时，有效势随小倾角增大而下降，满足 $M_Z=M_3$ 的微小倾斜即可使陀螺轴继续远离竖直位置。因而具有严格二次恢复项的稳定条件是

$$
\boxed{M_3^2>4I_1'\mu gl},
\qquad
\boxed{\Omega_3^2>\frac{4I_1'\mu gl}{I_3^2}}.
$$

### 临界等号的稳定性

当 $M_3^2=4I_1'G$ 时，二次项消失，但精确有效势为

$$
U_{\mathrm{eff}}(\theta)
=G\frac{(1-\cos\theta)^2}{1+\cos\theta}
=\frac{G}{8}\theta^4+O(\theta^6).
$$

所以临界自转仍有四次势垒。给定任意小的倾角上界 $\varepsilon>0$，在 $\theta=\varepsilon$ 处，临界守恒量对应的有效势严格为正。该点的有效势连续依赖于 $M_Z,M_3$，故初态充分接近临界竖直自转时，即使这两个守恒量略有改变，$E'$ 仍低于该处的有效势，陀螺轴便到不了 $\varepsilon$。又因轴向角速度 $M_3/I_3$ 守恒，横向角速度的平方满足

$$
\frac{I_1'}2|\boldsymbol\Omega_\perp|^2=E'+G(1-\cos\theta),
$$

轴向和横向角速度也都能保持在原运动附近。因此，临界等号若按完整非线性方程判断，竖直自转的倾角和角速度仍稳定。

线性化在临界点给出不同的判据。令 $w$ 为轴线小倾斜的两个水平分量组成的复数，取绕竖直向上的右手方向为正。对固定点的角动量方程在线性阶给出

$$
I_1'\ddot w-\mathrm i M_3\dot w-Gw=0.
$$

其中陀螺项来自轴向角动量随对称轴转动，$-Gw$ 对应质心在支点上方时的重力倾倒效应。临界时特征根重合于 $\mathrm i M_3/(2I_1')$，一般解含 $t\exp(\mathrm i M_3t/(2I_1'))$ 项。因此，若要求所有线性扰动有界，应取上面的严格不等式。

若取质心在固定点正下方的竖直姿态，则 $\theta=\pi$，重力势能已处于最低点。守恒量 $E-M_3^2/(2I_3)+G$ 等于非负的横向转动动能与 $G(1+\cos\theta)$ 之和，因而该姿态的稳定性没有最低自转速率要求。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. For $\theta = 0$ , the $x_{3}$ and $Z$ axes coincide, so that $M_{3} = M_{s}$ , $E' = 0$ . Rotation about this axis is stable if $\theta = 0$ is a minimum of the function $U_{ett}(\theta)$ . For small $\theta$ we have $U_{ett} \approx (M_{s}^{2}/8I_{1}^{\prime}-\frac{1}{2}\mu gl)\theta^{2}$ , whence the condition for stability is $M_{3}^{2} > 4I_{1}^{\prime}\mu gl$ or $\Omega_{s}^{2} > 4I_{1}^{\prime}\mu gl / I_{s}^{2}$ .

[Source: Mechanics, §35, Problem 2, English PDF p. 140.]

---

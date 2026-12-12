## 题面

> [中文第 4 卷 · §81 · 第 5 题 · 原书 PDF 第 342 页 · TeX](../../../../ConvertedLatex%28CN%29/04Quantum%20Electrodynamics/chapters/ch09-ex-s81-problems.tex) / [英文第 4 卷 · §81 · 第 5 题 · 原书 PDF 第 342 页 · TeX](../../../../ConvertedLatex%28EN%29/04Quantum%20Electrodynamics/chapters/ch09-ex-s81-problems.tex)

在极端相对论极限下，求正电子被电子散射时，入射自旋平行与反平行的微分截面之比。与第 4 题一样，在质心系中比较自旋方向，对末态螺旋性求和。电子和正电子的正螺旋性均指自旋沿各自的动量方向。

## 解答

### 解题思路

电子–正电子散射的直接图和湮灭图可由电子–电子散射的直接图和交换图交叉得到。应先交叉固定初末态螺旋性的振幅，再对物理末态求和，因为交叉会把一条原来的末态电子线变成给定螺旋性的入射正电子线。

### 交叉关系与螺旋性权重

标记反应为 $e^-(p_1)e^+(p_2)\to e^-(p_3)e^+(p_4)$，定义

$$
s=(p_1+p_2)^2,\qquad t=(p_1-p_3)^2,\qquad
u=(p_1-p_4)^2.
$$

忽略质量后 $s+t+u=0$。把第 4 题电子–电子散射的四条腿记作 $k_1,k_2\to k_3,k_4$，交叉取

$$
(k_1,k_2,k_3,k_4)=(p_1,-p_4,p_3,-p_2).
$$

因此原过程的不变量 $(s_{\rm ee},t_{\rm ee},u_{\rm ee})$ 变为 $(u,t,s)$。原来的 $t_{\rm ee}$ 道仍是直接散射，$u_{\rm ee}$ 道变成 $s$ 道湮灭。在线路的手征性固定时，无质量电子与正电子的物理螺旋性相反。若 $h_1,h_2=\pm1$ 为本题的入射螺旋性，则原电子线 $k_1$ 和 $k_4$ 的螺旋性分别为 $h_1$ 和 $-h_2$。

第 4 题的固定螺旋性权重可据此逐项使用：

- 若 $h_1=h_2$，则 $k_4$ 的螺旋性与 $k_1$ 相反。原过程只有初态螺旋性相反时的直接图能满足这一条件，其权重 $u_{\rm ee}^2/t_{\rm ee}^2$ 变为 $s^2/t^2$。本题的湮灭图在这组入射螺旋性下为零。
- 若 $h_1=-h_2$，则 $k_4$ 与 $k_1$ 的螺旋性相同。原过程初态螺旋性相同时的两图干涉给出 $s_{\rm ee}^2(1/t_{\rm ee}+1/u_{\rm ee})^2$，交叉后为 $u^2(1/t+1/s)^2$。原过程初态螺旋性相反时的交换图也满足条件，它给出另一组末态螺旋性，权重 $t_{\rm ee}^2/u_{\rm ee}^2$ 变为 $t^2/s^2$。

因此，提去相同的总体因子，两种入射螺旋性的权重为

$$
W_{\rm 同}=\frac{s^2}{t^2},\qquad
W_{\rm 反}=u^2\left(\frac1t+\frac1s\right)^2+\frac{t^2}{s^2}.
$$

在上述不变量定义下，材料所列平方振幅的 $1/u^2$ 和 $1/(tu)$ 不能直接用作本题的湮灭项和干涉项，因为湮灭虚光子的四动量是 $p_1+p_2$，传播子分母是 $s$。沿用电子–电子式时，须同时交叉不变量和外线螺旋性。

### 平行与反平行自旋的截面比

质心系中电子和正电子的入射动量反向，故平行自旋对应相反螺旋性，反平行自旋对应相同螺旋性。这给出

$$
\begin{aligned}
\frac{\mathrm d\sigma_{\uparrow\uparrow}}
{\mathrm d\sigma_{\uparrow\downarrow}}
&=\frac{W_{\rm 反}}{W_{\rm 同}}
=\frac{u^2(s+t)^2+t^4}{s^4}\\
&=\frac{u^4+t^4}{s^4}.
\end{aligned}
$$

设 $\theta$ 为质心系中入射电子与出射电子的动量夹角，代入 $t=-s(1-\cos\theta)/2$、$u=-s(1+\cos\theta)/2$，得

$$
\boxed{
\frac{\mathrm d\sigma_{\uparrow\uparrow}}
{\mathrm d\sigma_{\uparrow\downarrow}}
=\frac{1+6\cos^2\theta+\cos^4\theta}{8}.
}
$$

它与第 4 题的比值相同，在 $\theta=\pi/2$ 时取最小值 $1/8$。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. In this case we have to calculate, instead of (81.4),

$$
\left| M _ {f i} \right| ^ {2} \rightarrow 16 \pi^ {2} e ^ {4} \left\{\frac {1}{t ^ {2}} \operatorname{tr} \left(\rho^ {\prime} - \gamma^ {\mu} \rho - \gamma^ {\nu}\right) \operatorname{tr} \left(\rho_ {+} \gamma_ {\mu} \rho_ {+} ^ {\prime} \gamma_ {\nu}\right) - \frac {1}{t u} \operatorname{tr} \left(\rho_ {-} ^ {\prime} \gamma^ {\mu} \rho_ {-} \gamma^ {\nu} \rho_ {+} \gamma_ {\mu} \rho_ {+} ^ {\prime} \gamma_ {\nu}\right) + \dots \right\};
$$

the remaining terms are obtained by interchanging $\rho_{+}$ and $\rho_{-}^{\prime}$ . The density matrices are

$$
\begin{array}{l l} \rho_ {-} = \frac {1}{2} (\gamma p _ {-}) (1 - 2 \lambda_ {-} \gamma^ {5}), & \rho_ {+} = \frac {1}{2} (\gamma p _ {+}) (1 + 2 \lambda_ {+} \gamma^ {5}), \\ \rho_ {-} ^ {\prime} = \frac {1}{2} \gamma p _ {-} ^ {\prime}, & \rho_ {+} ^ {\prime} = \frac {1}{2} \gamma p _ {+} ^ {\prime}, \end{array}
$$

where $\lambda_{+},\lambda_{-} = \pm \frac{1}{2}$ (and for the positron, as for the electron, $\lambda_{+} = \frac{1}{2}$ denotes that the spin is parallel to the momentum). The result of the calculation is

$$
\frac {d \sigma}{d t} \propto \left(\frac {s ^ {2} + u ^ {2}}{t ^ {2}} + \frac {s ^ {2} + t ^ {2}}{u ^ {2}} + \frac {2 s ^ {2}}{t u}\right) - 4 \lambda_ {+} \lambda_ {-} \left(\frac {s ^ {2} - u ^ {2}}{t ^ {2}} + \frac {s ^ {2} - t ^ {2}}{u ^ {2}} + \frac {2 s ^ {2}}{t u}\right).
$$

Hence we find for the ratio of cross-sections the same value as formula (1), Problem 4.

---

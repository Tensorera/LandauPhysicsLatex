## 题面

> [中文第 7 卷 · §19 · 第 4 题 · 原书 PDF 第 97 页 · TeX](../../../../ConvertedLatex%28CN%29/07Theory%20of%20Elasticity/chapters/ch02-ex-s19-problems.tex) / [英文第 7 卷 · §19 · 第 4 题 · 原书 PDF 第 97 页 · TeX](../../../../ConvertedLatex%28EN%29/07Theory%20of%20Elasticity/chapters/ch02-ex-s19-problems.tex)

一根等截面圆杆在平面内发生大挠度弯曲。杆的两端由支座 $A$、$C$ 支承，支点间距为 $L_0$。在杆的中点 $B$ 施加大小为 $f$ 的横向集中力。求杆的形状。取图 17 所示的对称布置，载荷垂直于支点连线 $AC$。

## 解答

### 解题思路

先求对称杆形的左半段 $AB$。光滑支座的反力垂直于支点处的杆轴，且支点弯矩为零，因此可用支点处的切线和曲率确定第一积分，再要求半段在 $AC$ 上的投影等于 $L_0/2$。

### 支点反力与半段杆形

采用图 17 解法所用的光滑支承模型，支座只传递垂直于接触处杆轴的反力，支点处弯矩为零。以 $A$ 为原点，取 $x$ 轴沿 $A$ 处指向 $B$ 的切线，$y$ 轴沿其法线并指向杆弯曲的一侧。设 $y$ 轴与 $A$ 指向 $C$ 的方向夹角为 $\theta_0$。以 $l$ 为从 $A$ 量起的弧长，定义切线转角 $\theta$，使 $dx/dl=\sin\theta$、$dy/dl=\cos\theta$。

取 $X$ 沿 $AC$，$Y$ 沿载荷方向。两支座反力的 $Y$ 分量各为 $-f/2$。$AB$ 段的内力 $\mathbf F=F\mathbf e_y$ 等于 $A$ 点反力的相反向量，故

$$
-F\sin\theta_0=\frac f2,\qquad
F=-\frac{f}{2\sin\theta_0}.
$$

设 $EI$ 为弯曲刚度。$AB$ 段没有分布载荷，内力恒定，弯矩平衡给出 $EI\,\theta''=F\sin\theta$，其中撇号表示对 $l$ 求导。在 $A$ 处，$\theta=\pi/2$ 且 $\theta'=0$。将方程乘以 $\theta'$ 后积分，得到

$$
\frac{EI}{2}(\theta')^2=-F\cos\theta
=\frac{f}{2\sin\theta_0}\cos\theta.
$$

中点 $B$ 处的切线平行于 $AC$，所以 $\theta(B)=\theta_0$。沿 $A$ 到 $B$ 的方向 $\theta$ 递减。记 $b=\sqrt{EI\sin\theta_0/f}$，取 $\theta'$ 的负根，并积分两个切线分量，得到

$$
\begin{aligned}
l(\theta)&=b\int_\theta^{\pi/2}\frac{du}{\sqrt{\cos u}},\\
x(\theta)&=2b\sqrt{\cos\theta},\\
y(\theta)&=b\int_\theta^{\pi/2}\sqrt{\cos u}\,du,
\qquad \theta_0\leq\theta\leq\frac{\pi}{2}.
\end{aligned}
$$

上下限由 $A$ 处的 $\theta=\pi/2$ 决定。积分下限必须随当前点的转角改变，才能使 $l$ 和 $y$ 在 $A$ 处都等于零。

### 跨距条件与完整曲线

在沿跨距和载荷方向的坐标中，

$$
X=x\sin\theta_0+y\cos\theta_0,\qquad
Y=x\cos\theta_0-y\sin\theta_0.
$$

切线在 $AC$ 方向上的投影为 $dX/dl=\cos(\theta-\theta_0)$。因此确定 $\theta_0$ 的方程是

$$
\frac{L_0}{2}
=b\int_{\theta_0}^{\pi/2}
\frac{\cos(u-\theta_0)}{\sqrt{\cos u}}\,du.
$$

中英文材料的这一式都把分母写成了 $\sqrt{\sin u}$。在这里所用的角度定义下，第一积分给出 $dl=-b\,d\theta/\sqrt{\cos\theta}$，因此分母应为 $\sqrt{\cos u}$。也可直接代入 $x(\theta_0)$ 和 $y(\theta_0)$ 检验跨距条件。右半段 $BC$ 由左半段关于 $X=L_0/2$ 反射得到，即将左半段每一点 $(X,Y)$ 映为 $(L_0-X,Y)$。

### 载荷极大值与失稳条件

令 $\beta=\pi/2-\theta_0$，即支点切线相对于 $AC$ 的倾角，并记

$$
P(\beta)=\int_0^\beta\frac{\cos(\beta-u)}{\sqrt{\sin u}}\,du,\qquad
Q(\beta)=\int_0^\beta\frac{\sin(\beta-u)}{\sqrt{\sin u}}\,du.
$$

跨距条件与中点挠度 $Y_B$ 给出

$$
f(\beta)=\frac{4EI}{L_0^2}\cos\beta\,P(\beta)^2,\qquad
Y_B(\beta)=\frac{L_0}{2}\frac{Q(\beta)}{P(\beta)}.
$$

当 $\beta\to0$ 时，$P(\beta)\sim2\sqrt{\beta}$，所以载荷从零随倾角增大而上升。当 $\beta\to\pi/2$ 时，$P(\beta)$ 有有限正极限，$\cos\beta$ 趋于零，故载荷必在中途达到极大值。

中点挠度随 $\beta$ 增大。为验证这一点，令 $w(u)=1/\sqrt{\sin u}$，则 $Q'=P$、$P'=w(\beta)-Q$，这里撇号表示对 $\beta$ 求导。因此

$$
\left(\frac{Q}{P}\right)'=\frac{P^2+Q^2-w(\beta)Q}{P^2}>0.
$$

最后的不等式来自 $P^2+Q^2=\int_0^\beta\int_0^\beta w(u)w(v)\cos(u-v)\,dv\,du$。在此区间 $w(v)\geq w(\beta)$，而 $\int_0^\beta\cos(u-v)\,dv=\sin u+\sin(\beta-u)$，故该二重积分严格大于 $w(\beta)Q$。

在杆可相对光滑支座滑移、支点间所占弧长可以改变的模型中，沿这族平衡形状增大 $Y_B$ 是允许的扰动。载荷极大值之后，若 $df/dY_B<0$，则沿此变形方向的势能二阶变化为负，恒定外力下的平衡失稳，杆会向支座之间继续下陷。若将题面的“两端”理解为固定在支座上的两个材料端点，且另给不可伸长的杆长 $L$，还须满足 $2l(\theta_0)=L$。在这一约束下，不能直接用上述滑移分支的载荷极大值判断失稳。若采用固定铰支，铰支反力也未必垂直于端部切线。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. We take the co-ordinate axes as shown in Fig. 17. The force $\mathbf{F}$ is constant on each of the segments $AB$ and $BC$ , and on each is perpendicular to the direction of the rod at the point of support $A$ or $C$ . The difference between the values of $\mathbf{F}$ on $AB$ and $BC$ is $\mathbf{f}$ , and so we conclude that, on $AB$ , $F \sin \theta_0 = -\frac{1}{2} f$ , where $\theta_0$ is the angle between the $y$ -axis and the line $AC$ . At the point $A (l=0)$ we have the conditions $\theta = \frac{1}{2} \pi$ and $M = 0$ , i.e. $\theta' = 0$ , so that on $AB$

$$
l = \sqrt {\frac {E I \sin \theta_ {0}}{f}} \int_ {\theta} ^ {\frac {1}{2} \pi} \frac {\mathrm{d} \theta}{\sqrt {\cos \theta}}, \quad x = 2 \sqrt {\frac {E I \sin \theta_ {0} \cos \theta}{f}},
$$

$$
y = \sqrt {\frac {E I \sin \theta_ {0}}{f}} \int_ {\theta} ^ {\frac {1}{2} \pi} \sqrt {\cos \theta} d \theta .
$$

The angle $\theta_{0}$ is determined from the condition that the projection of AB on the straight line AC must be $\frac{1}{2}L_{0}$ , whence

$$
\frac {1}{2} L _ {0} = \sqrt {\frac {E I \sin \theta_ {0}}{f}} \int_ {\theta_ {0}} ^ {\frac {1}{2} \pi} \frac {\cos (\theta - \theta_ {0})}{\sqrt {\sin \theta}} d \theta .
$$

For some value $\theta_{0}$ lying between 0 and $\frac{1}{2}\pi$ the derivative $\mathrm{d}f/\mathrm{d}\theta_{0}(f$ being regarded as a function of $\theta_{0}$ ) passes through zero to positive values. A further decrease in $\theta_{0}$ , i.e. increase in the deflection, would mean a decrease in f. This means that the solution found here becomes unstable, the rod collapsing between the supports.

---

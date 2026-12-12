## 题面

> [中文第 7 卷 · §19 · 第 2 题 · 原书 PDF 第 96 页 · TeX](../../../../ConvertedLatex%28CN%29/07Theory%20of%20Elasticity/chapters/ch02-ex-s19-problems.tex) / [英文第 7 卷 · §19 · 第 2 题 · 原书 PDF 第 95 页 · TeX](../../../../ConvertedLatex%28EN%29/07Theory%20of%20Elasticity/chapters/ch02-ex-s19-problems.tex)

如图 15，一根原来笔直的细弹性杆一端固支，另一端自由。自由端受到大小为 $f$、方向垂直于未变形杆轴的集中力，杆在平面内发生大挠度弯曲。求变形后杆的形状。

![原书图 15](<../../../../ConvertedLatex(CN)/07Theory of Elasticity/images/p0096-1712.jpg>)

## 解答

### 解题思路

全杆只有自由端的集中力，所以可以沿全长使用同一个切线角第一积分。自由端不受力偶，曲率为零，这能用自由端切线角表示积分常数。再用总弧长确定这个未知角。

### 端部条件与自由端切线角

取固支端为坐标原点，$x$ 轴沿未变形杆轴，$y$ 轴沿外力方向。设 $L$ 为杆长，$l$ 为从固支端起算的弧长，$\theta(l)$ 为切线从 $+y$ 朝 $+x$ 量取的角，$B=EI$ 为弯曲刚度。沿用上一题的大转角细杆模型，忽略中心线的伸长和剪切变形。边界条件为

$$
\theta(0)=\frac{\pi}{2},\qquad \theta'(L)=0.
$$

令 $\theta_0=\theta(L)$。内力沿全杆等于自由端力，故第一积分取值为

$$
\frac B2(\theta')^2+f\cos\theta=f\cos\theta_0.
$$

在从未加载直杆连续弯下的平衡分支上，$\theta$ 从 $\pi/2$ 减至 $\theta_0$，在内部取 $\theta'<0$。分离变量，得到

$$
l=\sqrt{\frac{B}{2f}}\int_\theta^{\pi/2}
\frac{\mathrm dt}{\sqrt{\cos\theta_0-\cos t}}.
$$

在自由端令 $l=L$、$\theta=\theta_0$，于是

$$
\boxed{
L=\sqrt{\frac{B}{2f}}\int_{\theta_0}^{\pi/2}
\frac{\mathrm dt}{\sqrt{\cos\theta_0-\cos t}}.
}
$$

对于 $f>0$，这个分支上 $0<\theta_0<\pi/2$。令 $c_0=\cos\theta_0$，代换 $\cos t=c_0 u$，上式的积分变为

$$
\sqrt{c_0}\int_0^1
\frac{\mathrm du}{\sqrt{1-u}\sqrt{1-c_0^2u^2}}.
$$

它随 $c_0$ 从 $0$ 增至 $1$ 时严格递增，由零趋于无穷大，因而给定 $L$、$f$ 和 $B$ 后，这个分支的自由端角唯一确定。

### 中心线的参数式

由 $\mathrm dx/\mathrm dl=\sin\theta$、$\mathrm dy/\mathrm dl=\cos\theta$，并令固支端坐标为零，得到

$$
\begin{aligned}
x(\theta)&=\sqrt{\frac{B}{2f}}
\int_\theta^{\pi/2}\frac{\sin t\,\mathrm dt}{\sqrt{\cos\theta_0-\cos t}},\\
y(\theta)&=\sqrt{\frac{B}{2f}}
\int_\theta^{\pi/2}\frac{\cos t\,\mathrm dt}{\sqrt{\cos\theta_0-\cos t}}.
\end{aligned}
$$

第一项用 $\cos\theta_0-\cos t$ 作变量，可积成

$$
\boxed{
\begin{aligned}
x(\theta)&=\sqrt{\frac{2B}{f}}
\left[\sqrt{\cos\theta_0}-\sqrt{\cos\theta_0-\cos\theta}\right],\\
y(\theta)&=\sqrt{\frac{B}{2f}}
\int_\theta^{\pi/2}
\frac{\cos t\,\mathrm dt}{\sqrt{\cos\theta_0-\cos t}},
\qquad \theta_0\le\theta\le\frac{\pi}{2}.
\end{aligned}
}
$$

在小载荷极限，可令 $\beta=\pi/2-\theta$ 并取 $\sin\theta\simeq1$。此时 $B\beta''=-f$，由 $\beta(0)=0$ 和 $\beta'(L)=0$ 得 $\beta(l)\simeq f(Ll-l^2/2)/B$。将 $\mathrm dy/\mathrm dl\simeq\beta$ 沿杆长积分，得到 $y(L)\simeq fL^3/(3EI)$，与悬臂杆的小挠度结果一致。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. We have $\mathbf{F} = \text{constant} = \mathbf{f}$ everywhere on the rod. At the clamped end $(l = 0)$ , $\theta = \frac{1}{2}\pi$ , and at the free end $(l = L$ , the length of the rod) $M = 0$ , i.e. $\theta' = 0$ . Putting $\theta(L) \equiv \theta_0$ , we have in (1), Problem 1, $c_1 = f \cos \theta_0$ and

$$
l = \sqrt {(\frac {1}{2} E I / f)} \int_ {\theta} ^ {\frac {1}{2} \pi} \frac {\mathrm{d} \theta}{\sqrt {(\cos \theta_ {0} - \cos \theta)}}.
$$

Hence we obtain the equation for $\theta_{0}$ :

$$
L = \sqrt {(\frac {1}{2} E I / f)} \int_ {\theta_ {0}} ^ {\frac {1}{2} \pi} \frac {\mathrm{d} \theta}{\sqrt {(\cos \theta_ {0} - \cos \theta)}}.
$$

The shape of the rod is given by

$$
x = \sqrt {(2 E I / f)} [ \sqrt {(\cos \theta_ {0}) - \sqrt {(\cos \theta_ {0} - \cos \theta)}} ],
$$

$$
y = \sqrt {(E I / 2 f)} \int_ {\theta} ^ {\frac {1}{2} \pi} \frac {\cos \theta d \theta}{\sqrt {(\cos \theta_ {0} - \cos \theta)}}.
$$

---

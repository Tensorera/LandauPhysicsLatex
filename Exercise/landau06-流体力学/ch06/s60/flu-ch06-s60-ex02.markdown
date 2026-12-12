## 题面

> [中文第 6 卷 · §60 · 第 2 题 · 原书 PDF 第 279 页 · TeX](../../../../ConvertedLatex%28CN%29/06Fluid%20Mechanics/chapters/ch06-ex-s60-problems.tex) / [英文第 6 卷 · §60 · 第 2 题 · 原书 PDF 第 249 页 · TeX](../../../../ConvertedLatex%28EN%29/06Fluid%20Mechanics/chapters/ch06-ex-s60-problems.tex)

求流体中的悬浮粒子因布朗运动绕自身轴线转过一个大角度所需时间 $\tau$ 的量级。

## 解答

### 解题思路

把转角看作扩散变量。一个大角度的量级是一弧度，因此只需求转动扩散系数的量级，而它由粒子的黏性转动阻力决定。

### 转动阻力与布朗转角

设 $a$ 为粒子的特征线尺寸，$\eta$ 为流体的动力黏度。粒子以角速度 $\omega$ 转动时，表面速度的量级为 $\omega a$，速度梯度的量级为 $\omega$。黏性应力 $\eta\omega$ 乘以受力面积 $a^2$ 和力臂 $a$，给出阻力矩的量级

$$
|\mathcal M|\sim\eta a^3|\omega|.
$$

因此转动摩擦系数 $\zeta_{\rm rot}$ 的量级是 $\eta a^3$。由转动的爱因斯坦关系，转动扩散系数为

$$
D_{\rm rot}=\frac{k_{\mathrm B}T}{\zeta_{\rm rot}}
\sim\frac{k_{\mathrm B}T}{\eta a^3}.
$$

转角均方增量的量级为 $D_{\rm rot}t$。令它达到 $1$，得到

$$
\boxed{\tau\sim\frac{\eta a^3}{k_{\mathrm B}T}.}
$$

这里 $T$ 为绝对温度。若用能量单位表示温度，分母可写作 $T$。对各方向尺寸均为 $a$ 量级的粒子，平动扩散系数 $D\sim k_{\mathrm B}T/(\eta a)$，所以平动扩散越过自身尺寸所需的时间 $a^2/D$ 也有同一量级。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. The required time $\tau$ is that during which a particle in Brownian motion moves over a distance of the order of its linear dimension $a$ . According to (60.3) we have $\tau \sim a^2 / D$ , and by (60.9) $D \sim T / \eta a$ . Thus $\tau \sim \eta a^3 / T$ .

---

## 题面

> [中文第 2 卷 · §11 · 第 4 题 · 原书 PDF 第 50 页 · TeX](../../../../ConvertedLatex%28CN%29/02The%20Classical%20Theory%20of%20Fields/chapters/ch02-ex-s11-problems.tex) / [英文第 2 卷 · §11 · 第 4 题 · 原书 PDF 第 45 页 · TeX](../../../../ConvertedLatex%28EN%29/02The%20Classical%20Theory%20of%20Fields/chapters/ch02-ex-s11-problems.tex)

在第 1 题的两体衰变中，母粒子在实验室系（$L$ 系）中以速率 $V$ 运动。设所考察的子粒子质量为零，且在母粒子静止系（$C$ 系）中各向同性出射。求该子粒子在 $L$ 系中的角分布。取 $c=1$，极角从母粒子的运动方向量起。

## 解答

### 解题思路

同一批出射方向在两个参考系中对应不同的立体角。先用无质量粒子的能量和纵向动量的变换求出两个极角的关系，再用立体角的变换系数换算概率密度。

### 角度变换和角分布

记 $\theta_0$ 和 $\theta$ 分别为 $C$ 系与 $L$ 系中的极角。由于无质量粒子满足 $p=\mathcal E$，将变换后的纵向动量除以能量便有

$$
\cos\theta=\frac{\cos\theta_0+V}{1+V\cos\theta_0},
\qquad
\cos\theta_0=\frac{\cos\theta-V}{1-V\cos\theta}.
$$

沿极轴的洛伦兹变换保留方位角 $\varphi$。令 $\mu=\cos\theta$、$\mu_0=\cos\theta_0$，则

$$
\frac{\mathrm{d}\mu_0}{\mathrm{d}\mu}
=\frac{1-V^2}{(1-V\mu)^2}.
$$

各向同性给出 $\mathrm{d}N=\mathrm{d}\Omega_0/(4\pi)$，而 $\mathrm{d}\Omega_0=|\mathrm{d}\mu_0|\,\mathrm{d}\varphi$、$\mathrm{d}\Omega=|\mathrm{d}\mu|\,\mathrm{d}\varphi$，所以

$$
\boxed{\frac{\mathrm{d}N}{\mathrm{d}\Omega}
=\frac{1-V^2}{4\pi(1-V\cos\theta)^2}.}
$$

角度变换将 $\mu$ 的两个端点 $-1,1$ 分别映到 $\mu_0=-1,1$，因此全立体角的积分仍为 $1$。当 $V=0$ 时恢复各向同性，$V>0$ 时前向的单位立体角概率较大。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

Solution: According to (5.6) the connection between the angles of emergence in the C- and L-systems for particles with m=0 is

$$
\cos \theta_ {0} = \frac {\cos \theta - V}{1 - V \cos \theta}.
$$

Substituting this expression in formula (1) of Problem 2, we find:

$$
d N = \frac {(1 - V ^ {2}) d o}{4 \pi (1 - V \cos \theta) ^ {2}}.
$$

[Source: The Classical Theory of Fields, §11, Problem 4, English PDF p. 45.]

---

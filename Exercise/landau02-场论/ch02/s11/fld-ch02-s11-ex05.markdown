## 题面

> [中文第 2 卷 · §11 · 第 5 题 · 原书 PDF 第 51 页 · TeX](../../../../ConvertedLatex%28CN%29/02The%20Classical%20Theory%20of%20Fields/chapters/ch02-ex-s11-problems.tex) / [英文第 2 卷 · §11 · 第 5 题 · 原书 PDF 第 45 页 · TeX](../../../../ConvertedLatex%28EN%29/02The%20Classical%20Theory%20of%20Fields/chapters/ch02-ex-s11-problems.tex)

沿用前题的两体衰变。母粒子在实验室系（$L$ 系）中以速率 $V$ 运动，并衰变为两个零质量粒子。它们在母粒子静止系（$C$ 系）中沿相反方向飞出，出射轴各向同性。求两粒子在 $L$ 系中的张角 $\Theta$ 的取值范围和归一化分布。取 $c=1$。

## 解答

### 解题思路

两个无质量粒子的四动量内积同时给出张角和两粒子能量乘积的信息。先用洛伦兹变换将能量乘积写成 $|\cos\theta_0|$ 的函数，再把这一均匀分布的变量变换成张角 $\Theta$。

### 张角与静止系出射方向的关系

设母粒子质量为 $M$，$\theta_0$ 为粒子 1 在 $C$ 系中相对于母粒子运动方向的极角，令 $\mu_0=\cos\theta_0$、$\gamma=(1-V^2)^{-1/2}$。在 $C$ 系中，每个子粒子的能量是 $M/2$。两者的方向相反，因此在 $L$ 系中

$$
\mathcal E_1=\gamma\frac M2(1+V\mu_0),\qquad
\mathcal E_2=\gamma\frac M2(1-V\mu_0).
$$

记两粒子的四动量为 $p_1,p_2$，采用度规 $\operatorname{diag}(1,-1,-1,-1)$。由于 $p_1^2=p_2^2=0$，母粒子的质量平方为

$$
M^2=(p_1+p_2)^2
=2\mathcal E_1\mathcal E_2(1-\cos\Theta).
$$

代入能量得到

$$
\cos\Theta=\frac{2V^2-1-V^2\mu_0^2}{1-V^2\mu_0^2},
\qquad
\sin^2\frac{\Theta}{2}=\frac{1-V^2}{1-V^2\mu_0^2}.
$$

在 $0<V<1$ 时，令 $u=|\mu_0|$。反解得到

$$
u=\sqrt{1-\frac{1-V^2}{V^2}\cot^2\frac{\Theta}{2}}
=\frac{\sqrt{V^2-\cos^2(\Theta/2)}}{V\sin(\Theta/2)}.
$$

当 $u$ 从 $0$ 增至 $1$，$\Theta$ 从 $\Theta_{\min}=2\arccos V$ 单调增至 $\pi$。两个端点分别对应在 $C$ 系中垂直于运动轴和沿运动轴发射。

### 归一化的张角分布

各向同性使 $\mu_0$ 在 $[-1,1]$ 上的密度为 $1/2$。每个 $0<u<1$ 对应 $\mu_0=\pm u$ 两个分支，两者概率相加得到 $\mathrm{d}N=\mathrm{d}u$。对 $u^2$ 的表达式求导，有

$$
2u\frac{\mathrm{d}u}{\mathrm{d}\Theta}
=\frac{1-V^2}{V^2}
\frac{\cos(\Theta/2)}{\sin^3(\Theta/2)}.
$$

代入 $u$ 后，每次衰变的张角概率密度为

$$
\boxed{
\frac{\mathrm{d}N}{\mathrm{d}\Theta}
=\frac{(1-V^2)\cos(\Theta/2)}
{2V\sin^2(\Theta/2)\sqrt{V^2-\cos^2(\Theta/2)}},
\qquad
2\arccos V<\Theta<\pi.}
$$

区间之外密度为零。密度在下端点发散，但积分有限，整个区间的积分为 $u(\pi)-u(\Theta_{\min})=1$。当 $V=0$ 时，张角恒为 $\pi$，全部概率集中在该点。

中文材料的末式含有 $\mathrm{d}o$，英文材料省去了微分。若沿用中文形式，引入辅助角测度 $\mathrm{d}o=2\pi\sin\Theta\,\mathrm{d}\Theta$，上式等价于

$$
\mathrm{d}N=
\frac{1-V^2}{8\pi V}
\frac{\mathrm{d}o}{\sin^3(\Theta/2)\sqrt{V^2-\cos^2(\Theta/2)}}.
$$

若把材料中的分母读作 $16\pi V$，在同一测度下积分只得 $1/2$，对应仅计入了 $\cos\theta_0$ 的一个符号分支。每次衰变的张角分布包含两个分支。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

Solution: The relation between the angles of emergence, $\theta_{1}$ , $\theta_{2}$ in the L-system and the angles $\theta_{10} \equiv \theta_{0}$ , $\theta_{20} = \pi - \theta_{0}$ in the C-system is given by (5.6), so that we have for the separation angle $\Theta = \theta_{1} + \theta_{2}$ :

$$
\cos \Theta = \frac {2 V ^ {2} - 1 - V ^ {2} \cos^ {2} \theta_ {0}}{1 - V ^ {2} \cos^ {2} \theta_ {0}}
$$

and conversely,

$$
\cos \theta_ {0} = \sqrt {1 - \frac {1 - V ^ {2}}{V ^ {2}} \cot^ {2} \frac {\Theta}{2}}.
$$

Substituting this expression in formula (1) of problem 2, we find:

$$
d N = \frac {1 - V ^ {2}}{1 6 \pi V \sin^ {3} \frac {\Theta}{2} \sqrt {V ^ {2} - \cos^ {2} \frac {\Theta}{2}}}.
$$

The angle $\Theta$ takes on values from $\pi$ to $\Theta_{mm}=2\cos^{-1}V$ .

[Source: The Classical Theory of Fields, §11, Problem 5, English PDF p. 45.]

---

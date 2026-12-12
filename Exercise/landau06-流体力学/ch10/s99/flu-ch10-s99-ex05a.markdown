## 题面

> [中文第 6 卷 · §99 · 第 5 题 · 原书 PDF 第 437 页 · TeX](../../../../ConvertedLatex%28CN%29/06Fluid%20Mechanics/chapters/ch10-ex-s99-problems.tex) / [英文第 6 卷 · §99 · 第 5 题 · 原书 PDF 第 384 页 · TeX](../../../../ConvertedLatex%28EN%29/06Fluid%20Mechanics/chapters/ch10-ex-s99-problems.tex)

求等温自相似稀疏波中的气体流动。取未受扰动的气体为静止状态，并求向该气体传播的稀疏波内的速度、密度和压强。

## 解答

### 解题思路

等温理想气体的声速是常数，因此简单波中联系速度和密度的特征积分会给出对数。再用稀疏扇内的特征速度等于 $x/t$，就能确定各物理量的空间分布。

### 等温稀疏扇的分布

取稀疏波向右传入静止气体，记未扰动状态为 $(\rho_0,p_0,T_0)$，取波的起点为 $x=t=0$。$R$ 为摩尔气体常量，$\mu$ 为摩尔质量。由 $p=\rho RT_0/\mu$，等温声速为

$$
c_T=\sqrt{\left(\frac{\partial p}{\partial\rho}\right)_T}
=\sqrt{\frac{RT_0}{\mu}}.
$$

对于向右传播的简单波，$v-\int_{\rho_0}^{\rho}(c_T/\tilde\rho)\,\mathrm d\tilde\rho$ 等于它在未扰动气体中的值零。因此

$$
v=c_T\ln\frac{\rho}{\rho_0}=c_T\ln\frac{p}{p_0}.
$$

稀疏扇内的右行特征速度满足 $v+c_T=x/t$，所以在波区

$$
v=\frac{x}{t}-c_T,
\qquad
\frac{\rho}{\rho_0}=\frac{p}{p_0}
=\exp\left(\frac{x}{c_Tt}-1\right).
$$

波前位于 $x=c_Tt$，那里 $v=0$、$\rho=\rho_0$、$p=p_0$，与右侧的静止气体连续衔接。只要 $x/t$ 有限，波区的密度和压强就为正，因此等温简单波没有位于有限 $x/t$ 处的真空边界。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. The isothermal velocity of sound is $c_{T} = \sqrt{(\partial p / \partial \rho)_{T}} = \sqrt{(RT / \mu)}$ , and for constant temperature $c_{T} = \text{constant} = c_{T_0}$ . According to (99.5) and (99.6), we therefore have

$$
v = c _ {T _ {0}} \log (\rho / \rho_ {0}) = c _ {T _ {0}} \log (p / p _ {0}) = (x / t) - c _ {T _ {0}}
$$

---

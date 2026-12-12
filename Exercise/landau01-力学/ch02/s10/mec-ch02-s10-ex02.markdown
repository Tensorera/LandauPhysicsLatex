## 题面

> [中文第 1 卷 · §10 · 第 2 题 · 原书 PDF 第 37 页 · TeX](../../../../ConvertedLatex%28CN%29/01Mechanics/chapters/ch02-ex-s10-problems.tex) / [英文第 1 卷 · §10 · 第 2 题 · 原书 PDF 第 51 页 · TeX](../../../../ConvertedLatex%28EN%29/01Mechanics/chapters/ch02-ex-s10-problems.tex)

两个质点的质量相同，各自的势能函数相差一个常数因子。按力学相似性比较它们通过同一轨道上对应一段所需的时间，求时间之比。

## 解答

### 解题思路

势能乘上常数，力和加速度也随之乘上同一个常数。令两个质点在对应时刻经过同一位置，用恒定的时间伸缩来实现所需的加速度变化。

### 势能改变时的时间伸缩

设公共质量为 $m$，两个势能函数满足 $U'(\mathbf r)=\kappa U(\mathbf r)$，其中 $\kappa>0$。以同一轨道起点为计时零点，令 $t'=\lambda t$、$\mathbf r'(t')=\mathbf r(t)$。对同一个位置求力，并用第一个质点的运动方程，有

$$
\begin{aligned}
m\frac{\mathrm d^2\mathbf r'}{\mathrm dt'^2}
&=-\frac{1}{\lambda^2}\nabla U(\mathbf r),\\
-\nabla U'(\mathbf r')&=-\kappa\nabla U(\mathbf r).
\end{aligned}
$$

取 $\lambda^{-2}=\kappa$，第二个质点便满足自己的运动方程。因此

$$
\frac{t'}{t}=\frac{1}{\sqrt{\kappa}}.
$$

在 $U$ 和 $U'$ 非零处，这个结果可写成 $t'/t=\sqrt{U/U'}$。使用常数 $\kappa$ 的写法也适用于经过势能零点的轨道。相似运动要求初速度满足 $\mathbf v'_0=\sqrt{\kappa}\,\mathbf v_0$，对应的总能量满足 $E'=\kappa E$。仅有相同的几何路径时，这些初始条件未必成立。若 $\kappa\leq 0$，在有非零力的轨道段上，方程 $\lambda^{-2}=\kappa$ 没有有限的正实数解。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. $t^{\prime}/t = \sqrt{(U/U^{\prime})}$ .

[Source: Mechanics, §10, Problem 2, English PDF p. 51.]

---

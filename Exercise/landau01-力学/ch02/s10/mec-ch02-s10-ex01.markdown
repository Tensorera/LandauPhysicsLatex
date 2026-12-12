## 题面

> [中文第 1 卷 · §10 · 第 1 题 · 原书 PDF 第 37 页 · TeX](../../../../ConvertedLatex%28CN%29/01Mechanics/chapters/ch02-ex-s10-problems.tex) / [英文第 1 卷 · §10 · 第 1 题 · 原书 PDF 第 51 页 · TeX](../../../../ConvertedLatex%28EN%29/01Mechanics/chapters/ch02-ex-s10-problems.tex)

两个质量不同的质点在同一个势能函数中沿相同轨道运动。按力学相似性比较它们通过轨道上对应一段所需的时间，求时间之比。

## 解答

### 解题思路

把第一个质点的位置函数保留，只把时间按一个常数拉伸。这样力在对应位置保持不变，而加速度会除以时间伸缩因子的平方，代入牛顿方程即可确定该因子。

### 质量改变时的时间伸缩

设两质点的质量分别为 $m,m'$，共同的势能函数为 $U(\mathbf r)$。以同一轨道起点为计时零点，令 $t'=\lambda t$、$\mathbf r'(t')=\mathbf r(t)$，其中 $\lambda>0$。两条运动在对应位置满足

$$
\frac{\mathrm d^2\mathbf r'}{\mathrm dt'^2}
=\frac{1}{\lambda^2}\frac{\mathrm d^2\mathbf r}{\mathrm dt^2}.
$$

若 $\mathbf r(t)$ 满足 $m\,\mathrm d^2\mathbf r/\mathrm dt^2=-\nabla U(\mathbf r)$，取 $m'/\lambda^2=m$ 就有 $m'\,\mathrm d^2\mathbf r'/\mathrm dt'^2=-\nabla U(\mathbf r')$。因此在这对相似运动中，

$$
\frac{t'}{t}=\lambda=\sqrt{\frac{m'}{m}}.
$$

这一对应要求初速度满足 $\mathbf v'_0=\sqrt{m/m'}\,\mathbf v_0$，所以两者的初动能相等。在同一势能函数下，也可在同一轨道起点选取相同的总能量和相同的初始运动方向来实现这一对应。若只要求几何路径相同，时间比未必唯一。例如，同一条直线上的两次自由运动可以有任意不同的速率。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. $t^{\prime}/t = \sqrt{(m^{\prime}/m)}$ .

[Source: Mechanics, §10, Problem 1, English PDF p. 51.]

---

## 题面

> [中文第 1 卷 · §18 · 第 2 题 · 原书 PDF 第 65 页 · TeX](../../../../ConvertedLatex%28CN%29/01Mechanics/chapters/ch04-ex-s18-problems.tex) / [英文第 1 卷 · §18 · 第 2 题 · 原书 PDF 第 78 页 · TeX](../../../../ConvertedLatex%28EN%29/01Mechanics/chapters/ch04-ex-s18-problems.tex)

在习题 1 的刚性球散射中，半径为 $a$、质量为 $m_2$ 的球在实验室系中初始静止，质量为 $m_1$ 的入射质点以无穷远速度 $v_\infty$ 接近球。求用质点损失的动能 $\varepsilon$ 表示的微分有效截面。

## 解答

### 解题思路

弹性碰撞中，入射质点损失的动能等于球的反冲动能。先用质心系偏转角 $\chi$ 表示球的反冲速度，再把习题 1 的角度分布换成能量分布。

### 从反冲速度换算能量截面

以入射方向为 $\hat{\mathbf z}$，以散射后的相对速度方向为 $\hat{\mathbf n}$，两者的夹角为 $\chi$。弹性碰撞保持相对速度的大小 $v_\infty$，而球在质心系中的速度为相对速度乘以 $-m_1/(m_1+m_2)$。由于球初始静止，其实验室系末速度就是这一速度的改变量，

$$
\mathbf v_2'=\frac{m_1v_\infty}{m_1+m_2}
(\hat{\mathbf z}-\hat{\mathbf n}).
$$

由 $|\hat{\mathbf z}-\hat{\mathbf n}|^2=2(1-\cos\chi)=4\sin^2(\chi/2)$，得

$$
\varepsilon=\frac12m_2|\mathbf v_2'|^2
=\varepsilon_{\max}\sin^2\frac{\chi}{2},
\qquad
\varepsilon_{\max}
=\frac{2m_1^2m_2}{(m_1+m_2)^2}v_\infty^2.
$$

在 $0\leq\chi\leq\pi$ 上，$\varepsilon$ 从零单调增至 $\varepsilon_{\max}$。结合两种微元，

$$
\mathrm d\varepsilon
=\frac{\varepsilon_{\max}}{2}\sin\chi\,\mathrm d\chi,
\qquad
\mathrm d\sigma=\frac{\pi a^2}{2}\sin\chi\,\mathrm d\chi,
$$

可得

$$
\frac{\mathrm d\sigma}{\mathrm d\varepsilon}
=\frac{\pi a^2}{\varepsilon_{\max}},
\qquad 0<\varepsilon<\varepsilon_{\max}.
$$

区间外截面密度为零。发生碰撞的质点按能量损失均匀分布，在整个区间积分得 $\pi a^2$。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. The energy lost by a particle of mass $m_{1}$ is equal to that gained by the sphere of mass $m_{2}$ . From (17.5) and (17.7), $\epsilon = Ea' = [2m_1^2m_2 / (m_1 + ms)^2]v_{\infty}^2\sin^{2}\frac{1}{2}\chi = \epsilon_\mathrm{max}\sin^{2}\frac{1}{2}\chi$ , whence $\mathrm{d}\epsilon = \frac{1}{2}\epsilon_{\mathrm{max}}\sin \chi \, \mathrm{d}\chi$ ; substituting in (1). Problem 1, we have $\mathrm{d}\sigma = \pi q^2\, \mathrm{d}\epsilon /\epsilon_{\mathrm{max}}$ . The scattered particles are uniformly distributed with respect to $\epsilon$ in the range from zero to $\epsilon_{\mathrm{max}}$ .

[Source: Mechanics, §18, Problem 2, English PDF p. 78.]

---

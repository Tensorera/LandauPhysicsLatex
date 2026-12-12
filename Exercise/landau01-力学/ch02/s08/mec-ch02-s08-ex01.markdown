## 题面

> [中文第 1 卷 · §8 · 第 1 题 · 原书 PDF 第 31 页 · TeX](../../../../ConvertedLatex%28CN%29/01Mechanics/chapters/ch02-ex-s08-problems.tex) / [英文第 1 卷 · §8 · 第 1 题 · 原书 PDF 第 45 页 · TeX](../../../../ConvertedLatex%28EN%29/01Mechanics/chapters/ch02-ex-s08-problems.tex)

求同一力学系统相对于两个不同惯性参考系的作用量之间的变换关系。沿用本节的情形，系统的势能由质点间的相对位置决定。

## 解答

### 解题思路

伽利略变换给每个质点的速度加上同一个常矢量，因而只需展开动能。动能的交叉项含有系统的总动量，把它写成质心位置的时间导数，就能直接积分。

### 作用量的端点项

设参考系 $K'$ 相对于 $K$ 以恒定速度 $\mathbf V$ 运动，两系的坐标轴平行。同一质点在两系中的速度满足 $\mathbf v_a=\mathbf v'_a+\mathbf V$，时间坐标相同。记系统的总质量、在 $K'$ 中的总动量和质心位置分别为

$$
\mu=\sum_a m_a,\qquad
\mathbf P'=\sum_a m_a\mathbf v'_a,\qquad
\mathbf R'=\frac{1}{\mu}\sum_a m_a\mathbf r'_a.
$$

两系中各质点间的相对位置相同，故势能相同。由 $L=T-U$ 得

$$
\begin{aligned}
L-L'
&=\sum_a\frac{m_a}{2}
\left[(\mathbf v'_a+\mathbf V)^2-(\mathbf v'_a)^2\right]\\
&=\mathbf V\cdot\mathbf P'+\frac{\mu V^2}{2}\\
&=\frac{\mathrm d}{\mathrm dt}
\left(\mu\mathbf V\cdot\mathbf R'+\frac{\mu V^2}{2}t\right),
\end{aligned}
$$

其中 $V=|\mathbf V|$，最后一步用了 $\mathbf P'=\mu\dot{\mathbf R}'$。在同一时间区间 $[t_1,t_2]$ 上积分，得到作用量的变换关系

$$
S-S'
=\mu\mathbf V\cdot\bigl(\mathbf R'(t_2)-\mathbf R'(t_1)\bigr)
+\frac{\mu V^2}{2}(t_2-t_1).
$$

若固定起点，只把作用量写成终点的函数，起点项可并入加法常数，于是 $S=S'+\mu\mathbf V\cdot\mathbf R'+\mu V^2t/2$，等式成立到一个加法常数。固定端点作变分时，这个边界项的变分为零。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. The Lagrangian is equal to the difference of the kinetic and potential energies, and is evidently transformed in accordance with a formula analogous to (8.5):

$$
{\cal L} = {\cal L} ^ {\prime} + {\bf V} \cdot {\bf P} ^ {\prime} + \frac {1}{2} \mu V ^ {2}.
$$

Integrating this with respect to time, we obtain the required law of transformation of the action:

$$
S = S ^ {\prime} + \mu \mathbf {V} \cdot \mathbf {R} ^ {\prime} + \frac {1}{2} \mu V ^ {2} t,
$$

where $R'$ is the radius vector of the centre of mass in the frame $K'$ .

[Source: Mechanics, §8, Problem 1, English PDF p. 45.]

---

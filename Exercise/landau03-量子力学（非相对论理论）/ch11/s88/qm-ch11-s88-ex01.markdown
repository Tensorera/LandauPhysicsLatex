## 题面

> [中文第 3 卷 · §88 · 第 1 题 · 原书 PDF 第 327 页 · TeX](../../../../ConvertedLatex%28CN%29/03Quantum%20Mechanics/chapters/ch11-ex-s88-problems.tex) / [英文第 3 卷 · §88 · 第 1 题 · 原书 PDF 第 355 页 · TeX](../../../../ConvertedLatex%28EN%29/03Quantum%20Mechanics/chapters/ch11-ex-s88-problems.tex)

求 $^{1}\Delta$ 谱项的 $\Lambda$ 双重分裂。

## 解答

### 解题思路

$^{1}\Delta$ 谱项有 $\Lambda=\pm2$ 两个简并分量，而转动与电子轨道运动的耦合每次只能改变一个单位的轴投影。找出连接这两个分量的最短路径，再把路径中四次作用的转动角动量因子相乘，就能得出分裂对转动量子数 $K$ 的依赖。

### 四阶有效耦合

对单重态，$S=0$，故总角动量为 $J=K$。角动量以 $\hbar$ 为单位。记 $B$ 为转动常量，$\lambda$ 为中间态的有符号电子轨道投影。转动哈密顿量中改变 $\lambda$ 的项来自转动角动量与电子轨道角动量的横向耦合，其相邻投影矩阵元可写成
$$
\langle a',\lambda-1|\hat V_{\mathrm{rot}}|a,\lambda\rangle
=B\,\ell_{a'a}\sqrt{K(K+1)-\lambda(\lambda-1)}.
$$
这里 $a,a'$ 表示其余电子或振动量子数，$\ell_{a'a}$ 吸收了电子轨道阶梯算符的无量纲矩阵元及相位。根号来自角动量阶梯作用的模。由 $+2$ 到 $-2$，最低阶路径为
$$
+2\ \longrightarrow\ +1\ \longrightarrow\ 0\
\longrightarrow\ -1\ \longrightarrow\ -2.
$$
前三阶均无法连接双重态的两个分量。四步的转动因子之积为
$$
\begin{aligned}
&\sqrt{K(K+1)-2}\,
\sqrt{K(K+1)}\,
\sqrt{K(K+1)}\,
\sqrt{K(K+1)-2}\\
&\qquad=K(K+1)\bigl[K(K+1)-2\bigr]
=(K-1)K(K+1)(K+2).
\end{aligned}
$$

### 双重态间距和量级

设 $E_\Delta^{(0)}$ 为未扰双重态能量，$E_a^{(0)},E_b^{(0)},E_c^{(0)}$ 分别是轴投影 $+1,0,-1$ 的中间态能量。以电子能量差作为最低阶分母，四阶有效哈密顿量的非对角元为
$$
W_{-2,+2}^{(4)}
=B^4(K-1)K(K+1)(K+2)
\sum_{a,b,c}
\frac{\ell_{-2,c}\ell_{c b}\ell_{b a}\ell_{a,+2}}
{(E_\Delta^{(0)}-E_c^{(0)})
 (E_\Delta^{(0)}-E_b^{(0)})
 (E_\Delta^{(0)}-E_a^{(0)})}.
$$
分子对称性使两个有符号投影分量的对角能量相同。对角化后，两个宇称分量相对于共同能量中心各移动 $\pm|W_{-2,+2}^{(4)}|$，故其间距为
$$
\boxed{
\Delta E=2|W_{-2,+2}^{(4)}|
=C\,(K-1)K(K+1)(K+2)
}
\qquad(K\ge2).
$$
题给条件未指定中间谱项的能量和电子矩阵元，因而只能确定 $K$ 的依赖及系数的量级。若三个分母都为典型电子能隙 $\epsilon$ 的量级，且相关矩阵元的乘积没有额外抑制，则 $C\sim B^4/\epsilon^3$。英文 OCR 中的 $\epsilon^2$ 少计了一个中间态分母，且会使系数具有能量平方的量纲。若有中间谱项近简并，则应将相应态纳入共同对角化的空间。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. Here the effect appears in the fourth approximation of perturbation theory. Its dependence on K is determined by the products of the four matrix elements (88.1) for transitions with change of $\Lambda:2\to1,1\to0,0\to-1,-1\to-2$ . This gives

$$
\Delta E = \text { constant } \times (K - 1) K (K + 1) (K + 2),
$$

where the constant is of order of $B^4 / \epsilon^2$ .

[Source: Quantum Mechanics, §88, Problem 1, English PDF p. 355.]

---

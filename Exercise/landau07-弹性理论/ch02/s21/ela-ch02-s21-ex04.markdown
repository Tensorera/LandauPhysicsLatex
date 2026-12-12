## 题面

> [中文第 7 卷 · §21 · 第 4 题 · 原书 PDF 第 110 页 · TeX](../../../../ConvertedLatex%28CN%29/07Theory%20of%20Elasticity/chapters/ch02-ex-s21-problems.tex) / [英文第 7 卷 · §21 · 第 4 题 · 原书 PDF 第 108 页 · TeX](../../../../ConvertedLatex%28EN%29/07Theory%20of%20Elasticity/chapters/ch02-ex-s21-problems.tex)

一根长为 $l$ 的圆截面杆，两端铰支，并放置在弹性基础上。基础在单位长度的杆上施加恢复力 $K=-\alpha X$，其中 $X$ 为横向位移，$\alpha>0$。求杆受轴向压缩时的临界压力。

## 解答

### 解题思路

基础反力与位移成正比，而铰支杆的正弦模态同时满足端部位移和弯矩为零。逐个求出各正弦模态所需的压力，再比较这些离散值。

### 模态压力与最先出现的波形

设 $E$ 为杨氏模量，$I$ 为圆截面关于任一直径的面积惯性矩，$P>0$ 为压力大小。直杆附近的平衡方程和边界条件为

$$
EI X^{(4)}+P X''+\alpha X=0,\qquad
X(0)=X(l)=X''(0)=X''(l)=0.
$$

取 $k_n=n\pi/l$。每个 $X_n=A\sin(k_n z)$ 都满足铰支条件。代入方程得

$$
(EI k_n^4-P k_n^2+\alpha)X_n=0,
\qquad
P_n=EI k_n^2+\frac{\alpha}{k_n^2}.
$$

正弦函数构成区间上的完备展开。将平衡方程乘以任一 $\sin(k_nz)$ 后积分，分部积分中的边界项由铰支条件消去。因此每个非零的正弦展开系数都要求 $P=P_n$，最低临界值为

$$
\boxed{
T_{\mathrm c}
=\min_{n=1,2,\ldots}
\frac{\pi^2 EI}{l^2}
\left(n^2+\frac{\alpha l^4}{n^2\pi^4 EI}\right).
}
$$

令 $b=\alpha l^4/(\pi^4EI)$，相邻两模态的压力差满足

$$
\frac{l^2}{\pi^2EI}(P_{n+1}-P_n)
=(2n+1)\left(1-\frac{b}{n^2(n+1)^2}\right).
$$

随 $n$ 增加，差值的符号至多由负变正一次，所以比较相邻模态即可找到最小值。$b<4$ 时首先屈曲的是 $n=1$，$b=4$ 时前两个模态同时达到临界，$b>4$ 时最低模态具有两个或更多半波。$\alpha\to0$ 时恢复普通两端铰支杆的临界压力 $\pi^2EI/l^2$。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. The equations (21.1) must now be replaced by $EIX^{(1v)} + |T|X'' + \alpha X = 0$ . A similar treatment gives the solution $X = A\sin n\pi z / l$ ,

$$
T _ {\mathrm{cr}} = \frac {\pi^ {2} E I}{l ^ {2}} \left(n ^ {2} + \frac {\alpha l ^ {4}}{n ^ {2} \pi^ {4} E I}\right),
$$

where $n$ is the integer for which $T_{\mathrm{cr}}$ is least. When $\alpha$ is large, $n > 1$ , i.e. the rod exhibits several undulations as soon as it ceases to be stable.

---

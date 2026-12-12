## 题面

> [中文第 1 卷 · §16 · 第 2 题 · 原书 PDF 第 58 页 · TeX](../../../../ConvertedLatex%28CN%29/01Mechanics/chapters/ch04-ex-s16-problems.tex) / [英文第 1 卷 · §16 · 第 2 题 · 原书 PDF 第 71 页 · TeX](../../../../ConvertedLatex%28EN%29/01Mechanics/chapters/ch04-ex-s16-problems.tex)

一个质点分裂成两个产物。在质心参考系中，飞出方向各向同性。对任一产物，设它在质心系中的速率为 $v_0$，质心在实验室系中的速率为 $V$。试求该产物在实验室系中的飞出方向分布。

## 解答

### 解题思路

质心系的各向同性意味着极角的余弦均匀分布。把实验室系的极角反解为质心系极角，再将每个可能分支的概率密度相加。

### 速度变换与概率变换

以质心速度方向为极轴，设 $\theta_0$、$\theta$ 分别为质心系和实验室系的极角，$v$ 为实验室系速率。速度变换 $\mathbf v_0=\mathbf v-\mathbf V$ 给出

$$
v_0^2=v^2+V^2-2vV\cos\theta,\qquad
v_\pm=V\cos\theta\pm v_0 D,\qquad
D=\sqrt{1-k^2\sin^2\theta},\quad k=\frac V{v_0}.
$$

有效分支必须有 $v_\pm>0$。由 $v_0\cos\theta_0=v\cos\theta-V$，得到

$$
c_\pm\equiv\cos\theta_{0,\pm}=-k\sin^2\theta\pm\cos\theta\,D.
$$

由于 $\cos\theta_0$ 在 $[-1,1]$ 上的概率密度为 $1/2$，实验室系中落入 $\mathrm d\theta$ 的概率为各有效分支的 $\tfrac12|\mathrm dc_\pm/\mathrm d\theta|\,\mathrm d\theta$ 之和。求导得

$$
\frac{\mathrm dc_\pm}{\mathrm d\theta}
=-\sin\theta\left(2k\cos\theta\pm\frac{1+k^2\cos 2\theta}{D}\right).
$$

### 各速度范围的角分布

当 $v_0>V$ 时，对任意 $\theta$，只有 $v_+$ 为正，且 $c_+$ 随 $\theta$ 从 $1$ 减到 $-1$。因此

$$
\mathrm dP=\frac{\sin\theta}{2}
\left(2k\cos\theta+
\frac{1+k^2\cos 2\theta}{\sqrt{1-k^2\sin^2\theta}}\right)\mathrm d\theta,
\qquad 0\le\theta\le\pi.
$$

当 $v_0<V$ 时，所有产物的轴向速度都为正，且 $D$ 为实数要求 $\theta\le\theta_{\max}=\arcsin(v_0/V)$。在锥内两根都为正。随着 $\theta$ 从 $0$ 增至 $\theta_{\max}$，$c_+$ 从 $1$ 下降，$c_-$ 从 $-1$ 上升，两者在边界相遇。将两个雅可比的绝对值相加，得

$$
\mathrm dP=\sin\theta\,
\frac{1+k^2\cos 2\theta}{\sqrt{1-k^2\sin^2\theta}}\,
\mathrm d\theta,
\qquad 0\le\theta\le\theta_{\max}.
$$

锥边处的密度发散可积。两支共同覆盖 $\cos\theta_0$ 的整个区间，所以总概率为 $1$。

当 $v_0=V>0$ 时，非零速的解为 $v=2V\cos\theta$，故 $\cos\theta_0=2\cos^2\theta-1$，从而

$$
\mathrm dP=2\sin\theta\cos\theta\,\mathrm d\theta,
\qquad 0\le\theta<\frac{\pi}{2}.
$$

恰好沿质心速度反向飞出的产物在实验室系中静止，这一事件的概率为零。以上 $\mathrm dP$ 已对方位角积分。若保留方位角 $\psi$，再乘以均匀概率因子 $\mathrm d\psi/(2\pi)$ 即可。两个产物分别代入各自的 $v_0$。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. When $v_0 > V$ , we substitute (16.6), with the plus sign of the radical, in (16.7), obtaining

$$
\frac {1}{2} \sin \theta \mathrm{d} \theta \left[ 2 \frac {V}{v _ {0}} \cos \theta + \frac {1 + (V ^ {2} / v _ {0} ^ {2}) \cos 2 \theta}{\sqrt {[ 1 - (V ^ {2} / v _ {0} ^ {2}) \sin^ {2} \theta ]}} \right] (0 \leqslant \theta \leqslant \pi).
$$

When $v_{0} < V$ , both possible relations between $\theta_{0}$ and $\theta$ must be taken into account. Since, when $\theta$ increases, one value of $\theta_{0}$ increases and the other decreases, the difference (not the sum) of the expressions $d\cos \theta_0$ with the two signs of the radical in (16.6) must be taken. The result is

$$
\sin \theta \mathrm{d} \theta \frac {1 + (V ^ {2} / v _ {0} ^ {2}) \cos 2 \theta}{\sqrt {[ 1 - (V ^ {2} / v _ {0} ^ {2}) \sin^ {2} \theta ]}} (0 \leqslant \theta \leqslant \theta_ {\max}).
$$

[Source: Mechanics, §16, Problem 2, English PDF p. 71.]

---

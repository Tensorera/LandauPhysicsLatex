## 题面

> [中文第 8 卷 · §34 · 第 7 题 · 原书 PDF 第 179 页 · TeX](../../../../ConvertedLatex%28CN%29/08Electrodynamics%20of%20Continuous%20Media/chapters/ch04-ex-s34-problems.tex) / [英文第 8 卷 · §34 · 第 7 题 · 原书 PDF 第 140 页 · TeX](../../../../ConvertedLatex%28EN%29/08Electrodynamics%20of%20Continuous%20Media/chapters/ch04-ex-s34-problems.tex)

将一个平面电流回路放在磁导率为 $\mu_e$ 的均匀半无限介质表面，界面另一侧为真空。忽略导线内部对自感的贡献。在高斯单位制下，求回路的自感变为整个空间均为真空时的多少倍。

## 解答

### 解题思路

先利用真空参考场关于回路平面的对称性，把两侧的场各写成参考场乘以一个常数。用法向磁感应强度的连续条件和回路电流造成的切向磁场跃变确定这两个常数，再比较磁能。

### 用界面条件确定磁场

用下标 $+$、$-$ 分别表示真空侧和介质侧，$\boldsymbol H_0$ 表示相同电流在全真空中产生的磁场。磁场是轴矢量，因此在关于回路平面的反射下，参考场的法向分量相同，切向分量反号。在没有导线的界面上，参考场的切向分量因而为零。把理想化的回路电流记为界面上的面电流 $\boldsymbol K$，允许 $\boldsymbol K$ 集中在回路曲线上。若 $\boldsymbol n$ 指向真空侧，则参考场满足

$$
\boldsymbol n\times(\boldsymbol H_{0+}-\boldsymbol H_{0-})
=\frac{4\pi}{c}\boldsymbol K.
$$

设 $\boldsymbol H_+=\alpha\boldsymbol H_{0+}$、$\boldsymbol H_-=\gamma\boldsymbol H_{0-}$。由于两侧的磁导率各为常数，这组场在两个半空间中都满足无源静磁方程。界面上 $B_n$ 连续给出 $\alpha=\mu_e\gamma$。切向参考场两侧反号，故在电流相同的条件下，切向跃变要求 $\alpha+\gamma=2$。解得

$$
\alpha=\frac{2\mu_e}{1+\mu_e},
\qquad
\gamma=\frac{2}{1+\mu_e}.
$$

### 由磁能得到自感倍数

记全真空时的磁能为 $W_0$。参考场的平方在两个半空间中对称，每侧各贡献 $W_0/2$。比较能量时，回路近旁按同一导线截面尺度截断，以对应题设只计算外部自感。由能量密度 $\boldsymbol H\cdot\boldsymbol B/(8\pi)$，

$$
\frac{W}{W_0}
=\frac{\alpha^2+\mu_e\gamma^2}{2}
=\frac{2\mu_e}{1+\mu_e}.
$$

电流相同，自感与磁能成正比，所以

$$
\boxed{\frac{L}{L_0}=\frac{2\mu_e}{1+\mu_e}}.
$$

当 $\mu_e=1$ 时，该比值为 $1$。当 $\mu_e\to\infty$ 时，该比值趋于 $2$。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. It is evident from symmetry that, in the absence of the half-space, the magnetic field of the current is symmetrical about the plane of the circuit, and the lines of magnetic force cross that plane normally. Let this field be $\mathbf{H}_0$ . We can satisfy the field equations and the boundary conditions on the surface of the half-space by putting $\mathbf{H} = 2\mu_{\mathrm{s}}\mathbf{H}_{0}/(\mu_{\mathrm{s}} + 1)$ in the vacuum and $\mathbf{B} = \mu_{\mathrm{s}}\mathbf{H} = 2\mu_{\mathrm{s}}\mathbf{H}_{0}/(\mu_{\mathrm{s}} + 1)$ in the medium: $\mathbf{B}_{\mathrm{s}}$ and $\mathbf{H}_{\mathrm{s}}$ are then continuous at the boundary, and the circulation of $\mathbf{H}$ along any line of force is equal to that of $\mathbf{H}_{0}$ . Hence we easily see that, when the medium is present, the total energy of the field, and therefore the self-inductance of the circuit are multiplied by $2\mu_{\mathrm{s}}/(\mu_{\mathrm{s}} + 1)$ .

---

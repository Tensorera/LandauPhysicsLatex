## 题面

> [中文第 4 卷 · §142 · 第 3 题 · 原书 PDF 第 636 页 · TeX](../../../../ConvertedLatex%28CN%29/04Quantum%20Electrodynamics/chapters/ch14-ex-s142-problems.tex) / [英文第 4 卷 · §142 · 第 3 题 · 原书 PDF 第 657 页 · TeX](../../../../ConvertedLatex%28EN%29/04Quantum%20Electrodynamics/chapters/ch14-ex-s142-problems.tex)

对电单极核跃迁（$E0$），求核激发能 $\omega$ 引起的 $K$ 壳层内转换概率。沿用第 1 题的近似，忽略核反冲、电子束缚能及核库仑场对出射电子波函数的影响。核电荷较小，激发能足以采用这些近似，并处在核跃迁的长波区。采用 $\hbar=c=1$ 的高斯单位制。

## 解答

### 解题思路

单极跃迁具有球对称性，虚光子只耦合到核跃迁流的电荷和纵向分量。同一原子核的初、末态总电荷相同，跃迁电荷密度的傅里叶展开从动量平方项开始，由此可直接求转换率。

### 求单极跃迁流并计算转换率

设 $\rho_{fi}(\mathbf r)$ 是以基本电荷为单位的核跃迁电荷密度，并定义它的二阶径向矩

$$
\mathcal R_{fi}=\int r^2\rho_{fi}(\mathbf r)\,\mathrm d^3r.
$$

$\int\rho_{fi}\,\mathrm d^3r$ 是总电荷算符在两个不同核态之间的矩阵元，因态的正交性而为零。单极密度具有球对称性，其傅里叶变换的径向核为 $j_0(kr)=1-(kr)^2/6+\cdots$。因此长波展开的首项为

$$
\rho(\mathbf k)=-\frac{k^2}{6}\mathcal R_{fi},\qquad
k=\sqrt{\omega(\omega+2m)}.
$$

球对称性使空间电流沿 $\mathbf k$，电流守恒给出 $J_L=(\omega/k)\rho$，而 $\mathbf J_T=0$。按原书（142.14）和（142.15），$Q_0=-\mathcal R_{fi}/6$，因此 $\rho(\mathbf k)=Q_0 k^2$。负号在取模平方时消失。把这一关系代入[第 1 题](qed-ch14-s142-ex01.markdown)的转换率公式

$$
w_{\mathrm{conv}}=
\frac{\alpha^2|\psi_K(0)|^2k}{m^2\omega}
\int\left(|\mathbf J_T|^2+\frac{4m^2}{k^2}|\rho|^2\right)\mathrm d\Omega .
$$

这个公式已经计入满 $K$ 壳层的两个电子。这里只留下电荷项，球对称性使角积分直接给出 $4\pi$，因此

$$
\int\frac{4m^2}{k^2}|\rho(\mathbf k)|^2\,\mathrm d\Omega
=16\pi m^2 k^2 |Q_0|^2.
$$

故满 $K$ 壳层的转换率为

$$
\begin{aligned}
w_{\mathrm{conv}}
&=16\pi\alpha^2|\psi_K(0)|^2\,\frac{k^3}{\omega}|Q_0|^2\\
&=\boxed{16\alpha^2(Z\alpha)^3m^3\omega^2
\left(1+\frac{2m}{\omega}\right)^{3/2}|Q_0|^2},
\end{aligned}
$$

其中用了 $|\psi_K(0)|^2=(Z\alpha m)^3/\pi$ 和 $k^3/\omega=\omega^2(1+2m/\omega)^{3/2}$。

### 核对单极矩归一化

直接以径向矩表示，率为

$$
w_{\mathrm{conv}}
=\frac49\,\alpha^2(Z\alpha)^3m^3\frac{k^3}{\omega}
|\mathcal R_{fi}|^2.
$$

**版本核对。** 中文版 PDF 第 636 页印为系数 $4$，英文版 PDF 第 657 页印为 $16$。两版正文式（142.14）均用 $\rho=Q_0 k^2$，中文版 PDF 第 635 页的式（142.15）也明确给出 $Q_0=-\mathcal R_{fi}/6$。按这个定义，前面的 $4/9$ 乘上 $6^2$ 得到 $16$。这里保留两版原印值供查对，推导采用 $16$。

由于单极流的横向分量为零，同一跃迁的单实光子发射率为零，不能像前两题那样用光子发射率消去核矩阵元。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. With the transition current given by (142.14), the result is

$$
w _ {\text { conv }} = 1 6 \alpha^ {2} (Z \alpha) ^ {3} m ^ {3} \omega^ {2} \left(1 + \frac {2 m}{\omega}\right) ^ {3 / 2} | Q _ {0} | ^ {2}.
$$

Since monopole emission of a photon is impossible, $|Q_{0}|^{2}$ cannot be eliminated.

---

## 题面

> [中文第 8 卷 · §86 · 第 1 题 · 原书 PDF 第 384 页 · TeX](../../../../ConvertedLatex%28CN%29/08Electrodynamics%20of%20Continuous%20Media/chapters/ch10-ex-s86-problems.tex) / [英文第 8 卷 · §86 · 第 1 题 · 原书 PDF 第 312 页 · TeX](../../../../ConvertedLatex%28EN%29/08Electrodynamics%20of%20Continuous%20Media/chapters/ch10-ex-s86-problems.tex)

求入射角接近全反射临界角时，反射系数趋于 $1$ 的规律。分别考虑电场垂直于入射面和电场平行于入射面的偏振。采用本节的透明、非磁性介质条件，光从介质 $1$ 射向介质 $2$，且 $n^2=\varepsilon_1/\varepsilon_2>1$。反射系数取反射光与入射光的强度之比。

## 解答

### 解题思路

在临界角以下，折射波的法向波数趋于零，而入射波的法向波数仍为有限值。先用斯涅耳定律求折射波法向波数随角度差的变化，再把它作为小量展开两种偏振的菲涅耳反射系数。

### 临界角附近的法向波数

设入射角为 $\theta_0$，临界角为 $\theta_r$，从临界角以下接近时记 $\delta=\theta_r-\theta_0>0$，角度用弧度。由斯涅耳定律，$\sin\theta_r=1/n$。折射角 $\theta_t$ 在临界角以下满足

$$
p\equiv\frac{\cos\theta_t}{n\cos\theta_0}
=\frac{\sqrt{n^{-2}-\sin^2\theta_0}}{\cos\theta_0},
$$

其中 $p$ 是折射波与入射波法向波数之比。对固定的 $n>1$ 展开，

$$
n^{-2}-\sin^2(\theta_r-\delta)
=2\sin\theta_r\cos\theta_r\,\delta+O(\delta^2).
$$

又因 $\cos\theta_r=\sqrt{n^2-1}/n$，所以

$$
p=\sqrt{2\delta}\,(n^2-1)^{-1/4}+O(\delta^{3/2}).
$$

### 两种偏振的反射系数

对电场垂直于入射面的偏振，菲涅耳振幅系数是 $(1-p)/(1+p)$。对电场平行于入射面的偏振，按偏振单位矢量的选取，振幅系数可写成 $(1-n^2p)/(1+n^2p)$ 或其相反数。两者取模平方得到

$$
R_\perp=\left(\frac{1-p}{1+p}\right)^2,\qquad
R_\parallel=\left(\frac{1-n^2p}{1+n^2p}\right)^2.
$$

用 $(1-a)^2/(1+a)^2=1-4a+O(a^2)$，便有

$$
\boxed{
\begin{aligned}
R_\perp&=1-4\sqrt{2\delta}\,(n^2-1)^{-1/4}+O(\delta),\\
R_\parallel&=1-4n^2\sqrt{2\delta}\,(n^2-1)^{-1/4}+O(\delta).
\end{aligned}
}
$$

英文材料的根号范围有歧义。由法向波数之比及菲涅耳公式可见，只有 $2\delta$ 位于平方根内，平行偏振的 $n^2$ 是根号外的乘因子。两种偏振的 $\mathrm dR/\mathrm d\delta$ 均以负的 $\delta^{-1/2}$ 项为主，因此从下方增大入射角时，$\mathrm dR/\mathrm d\theta_0$ 发散到正无穷。超过临界角后，折射波的法向波数为纯虚数，对应倏逝场，两种偏振的振幅反射系数的模均为 $1$。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. We put $\theta_0 = \theta_r - \delta$ , where $\delta$ is a small quantity, and expand $\sin \theta_0$ and $\cos \theta_0$ in formulae (86.10) in powers of $\delta$ . The result is

$$
\begin{array}{l} R _ {\perp} = 1 - 4 \sqrt {(2 \delta) (n ^ {2} - 1) ^ {- \frac {1}{4}}}, \\ R _ {\parallel} = 1 - 4 \sqrt {(2 \delta) n ^ {2} (n ^ {2} - 1) ^ {- \frac {1}{4}}}, \end{array}
$$

where $n^{2}=\varepsilon_{1}/\varepsilon_{2}>1$ . The derivatives dR/dδ become infinite as $\delta^{-\frac{1}{2}}$ when $\delta\to0$ .

---

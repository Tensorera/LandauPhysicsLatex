## 题面

> [中文第 3 卷 · §75 · 第 2 题 · 原书 PDF 第 275 页 · TeX](../../../../ConvertedLatex%28CN%29/03Quantum%20Mechanics/chapters/ch10-ex-s75-problems.tex) / [英文第 3 卷 · §75 · 第 2 题 · 原书 PDF 第 297 页 · TeX](../../../../ConvertedLatex%28EN%29/03Quantum%20Mechanics/chapters/ch10-ex-s75-problems.tex)

一个电子的电荷为 $-|e|$，轨道角动量为 $l$。用电子到中心的距离平方的平均值 $\overline{r^2}$ 表示它的电四极矩。

## 解答

### 解题思路

轨道四极矩 $Q_l$ 定义为最大投影态 $m=l$ 中 $Q_{zz}$ 的期望值。在中心场中，径向与角向波函数可分离，只需求球谐函数 $Y_{ll}$ 给出的 $\cos^2\theta$ 平均值。

### 计算轨道四极矩

设极角 $\theta$ 从 $z$ 轴量起。单电子的四极矩分量为

$$
\hat Q_{zz}=-|e|(3z^2-r^2)
=-|e|r^2(3\cos^2\theta-1).
$$

在给定径向态中，记 $\overline{r^2}=\langle r^2\rangle$。由 $|Y_{ll}(\theta,\phi)|^2\propto\sin^{2l}\theta$，令 $x=\cos\theta$，得到

$$
\langle\cos^2\theta\rangle_{ll}
=\frac{\displaystyle\int_{-1}^1 x^2(1-x^2)^l\,\mathrm dx}
{\displaystyle\int_{-1}^1 (1-x^2)^l\,\mathrm dx}.
$$

将 $\frac{\mathrm d}{\mathrm dx}\big[x(1-x^2)^{l+1}\big]$ 在 $[-1,1]$ 上积分，边界项为零，因而

$$
\int_{-1}^1(1-x^2)^l\,\mathrm dx
=(2l+3)\int_{-1}^1x^2(1-x^2)^l\,\mathrm dx.
$$

于是

$$
\boxed{
Q_l=-|e|\,\overline{r^2}\left(\frac{3}{2l+3}-1\right)
=|e|\,\overline{r^2}\frac{2l}{2l+3}
}.
$$

$l=0$ 时角分布为球对称，$Q_0=0$。$l>0$ 时，最大投影态的概率密度偏向 $z=0$ 平面，且 $\langle\cos^2\theta\rangle_{ll}<1/3$，故负电荷给出正的 $Q_l$。英文材料给出的 $1/2$ 阈值不足以判断符号，判断依据是 $3\langle\cos^2\theta\rangle_{ll}-1$。

### 加入电子自旋

在同一径向态内耦合电子自旋 $s=\frac12$。由上一题，$j=l+\frac12$ 时 $Q_j=Q_l$。对存在的 $j=l-\frac12$ 组分，有

$$
Q_j
=|e|\,\overline{r^2}\frac{2l}{2l+3}
\frac{(l-1)(2l+3)}{l(2l+1)}
=|e|\,\overline{r^2}\frac{2(l-1)}{2l+1}.
$$

将两支的 $l$ 分别换成相应的 $j$，可统一写成

$$
\boxed{Q_j=|e|\,\overline{r^2}\frac{2j-1}{2j+2}}.
$$

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. We have to average the expression

$$
Q _ {z z} = - | e | r ^ {2} (3 \cos^ {2} \theta - 1) = - | e | r ^ {2} (3 n _ {z} ^ {2} - 1)
$$

over a state with given angular momentum $l$ and component $m = l$ . The mean value of the angle factor is found immediately from the formula derived in §29, Problem (where $l_{z}$ must be replaced by $l$ ); the result is

$$
Q _ {t} = | e | r ^ {2} \frac {2 l}{2 l + 3}.\tag{4}
$$

The sign of this quantity is opposite to that of the electron charge, as it should be: a particle moving with an angular momentum in the z-direction is mainly near the plane z = 0, and hence $\cos^{2}\theta < \frac{1}{2}$ .

For an electron with a given value of $j = l \pm \frac{1}{2}$ , formulae (3) give

$$
Q _ {j} = | \epsilon | \overline {{r ^ {2}}} (2 j - 1)! (2 j + 2).\tag{5}
$$

[Source: Quantum Mechanics, §75, Problem 2, English PDF pp. 297–298.]

---

## 题面

> [中文第 3 卷 · §33 · 第 1 题 · 原书 PDF 第 114 页 · TeX](../../../../ConvertedLatex%28CN%29/03Quantum%20Mechanics/chapters/ch05-ex-s33-problems.tex) / [英文第 3 卷 · §33 · 第 1 题 · 原书 PDF 第 124 页 · TeX](../../../../ConvertedLatex%28EN%29/03Quantum%20Mechanics/chapters/ch05-ex-s33-problems.tex)

质量为 $m$、轨道角动量量子数为 $l=0$ 的粒子在球对称方势阱中运动。势阱半径为 $a$、深度为 $U_0>0$，

$$
U(r)=
\begin{cases}
-U_0,&r<a,\\
0,&r>a.
\end{cases}
$$

求粒子的束缚能级。

## 解答

### 解题思路

用约化径向波函数 $u=r\psi$ 消去径向拉普拉斯算符中的一阶导数。原点正则性和无穷远可归一化性各选出一个解，在阱边匹配它们的对数导数即可求能量。

### 径向匹配与能级方程

束缚态满足 $-U_0<E<0$。令

$$
k=\frac{\sqrt{2m(U_0-|E|)}}{\hbar},\qquad
\kappa=\frac{\sqrt{2m|E|}}{\hbar}.
$$

阱内 $u''+k^2u=0$，且原点 $\psi$ 有限要求 $u(0)=0$。阱外 $u''-\kappa^2u=0$，可归一化性要求去掉增长的指数项。于是

$$
u(r)=
\begin{cases}
A\sin(kr),&r<a,\\
B e^{-\kappa r},&r>a.
\end{cases}
$$

有限势阶要求 $u$ 和 $u'$ 在 $r=a$ 连续。两条匹配式相除，得到

$$
k\cot(ka)=-\kappa,\qquad
k^2+\kappa^2=\frac{2mU_0}{\hbar^2}.
$$

写成无量纲形式，令 $x=ka$，$y=\kappa a$，$\lambda=a\sqrt{2mU_0}/\hbar$，则

$$
x\cot x=-y,\qquad x^2+y^2=\lambda^2,\qquad
\boxed{E=-\frac{\hbar^2}{2ma^2}(\lambda^2-x^2).}
$$

每个满足 $0<x<\lambda$ 且 $\cot x<0$ 的匹配根给出一个负能级。消去 $y$ 得 $|\sin x|=x/\lambda$，但平方前的符号条件 $\cot x<0$ 必须保留。

### 图解、束缚阈值与近阈值能量

图 9 的作图法是令直线 $y_{\rm 图}=x/\lambda$ 与 $y_{\rm 图}=|\sin x|$ 相交，并只保留 $\cot x<0$ 的分支。第 $n$ 个分支是 $\bigl((n-\frac12)\pi,n\pi\bigr)$，其中 $n=1,2,\ldots$。在该分支内，$|\sin x|$ 从 $1$ 严格降到 $0$，而 $x/\lambda$ 严格递增。因此恰在 $\lambda>(n-\frac12)\pi$ 时，该分支有唯一的束缚态根。

第一个交点在阈值处由 $x=\lambda=\pi/2$ 给出，此时图 9 中直线 $Oa$ 的斜率为 $2/\pi$，相应的临界阱深为

$$
\boxed{U_{0,\min}=\frac{\pi^2\hbar^2}{8ma^2}.}
$$

恰在临界深度，$E=0$ 且阱外 $u$ 趋于非零常数，径向归一化积分 $\int_0^\infty |u|^2\,dr$ 发散。因此严格的负能束缚态要求 $U_0>U_{0,\min}$。第一根给出最低的 $l=0$ 能级。对同一势阱，$l>0$ 的径向哈密顿量还含有非负离心项，所以这个最低能级也是全体系的基态。

为求基态刚出现时的能量，令 $x_*=\pi/2$、$x=x_*+\varepsilon$，并写 $\Delta=U_0/U_{0,\min}-1$。由匹配方程，

$$
y=x\tan\varepsilon=x_*\varepsilon+O(\varepsilon^2),\qquad
x_*^2\Delta=2x_*\varepsilon+O(\varepsilon^2).
$$

于是 $\varepsilon=x_*\Delta/2+O(\Delta^2)$，从而

$$
\boxed{
-E_1=\frac{\pi^2}{16}\,U_{0,\min}\Delta^2+
O(U_{0,\min}\Delta^3),\qquad \Delta\to0^+.
}
$$

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. For $l = 0$ the wave functions depend only on $r$ . Inside the well, Schrödinger's equation has the form

$$
\frac {1}{r} \frac {\mathrm{d} ^ {2}}{\mathrm{d} r ^ {2}} (r \psi) + k ^ {2} \psi = 0, \quad k = \frac {1}{\hbar} \sqrt [ n ]{[ 2 m (U _ {0} - | E |) ]}.
$$

The solution finite for r = 0 is

$$
\psi = A \frac {\sin k r}{r}.
$$

For r > a, we have the equation

$$
\frac {1}{r} \frac {\mathrm{d} ^ {2}}{\mathrm{d} r ^ {2}} (r \psi) - \kappa^ {2} \psi = 0, \quad \kappa = \frac {1}{\hbar} \sqrt {(2 m | E |)}.
$$

The solution vanishing at infinity is

$$
\psi = A ^ {\prime} e ^ {- \pi r / r}.
$$

The condition of the continuity of the logarithmic derivative of $r\psi$ at $r = a$ gives

$$
k \cot k a = - \kappa = - \sqrt {\left[ (2 m U _ {0} / h ^ {2}) - k ^ {2} \right]},\tag{1}
$$

or

$$
\sin k a = \pm \sqrt {(\hbar^ {2} / 2 m a ^ {2} U _ {0}) k a}.\tag{2}
$$

This equation determines in implicit form the required energy levels (we must take those roots of the equation for which $\cot ka < 0$ , as follows from (1)). The first of these levels (with l = 0) is at the same time the deepest of all energy levels whatsoever, i.e. it corresponds to the normal state of the particle.

If the depth $U_{\mathrm{e}}$ of the potential well is small enough, there are no levels of negative energy, and the particle cannot "stay" in the well. This is easily seen from equation (2), by means of the following graphical construction. The roots of an equation of the form $\pm \sin x = \alpha x$ are given by the points of intersection of the line $y = \alpha x$ with the curves $y = \pm \sin x$ , and we must take only those points of intersection for which $\cot x < 0$ ; the corresponding parts of the curve $y = \sin x$ are shown in Fig. 9 by a continuous line. We see that, if $\alpha$ is sufficiently large ( $U_{\mathrm{e}}$ small), there are no such points of intersection. The first such point appears when the line $y = \alpha x$ occupies the position shown, i.e. for $\alpha = 2 / n$ , and is at $x = 1 / n$ .

Fig. 9 [English PDF p. 124]

Putting $\alpha = \hbar / \sqrt{(2ma^2U_0)}$ , $x = ka$ , we hence obtain for the minimum well depth to give a single negative level

$$
U _ {0, \min} = \pi^ {2} \hbar^ {2} / 8 m a ^ {2}.\tag{3}
$$

This quantity increases with decreasing well radius $a$ . The position of the first level $E_{1}$ at the point where it first appears is determined from $ka = \frac{1}{2}\pi$ and is $E_{1} = 0$ , as we should expect. As the well depth increases further, the normal level $E_{1}$ descends. When the difference $\Delta = (U_0 / U_{0,\min}) - 1$ is small,

$$
- E _ {1} = (\pi^ {2} / 1 6) U _ {0, \text { m   u   n }} \triangle^ {2}.\tag{4}
$$

[Source: Quantum Mechanics, §33, Problem 1, English PDF pp. 124–125.]

---

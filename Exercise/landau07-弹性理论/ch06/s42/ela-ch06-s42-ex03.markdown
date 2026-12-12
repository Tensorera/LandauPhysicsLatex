## 题面

> [中文第 7 卷 · §42 · 第 3 题 · 原书 PDF 第 205 页 · TeX](../../../../ConvertedLatex%28CN%29/07Theory%20of%20Elasticity/chapters/ch06-ex-s42-problems.tex)

求向列相液晶中慢剪切振动的色散关系。为简化公式，平衡指向矢 $\boldsymbol n_0$ 略去下标，记为 $\boldsymbol n$。

## 解答

### 解题思路

慢模态的恢复力来自指向矢形变，分子场同时会驱动横向流动。先在忽略速度惯性的近似下求出分子场维持的流动，再代回指向矢方程，分别计算两种偏振的弛豫率。

### 线性分子场和偏振基底

取平面波因子 $\exp(\mathrm i\boldsymbol k\cdot\boldsymbol r-\mathrm i\omega t)$。令 $\theta$ 为 $\boldsymbol k$ 和 $\boldsymbol n$ 的夹角，$k=|\boldsymbol k|$。线性振幅满足 $\delta\boldsymbol n\cdot\boldsymbol n=0$ 和 $\boldsymbol k\cdot\boldsymbol v=0$。令 $\boldsymbol\nu=\boldsymbol n\times\boldsymbol k$，$P_n=\mathbf 1-\boldsymbol n\boldsymbol n^{\mathsf T}$。对二次弗朗克能量求负变分并投影到垂直于 $\boldsymbol n$ 的平面，得到分子场

$$
\boldsymbol h
=-K_1(P_n\boldsymbol k)(\boldsymbol k\cdot\delta\boldsymbol n)
-K_2\boldsymbol\nu(\boldsymbol\nu\cdot\delta\boldsymbol n)
-K_3(\boldsymbol k\cdot\boldsymbol n)^2\delta\boldsymbol n.
$$

在 $\sin\theta\ne0$ 时，取三个单位矢量

$$
\boldsymbol e_\perp=\frac{\boldsymbol n\times\hat{\boldsymbol k}}{\sin\theta},
\qquad
\boldsymbol e_n=\frac{P_n\hat{\boldsymbol k}}{\sin\theta},
\qquad
\boldsymbol e_v=\frac{P_k\boldsymbol n}{\sin\theta},
$$

其中 $P_k=\mathbf 1-\hat{\boldsymbol k}\hat{\boldsymbol k}^{\mathsf T}$。对面外偏振，$\delta\boldsymbol n$ 和 $\boldsymbol v$ 都沿 $\boldsymbol e_\perp$。对面内偏振，两者分别沿 $\boldsymbol e_n$、$\boldsymbol e_v$，且 $\boldsymbol e_n\cdot\boldsymbol e_v=-\cos\theta$。因此两支模态的分子场标量振幅分别满足

$$
h_\perp=-k^2K_\perp\,\delta n_\perp,\qquad
h_\parallel=-k^2K_\parallel\,\delta n_\parallel,
$$

$$
K_\perp=K_2\sin^2\theta+K_3\cos^2\theta,\qquad
K_\parallel=K_1\sin^2\theta+K_3\cos^2\theta.
$$

### 消去流速

用 $\lambda$ 表示指向矢与流动的耦合参数，$\gamma$ 表示转动黏度。慢模态忽略速度惯性，投影后的动量平衡和线性指向矢方程为

$$
\begin{aligned}
0={}&-k^2\bigl[a_1\boldsymbol v+a_2(P_k\boldsymbol n)(\boldsymbol n\cdot\boldsymbol v)\bigr]\\
&+\frac{\mathrm i(1-\lambda)}2 P_k\boldsymbol n\,(\boldsymbol k\cdot\boldsymbol h)
-\frac{\mathrm i(1+\lambda)}2 P_k\boldsymbol h\,(\boldsymbol k\cdot\boldsymbol n),\\
-\mathrm i\omega\delta\boldsymbol n
={}&\frac{\mathrm i}{2}P_n\left[
(1+\lambda)(\boldsymbol k\cdot\boldsymbol n)\boldsymbol v
+(\lambda-1)\boldsymbol k(\boldsymbol n\cdot\boldsymbol v)\right]
+\frac{\boldsymbol h}{\gamma}.
\end{aligned}
$$

这里 $a_1,a_2$ 是第 2 题中的黏性系数。将两式投影到 $\boldsymbol e_\perp$，并记 $g_\perp=(1+\lambda)\cos\theta/2$，得

$$
a_1 k^2v_\perp=-\mathrm ikg_\perp h_\perp,\qquad
-\mathrm i\omega\delta n_\perp=\mathrm ikg_\perp v_\perp+\frac{h_\perp}{\gamma}.
$$

将 $v_\perp$ 代入第二式，流动项变为 $g_\perp^2h_\perp/a_1$。由 $h_\perp=-k^2K_\perp\delta n_\perp$ 得

$$
\boxed{\mathrm i\omega_\perp=k^2K_\perp
\left[\frac1\gamma+
\frac{(1+\lambda)^2\cos^2\theta}{4a_1}\right].}
$$

对面内模态，动量方程投影到 $\boldsymbol e_v$，指向矢方程投影到 $\boldsymbol e_n$。利用 $\boldsymbol k\cdot\boldsymbol e_n=k\sin\theta$、$\boldsymbol n\cdot\boldsymbol e_v=\sin\theta$ 以及 $\boldsymbol e_n\cdot\boldsymbol e_v=-\cos\theta$，耦合因子为

$$
g_\parallel=\frac{(1-\lambda)\sin^2\theta+(1+\lambda)\cos^2\theta}{2}
=\frac{1+\lambda\cos2\theta}{2}.
$$

记 $A_\parallel=a_1+a_2\sin^2\theta$，投影后的两式为

$$
A_\parallel k^2v_\parallel=\mathrm ikg_\parallel h_\parallel,\qquad
-\mathrm i\omega\delta n_\parallel
=-\mathrm ikg_\parallel v_\parallel+\frac{h_\parallel}{\gamma}.
$$

消去 $v_\parallel$ 后，流动项为 $g_\parallel^2h_\parallel/A_\parallel$，所以

$$
\boxed{\mathrm i\omega_\parallel=k^2K_\parallel
\left[\frac1\gamma+
\frac{(1+\lambda\cos2\theta)^2}{4(a_1+a_2\sin^2\theta)}\right].}
$$

### 符号和适用条件

两支的右端都是正弛豫率，因此面外色散式的左端也必须是 $\mathrm i\omega_\perp$。给定解答在这里漏写了 $\mathrm i$。当 $\boldsymbol k\parallel\boldsymbol n$ 时，取 $\theta\to0$ 的极限，两支均有 $K=K_3$、有效黏度 $a_1=\eta_3/2$，且结果相同。慢模态近似要求速度惯性相对于黏性力足够小，即每种偏振均满足 $\rho|\omega|\ll k^2 A$，其中 $A$ 分别为 $a_1$ 和 $a_1+a_2\sin^2\theta$。

## 原始解答

> 本题按中文版收录，以下为中文原解的扫描识别文本。 公式和符号可对照上方原页链接核查。

解:对于平面波 $\left(\delta n\propto\exp\left(i k\cdot r-i\omega t\right)\right)$ ，线性化分子场为

$$
\begin{array}{r l} \boldsymbol {h} & = \boldsymbol {H} - \boldsymbol {n} (\boldsymbol {n} \cdot \boldsymbol {H}) = - K _ {1} \{\boldsymbol {k} - \boldsymbol {n} (\boldsymbol {n} \cdot \boldsymbol {k}) \} (\boldsymbol {k} \cdot \delta \boldsymbol {n}) - \\ & - K _ {2} \boldsymbol {\nu} (\boldsymbol {\nu} \cdot \delta \boldsymbol {n}) - K _ {3} (\boldsymbol {k} \cdot \boldsymbol {n}) ^ {2} \delta \boldsymbol {n}, \end{array}
$$

其中

$$
\boldsymbol {\nu} = \boldsymbol {n} \times \boldsymbol {k} \quad \left(\boldsymbol {\nu} ^ {2} = k ^ {2} \sin^ {2} \theta\right).
$$

于是，方程(42.12)(其中 $\sigma_{ik}^{\prime}$ 采用公式(41.7))有以下形式：

$$
\begin{array}{r l} & - \mathrm{i} k \delta p - a _ {1} k ^ {2} \boldsymbol {v} - a _ {2} k ^ {2} \boldsymbol {n} (\boldsymbol {n} \cdot \boldsymbol {v}) - a _ {3} k \boldsymbol {k} (\boldsymbol {n} \cdot \boldsymbol {v}) + \\ & + \mathrm{i} \frac {1 - \lambda}{2} \boldsymbol {n} (\boldsymbol {k} \cdot \boldsymbol {h}) - \mathrm{i} \frac {1 + \lambda}{2} \boldsymbol {h} (\boldsymbol {n} \cdot \boldsymbol {k}) = 0 \end{array}\tag{1}
$$

(方程中的函数 $a_{1}(\theta)$ 和 $a_{2}(\theta)$ 由习题 2 确定). 将此方程点乘 v, 我们求得偏振垂直于 k, n 平面的 v 与 $\delta n$ 振动之间的联系：

$$
a _ {1} (\boldsymbol {v} \cdot \boldsymbol {\nu}) = - \mathrm{i} \frac {1 + \lambda}{2 k ^ {2}} (\boldsymbol {n} \cdot \boldsymbol {k}) (\boldsymbol {h} \cdot \boldsymbol {\nu}) = \mathrm{i} \frac {1 + \lambda}{2} (\boldsymbol {k} \cdot \boldsymbol {n}) K _ {\perp} (\boldsymbol {\nu} \cdot \delta \boldsymbol {n}),\tag{2}
$$

其中

$$
K _ {\perp} = K _ {2} \sin^ {2} \theta + K _ {3} \cos^ {2} \theta .
$$

我们进而写出方程(42.6)点乘 $\nu$ 之后的形式：

$$
- \mathrm{i} \omega (\boldsymbol {\nu} \cdot \delta \boldsymbol {n}) = \frac {\mathrm{i}}{2} (1 + \lambda) (\boldsymbol {n} \cdot \boldsymbol {k}) (\boldsymbol {\nu} \cdot \boldsymbol {v}) - \frac {k ^ {2} K _ {\perp}}{\gamma} (\boldsymbol {\nu} \cdot \delta \boldsymbol {n}).
$$

借助方程(2)从上式中消去 $(\boldsymbol{v}\cdot\boldsymbol{v})$ ，我们得到偏振垂直于k,n平面的振动的色散关系：

$$
\omega_ {\perp} = k ^ {2} K _ {\perp} \left\{\frac {1}{\gamma} + \frac {(1 + \lambda) ^ {2} \cos^ {2} \theta}{4 a _ {1}} \right\}.
$$

为了求得偏振在 k, n 平面内的振动的色散关系, 我们先在 k, n 平面内求出方程(1)垂直于矢量 k 方向的分量, 再点乘以 n, 由此给出:

$$
(\boldsymbol {n} \cdot \boldsymbol {v}) (a _ {1} + a _ {2} \sin^ {2} \theta) = - \frac {\mathrm{i}}{2} (1 + \lambda \cos 2 \theta) K _ {\parallel} (\boldsymbol {k} \cdot \delta \boldsymbol {n}),
$$

其中

$$
K _ {/ /} = K _ {1} \sin^ {2} \theta + K _ {3} \cos^ {2} \theta .
$$

对方程(42.6)作同样运算,我们得到

$$
\mathrm{i} \omega (\boldsymbol {k} \cdot \delta \boldsymbol {n}) = \frac {\mathrm{i}}{2} k ^ {2} (1 + \lambda \cos 2 \theta) (\boldsymbol {n} \cdot \boldsymbol {v}) + \frac {k ^ {2}}{\gamma} K _ {\parallel} (\boldsymbol {k} \cdot \delta \boldsymbol {n}).
$$

从所得的两个方程中消去 $(\pmb{n} \cdot \pmb{v})$ ，我们求得色散关系

$$
\mathrm{i} \omega_ {\parallel} = k ^ {2} K _ {\parallel} \left\{\frac {1}{\gamma} + \frac {(1 + \lambda \cos 2 \theta) ^ {2}}{4 (a _ {1} + a _ {2} \sin^ {2} \theta)} \right\}.
$$

这里求得的两个色散关系与定性估计式(42.11)也是一致的①.

① 在 $k$ 为实数情况下，实数 $\mathrm{i}\omega$ 应当为正，亦即振动应当随时间衰减（而非任意增长）.在习题2和习题3中求得的所有色散关系均具有这一性质.

---

## 题面

> [中文第 7 卷 · §42 · 第 2 题 · 原书 PDF 第 205 页 · TeX](../../../../ConvertedLatex%28CN%29/07Theory%20of%20Elasticity/chapters/ch06-ex-s42-problems.tex)

求向列相液晶中快剪切振动的色散关系。为简化公式，平衡指向矢 $\boldsymbol n_0$ 略去下标，记为 $\boldsymbol n$。

## 解答

### 解题思路

快剪切模态主要由速度的黏性扩散决定，速度振幅垂直于波矢。把动量方程投影到垂直于波矢的平面，可以消去压强，并分离出相对于 $\boldsymbol k,\boldsymbol n$ 所在平面的两种偏振。

### 线性动量方程与横向投影

设平面波的因子为 $\exp(\mathrm i\boldsymbol k\cdot\boldsymbol r-\mathrm i\omega t)$，令 $k=|\boldsymbol k|$，$\theta$ 为 $\boldsymbol k$ 与 $\boldsymbol n$ 的夹角，$\rho$ 为密度。快模态近似保留惯性与黏性应力，忽略分子场对动量方程的反馈。不可压缩条件给出 $\boldsymbol k\cdot\boldsymbol v=0$，线性动量方程为

$$
-\mathrm i\rho\omega v_i=-\mathrm ik_i\delta p+\mathrm ik_j\sigma'_{ij}.
$$

令 $D_{ij}=\mathrm i(k_i v_j+k_jv_i)/2$，$Q=\boldsymbol n\cdot D\boldsymbol n$。将各向同性应力项并入压强后，不可压缩黏性应力可写为

$$
\sigma'_{ij}=2\eta_1D_{ij}
+B\bigl[n_i(D\boldsymbol n)_j+(D\boldsymbol n)_i n_j\bigr]
+C Q n_i n_j,
$$

其中 $B=\eta_3-2\eta_1$，$C=\bar\eta_2+\eta_1-2\eta_3$，$\bar\eta_2=\eta_2+\eta_5-2\eta_4$ 是不可压缩时的黏性系数组合。由横向条件，

$$
D\boldsymbol n=\frac{\mathrm i}{2}
\bigl[\boldsymbol k(\boldsymbol n\cdot\boldsymbol v)
+\boldsymbol v(\boldsymbol k\cdot\boldsymbol n)\bigr],
\qquad
Q=\mathrm i(\boldsymbol k\cdot\boldsymbol n)(\boldsymbol n\cdot\boldsymbol v).
$$

代入动量方程得

$$
\mathrm i\rho\omega\boldsymbol v
=\mathrm i\boldsymbol k\,\delta p
+a_1k^2\boldsymbol v
+a_2k^2\boldsymbol n(\boldsymbol n\cdot\boldsymbol v)
+a_3k\boldsymbol k(\boldsymbol n\cdot\boldsymbol v),
$$

$$
a_1=\eta_1+\tfrac12 B\cos^2\theta,\qquad
a_2=\tfrac12 B+C\cos^2\theta,\qquad
a_3=\tfrac12 B\cos\theta.
$$

与 $\boldsymbol k$ 点乘可得 $\delta p=\mathrm ik(a_3+a_2\cos\theta)(\boldsymbol n\cdot\boldsymbol v)$。等价地，直接用横向投影 $P_k=\mathbf 1-\hat{\boldsymbol k}\hat{\boldsymbol k}^{\mathsf T}$ 消去压强和 $a_3$ 项，得到

$$
\mathrm i\rho\omega\boldsymbol v
=k^2\left[a_1\boldsymbol v+a_2(P_k\boldsymbol n)(\boldsymbol n\cdot\boldsymbol v)\right].
$$

### 两种偏振的衰减率

对于垂直于 $\boldsymbol k,\boldsymbol n$ 平面的偏振，$\boldsymbol n\cdot\boldsymbol v=0$，所以

$$
\boxed{\mathrm i\omega_\perp=
\frac{k^2}{\rho}\left(\eta_1\sin^2\theta+\frac{\eta_3}{2}\cos^2\theta\right).}
$$

对于位于该平面内的横向偏振，$\boldsymbol v$ 平行于 $P_k\boldsymbol n$。由于 $|P_k\boldsymbol n|^2=\sin^2\theta$，相应的有效黏度是 $a_1+a_2\sin^2\theta$。整理为

$$
\begin{aligned}
a_1+a_2\sin^2\theta
&=\frac{\eta_3}{2}
+(\bar\eta_2+\eta_1-2\eta_3)\sin^2\theta\cos^2\theta\\
&=\frac{\eta_1+\bar\eta_2}{4}\sin^2 2\theta+
\frac{\eta_3}{2}\cos^2 2\theta.
\end{aligned}
$$

因此

$$
\boxed{\mathrm i\omega_\parallel=
\frac{k^2}{\rho}\left(
\frac{\eta_1+\bar\eta_2}{4}\sin^2 2\theta+
\frac{\eta_3}{2}\cos^2 2\theta\right).}
$$

当 $\boldsymbol k$ 平行于 $\boldsymbol n$ 时，包含二者的平面可任取，两种偏振退化为相同衰减率。对正黏性耗散，$\mathrm i\omega>0$，因此在所取时间约定下，两支均为随时间衰减的扩散模态。

## 原始解答

> 本题按中文版收录，以下为中文原解的扫描识别文本。 公式和符号可对照上方原页链接核查。

解:对于平面波 $\left(\boldsymbol{v}\propto\exp\left(\mathrm{i}\boldsymbol{k}\cdot\boldsymbol{r}-\mathrm{i}\omega t\right)\right)$ ，方程(42.9)的形式为

$$
-\mathrm{i}\rho\omega v_i=-\mathrm{i}k_i\delta p+\mathrm{i}k_k\sigma_{ik}^{\prime}.
$$

不可压缩向列相液晶的黏性应力张量由方程(41.7)给出. 考虑到 v 为横向振动, $v \cdot k = 0$ , 通过简单计算, 将方程化为以下形式: ①

$$
\mathrm{i} \rho \omega \boldsymbol {v} = \mathrm{i} k \delta p + a _ {1} k ^ {2} \boldsymbol {v} + a _ {2} k ^ {2} \boldsymbol {n} (\boldsymbol {n} \cdot \boldsymbol {v}) + a _ {3} k \boldsymbol {k} (\boldsymbol {n} \cdot \boldsymbol {v}),\tag{1}
$$

其中

$$
\begin{array}{l} a _ {1} = \eta_ {1} + \frac {1}{2} (\eta_ {3} - 2 \eta_ {1}) \cos^ {2} \theta , \\ a _ {2} = \frac {1}{2} (\eta_ {3} - 2 \eta_ {1}) + (\overline {{\eta}} _ {2} + \eta_ {1} - 2 \eta_ {3}) \cos^ {2} \theta , \\ a _ {3} = \frac {1}{2} (\eta_ {3} - 2 \eta_ {1}) \cos \theta , \end{array}
$$

式中的 $\theta$ 为 $k$ 与 $n$ 之间的夹角. 以矢量 $k$ 点乘方程(1)后, 我们得到用速度振动表示压强振动的公式:

$$
\delta p = \mathrm{i} k (\boldsymbol {n} \cdot \boldsymbol {v}) (a _ {3} + a _ {2} \cos \theta).\tag{2}
$$

我们所要求的色散关系由方程(1)的横向分量确定. 将此方程点乘矢量 $n \times k$ ，我们得到与矢量 k 和 n 组成的平面垂直的 v 振动所对应的色散关系：

$$
\mathrm{i} \omega_ {\perp} = \frac {k ^ {2}}{\rho} a _ {1} (\theta) = \frac {k ^ {2}}{\rho} \left(\eta_ {1} \sin^ {2} \theta + \frac {1}{2} \eta_ {3} \cos^ {2} \theta\right).
$$

偏振处于上述平面的振动的色散关系,可由方程(1)点乘n并借助方程(2)消去 $\delta p$ 得到:

$$
\mathrm{i} \omega_ {\parallel} = \frac {k ^ {2}}{\rho} \left\{a _ {1} (\theta) + a _ {2} (\theta) \sin^ {2} \theta \right\} = \frac {k ^ {2}}{\rho} \left\{\frac {1}{4} \left(\eta_ {1} + \bar {\eta} _ {2}\right) \sin^ {2} 2 \theta + \frac {1}{2} \eta_ {3} \cos^ {2} 2 \theta \right\}.
$$

这两个色散关系显然与定性估计式(42.8)相符.

---

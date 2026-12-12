## 题面

> [中文第 1 卷 · §16 · 第 3 题 · 原书 PDF 第 58 页 · TeX](../../../../ConvertedLatex%28CN%29/01Mechanics/chapters/ch04-ex-s16-problems.tex) / [英文第 1 卷 · §16 · 第 3 题 · 原书 PDF 第 71 页 · TeX](../../../../ConvertedLatex%28EN%29/01Mechanics/chapters/ch04-ex-s16-problems.tex)

一个质点分裂成两个产物。设质心在实验室参考系中的速率为 $V$，两个产物在质心参考系中反向飞出，速率分别为 $v_{10}$ 和 $v_{20}$。试求实验室系中两个飞出方向之间的夹角 $\theta$ 的取值范围。

## 解答

### 解题思路

用两个实验室系速度的点积与叉积同时表示夹角。点积确定夹角在直角的哪一侧，叉积则让极值条件化为关于质心系极角余弦的一次方程。

### 写出夹角并求其极值

记 $a=v_{10}$、$b=v_{20}$，先取 $0<a<b$。令 $u=\cos\theta_0$，其中 $\theta_0$ 是第一个产物在质心系中相对质心速度的极角。取 $\hat{\mathbf z}$ 沿质心速度，$\hat{\mathbf n}$ 沿第一个产物在质心系中的速度，则

$$
\mathbf v_1=V\hat{\mathbf z}+a\hat{\mathbf n},\qquad
\mathbf v_2=V\hat{\mathbf z}-b\hat{\mathbf n}.
$$

定义 $A=V^2-ab$、$B=V(a-b)$、$K=V(a+b)$，于是

$$
X=\mathbf v_1\cdot\mathbf v_2=A+Bu,\qquad
Y=|\mathbf v_1\times\mathbf v_2|=K\sqrt{1-u^2}.
$$

对 $V>0$ 且 $-1<u<1$，由 $\cos\theta=X/\sqrt{X^2+Y^2}$、$\sin\theta=Y/\sqrt{X^2+Y^2}$ 得

$$
\frac{\mathrm d\theta}{\mathrm du}
=\frac{XY'-YX'}{X^2+Y^2}
=-\frac{K(Au+B)}{\sqrt{1-u^2}\,(X^2+Y^2)}.
$$

内部极值只可能出现在 $u_*=-B/A$，它落在 $(-1,1)$ 内的条件为

$$
A^2-B^2=(V^2-a^2)(V^2-b^2)>0.
$$

将 $u_*$ 代回正弦式，利用 $K^2+A^2-B^2=(V^2+ab)^2$，得到极值角的正弦。定义锐角 $\theta_m$ 为

$$
\theta_m=\arcsin\frac{V(a+b)}{V^2+ab}.
$$

### 根据点积确定取值范围

- **$0<V<a$。** 点积恒负。两个共线方向都给出 $\theta=\pi$，而内部极值为最小值 $\pi-\theta_m$，故 $\pi-\theta_m\le\theta\le\pi$。
- **$a<V<b$。** 夹角在内部没有极值，两个共线方向分别给出 $0$ 和 $\pi$。因此 $0\le\theta\le\pi$。
- **$V>b$。** 点积恒正。两个共线方向都给出 $\theta=0$，而内部极值为最大值 $\theta_m$，故 $0\le\theta\le\theta_m$。

这些范围包括方向有定义的共线情形，也包括倾斜飞出时实际达到的内部极值。若只考虑非共线飞出，应剔除 $0$ 和 $\pi$，内部极值仍可取到。

当 $V=a<b$ 时，$u=-1$ 处第一个产物静止，其余情形给出 $\pi/2<\theta\le\pi$。当 $V=b>a$ 时，$u=1$ 处第二个产物静止，其余情形给出 $0\le\theta<\pi/2$。当 $V=0$ 时，两方向总是反向，$\theta=\pi$。若 $a=b$，$0<V<a$ 和 $V>a$ 的公式仍适用。当 $V=a=b$ 时，有定义的夹角一律为 $\pi/2$，两个共线情形各有一个产物静止。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. The angle $\theta = \theta_{1} + \theta_{2}$ , where $\theta_{1}$ and $\theta_{2}$ are the angles defined by formula (16.5) (see Problem 1), and it is simplest to calculate the tangent of $\theta$ . A consideration of the extrema of the resulting expression gives the following ranges of $\theta$ , depending on the relative magnitudes of $V, v_{10}$ and $v_{20}$ (for definiteness, we assume $v_{20} > v_{10}$ ): $0 < \theta < \pi$ if $v_{10} < V < v_{20}$ , $\pi - \theta_0 < \theta < \pi$ if $V < v_{10}$ , $0 < \theta < \theta_0$ if $V > v_{20}$ . The value of $\theta_0$ is given by

$$
\sin \theta_ {0} = V (v _ {1 0} + v _ {2 0}) / (V ^ {2} + v _ {1 0} v _ {2 0}).
$$

[Source: Mechanics, §16, Problem 3, English PDF p. 71.]

---

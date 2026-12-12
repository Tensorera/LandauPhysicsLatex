## 题面

> [中文第 7 卷 · §21 · 第 1 题 · 原书 PDF 第 109 页 · TeX](../../../../ConvertedLatex%28CN%29/07Theory%20of%20Elasticity/chapters/ch02-ex-s21-problems.tex) / [英文第 7 卷 · §21 · 第 1 题 · 原书 PDF 第 108 页 · TeX](../../../../ConvertedLatex%28EN%29/07Theory%20of%20Elasticity/chapters/ch02-ex-s21-problems.tex)

一根长为 $l$ 的直杆，两端铰支，受沿杆轴的压缩力。求使直杆失稳的临界压缩力。最低屈曲模态见图 19(a)。

## 解答

### 解题思路

直杆开始屈曲时，横向位移可以任意小，因此可用线性弯曲方程寻找满足铰支条件的非零挠曲线。分别在两个主弯曲平面求出允许的压力，取最小者。

### 铰支条件与最低屈曲模态

以 $z$ 为直杆的轴向坐标，$P>0$ 为压缩力大小，$X(z)$ 为某一主弯曲平面内的横向位移，$EI$ 为该平面的弯曲刚度。小挠度下，压力在杆发生横向位移后产生附加弯矩，线性平衡方程为

$$
EI X^{(4)}+P X''=0.
$$

令 $k=\sqrt{P/(EI)}$，则

$$
X=A+Bz+C\sin(kz)+D\cos(kz).
$$

两端铰支意味着端点位移和弯矩均为零，即 $X=X''=0$。在 $z=0$ 由 $X''=0$ 得 $D=0$，再由 $X=0$ 得 $A=0$。在 $z=l$ 由 $X''=0$ 得 $C\sin(kl)=0$，再由 $X(l)=0$ 得 $B=0$。所以非零解要求

$$
kl=n\pi,\qquad n=1,2,\ldots,\qquad
P_n=\frac{n^2\pi^2EI}{l^2}.
$$

每个主弯曲平面内，最先出现的都是 $n=1$ 模态。取 $I_{\min}=\min(I_1,I_2)$，其中 $I_1,I_2$ 是截面的两个主面积惯性矩，得

$$
\boxed{T_{\mathrm c}=\frac{\pi^2E I_{\min}}{l^2}.}
$$

若 $I_2<I_1$，式中取 $I_{\min}=I_2$。图 19(a) 对应挠曲线 $X\propto\sin(\pi z/l)$，即全长上的一个半波。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. Since we are seeking the smallest value of $|T|$ for which equations (21.1) have a non-zero solution, it is sufficient to consider only the equation which contains the smaller of $I_1$ and $I_2$ . Let $I_2 < I_1$ . Then we seek a solution of the equation $EI_2X^{(iv)} + |T|X'' = 0$ in the form $X = A + Bz + C\sin kz + D\cos kz$ , where $k = \sqrt{(|T| / EI_2)}$ . The non-zero solution which satisfies the conditions $X = X'' = 0$ for $z = 0$ and $z = l$ is $X = C\sin kz$ , with $\sin kl = 0$ . Hence we find the required critical force to be $T_{\mathrm{cr}} = \pi^2 EI_2 / l^2$ . On ceasing to be stable, the rod takes the form shown in Fig. 19a.

![Fig. 19](../../../../ConvertedLatex%28EN%29/07Theory%20of%20Elasticity/images/p0108-1828.jpg)

---

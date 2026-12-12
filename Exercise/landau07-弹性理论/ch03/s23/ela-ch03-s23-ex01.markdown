## 题面

> [中文第 7 卷 · §23 · 第 1 题 · 原书 PDF 第 121 页 · TeX](../../../../ConvertedLatex%28CN%29/07Theory%20of%20Elasticity/chapters/ch03-ex-s23-problems.tex)

确定立方晶体中弹性波的色散关系。

1. 波矢位于立方体的 $(001)$ 晶面内，即波沿垂直于 $[001]$ 方向的立方体表面传播。
2. 波沿立方体的体对角线 $[111]$ 方向传播。

这里用 $(001)$ 表示晶面，用 $[111]$ 表示晶向。第二问所说的体对角线是 $(111)$ 晶面的法向。

## 解答

### 解题思路

把平面波代入弹性运动方程，频率平方由一个对称矩阵的本征值给出。波矢在 $(001)$ 面内时，垂直该面的偏振可以单独求解；波矢沿 $[111]$ 时，三个坐标分量可以互换，先试沿波矢的偏振，再求与它垂直的两个偏振。

### 平面波的本征方程

取 $x,y,z$ 轴沿立方体的棱，记质量密度为 $\rho$，三个独立弹性模量为 $\lambda_{xxxx}=\lambda_1$、$\lambda_{xxyy}=\lambda_2$、$\lambda_{xyxy}=\lambda_3$。其余非零分量由立方对称性和弹性张量的指标对称性得到。

设位移为 $\boldsymbol u=\boldsymbol U e^{\mathrm i(\boldsymbol k\cdot\boldsymbol r-\omega t)}$，其中 $\boldsymbol U$ 是偏振振幅。由线弹性运动方程得到 $\rho\omega^2 U_i=\lambda_{ij\ell m}k_j k_\ell U_m$。写成矩阵形式为

$$
\rho\omega^2\boldsymbol U=
\begin{pmatrix}
\lambda_1 k_x^2+\lambda_3(k_y^2+k_z^2)&
(\lambda_2+\lambda_3)k_xk_y&
(\lambda_2+\lambda_3)k_xk_z\\
(\lambda_2+\lambda_3)k_xk_y&
\lambda_1 k_y^2+\lambda_3(k_x^2+k_z^2)&
(\lambda_2+\lambda_3)k_yk_z\\
(\lambda_2+\lambda_3)k_xk_z&
(\lambda_2+\lambda_3)k_yk_z&
\lambda_1 k_z^2+\lambda_3(k_x^2+k_y^2)
\end{pmatrix}
\boldsymbol U .
$$

### （1）波矢位于 $(001)$ 晶面内

令 $k=|\boldsymbol k|$，$\theta$ 为波矢与 $x$ 轴的夹角，则 $\boldsymbol k=k(\cos\theta,\sin\theta,0)$。矩阵中耦合 $z$ 和 $x,y$ 偏振的元素全部为零，所以沿 $z$ 偏振的横波满足

$$
\rho\omega_3^2=\lambda_3 k^2 .
$$

将剩下的二维矩阵除以 $k^2$，记它的两个对角元和非对角元为

$$
\begin{aligned}
A&=\lambda_1\cos^2\theta+\lambda_3\sin^2\theta,\\
D&=\lambda_1\sin^2\theta+\lambda_3\cos^2\theta,\\
B&=(\lambda_2+\lambda_3)\sin\theta\cos\theta .
\end{aligned}
$$

令 $q=\rho\omega^2/k^2$，则 $(A-q)(D-q)-B^2=0$，故 $q$ 的两根为 $\bigl(A+D\pm\sqrt{(A-D)^2+4B^2}\bigr)/2$。利用 $A+D=\lambda_1+\lambda_3$ 和

$$
(A-D)^2+4B^2
=(\lambda_1-\lambda_3)^2
-4(\lambda_1+\lambda_2)(\lambda_1-\lambda_2-2\lambda_3)
\sin^2\theta\cos^2\theta ,
$$

得到两个面内偏振分支

$$
\rho\omega_\pm^2
=\frac{k^2}{2}\left[
\lambda_1+\lambda_3
\pm\sqrt{
(\lambda_1-\lambda_3)^2
-4(\lambda_1+\lambda_2)(\lambda_1-\lambda_2-2\lambda_3)
\sin^2\theta\cos^2\theta}
\right].
$$

沿 $x$ 轴传播时，面内矩阵已经对角化。沿面内对角线 $[110]$ 传播时，两对角元相等，面内本征向量分别沿 $(1,1,0)$ 和 $(1,-1,0)$。相应的频率为

| 传播方向 | 纵波的 $\rho\omega_{\mathrm L}^2/k^2$ | 面内横波的 $\rho\omega_{\mathrm T}^2/k^2$ |
|---|---:|---:|
| $\theta=0$ | $\lambda_1$ | $\lambda_3$ |
| $\theta=\pi/4$ | $(\lambda_1+\lambda_2+2\lambda_3)/2$ | $(\lambda_1-\lambda_2)/2$ |

表中按偏振标记各波。若按频率大小标记，$\theta=0$ 时纵波对应正号的条件是 $\lambda_1>\lambda_3$，$\theta=\pi/4$ 时则是 $\lambda_2+\lambda_3>0$。等号对应面内两根重合。对在该面附近可微且在 $k_z\mapsto-k_z$ 下保持自身的分支，镜面对称性给出 $\partial\omega/\partial k_z=0$，因此群速度也在 $xy$ 平面内。

### （2）波矢沿 $[111]$ 方向

此时 $k_x=k_y=k_z=k/\sqrt3$，矩阵的对角元都是 $k^2(\lambda_1+2\lambda_3)/3$，非对角元都是 $k^2(\lambda_2+\lambda_3)/3$。对纵向偏振 $\boldsymbol U\parallel(1,1,1)$，每行的作用都给出对角元加两倍非对角元，因此

$$
\rho\omega_{\mathrm L}^2
=\frac{k^2}{3}(\lambda_1+2\lambda_2+4\lambda_3).
$$

两个独立的横向偏振都满足 $U_x+U_y+U_z=0$。对任一分量，其余两个分量之和等于该分量的负值，所以对应的本征值是对角元减非对角元，得到二重根

$$
\rho\omega_{\mathrm T}^2
=\frac{k^2}{3}(\lambda_1-\lambda_2+\lambda_3).
$$

在各向同性极限 $\lambda_1=\lambda_2+2\lambda_3$ 下，两问都给出同一个纵波速度 $\sqrt{\lambda_1/\rho}$ 和共同的横波速度 $\sqrt{\lambda_3/\rho}$。

## 原始解答

> 本题按中文版收录，以下为中文原解的扫描识别文本。 公式和符号可对照上方原页链接核查。

解：立方晶体的非零弹性模量有 $\lambda_{xxxx} \equiv \lambda_1, \lambda_{xxyy} \equiv \lambda_2, \lambda_{xyxy} \equiv \lambda_3$ （以及与它们相等的由 $x, y, z$ 中其它指标对置换指标 $x, y$ 得到的分量，参见 §10）。坐标轴 $x, y, z$ 沿着立方体的棱。

① 在各向同性物体中，这些分支是 $\omega = c_{i} k$ （纵向偏振波）以及同两个独立横向偏振波对应的两个重根 $\omega = c_{i} k$ .

$$
\lambda_ {i k l m} k _ {k} k _ {l} = \lambda_ {k i m l} k _ {k} k _ {l} = \lambda_ {m l k i} k _ {k} k _ {l}.
$$

后一个表达式与前一表达式的区别只在于傀标符号 $k, l$ ，亦即张量 $\lambda_{iklm} k_k k_l$ 实际上是关于指标 $i, m$ 对称的。

（1）选取[001]面作为 $xy$ 平面，并设 $\theta$ 为该平面的波矢量 $\pmb{k}$ 和 $x$ 轴的夹角.构建并求解色散方程(23.3)，即得到色散关系的三个分支：

$$
\begin{array}{r l} \rho \omega_ {1, 2} ^ {2} & = \frac {1}{2} k ^ {2} \left\{\lambda_ {1} + \lambda_ {3} \pm \left[ \left(\lambda_ {1} - \lambda_ {3}\right) ^ {2} - \right. \right. \\ & \quad \left. - 4 \left(\lambda_ {1} + \lambda_ {2}\right) \left(\lambda_ {1} - \lambda_ {2} - 2 \lambda_ {3}\right) \sin^ {2} \theta \cos^ {2} \theta \right] ^ {1 / 2} \}, \\ \rho \omega_ {3} ^ {2} & = \lambda_ {3} k ^ {2}. \end{array}
$$

第三个分支的波是沿 $z$ 轴偏振的横波. 前两个分支的波是在 $xy$ 平面内偏振的波. 从对称性考虑, 很明显, 所有这些波的传播速度 $\pmb{U} = \partial \omega / \partial \pmb{k}$ 也在 $xy$ 平面内, 因此所得表达式足以将它算出.

当 $\theta = 0$ ( $k$ 沿 $x$ 轴)时，有

$$
\rho \omega_ {1} ^ {2} = \lambda_ {1} k ^ {2}, \quad \rho \omega_ {2} ^ {2} = \lambda_ {3} k ^ {2},
$$

并且1波是纵波(沿着x轴偏振)，而2波是横波(沿着y轴偏振).

当 $\theta = \pi /4$ （ $k$ 沿立方体界面的对角线）时，有

$$
\rho \omega_ {1} ^ {2} = \frac {1}{2} \left(\lambda_ {1} + \lambda_ {2} + 2 \lambda_ {3}\right) k ^ {2}, \quad \rho \omega_ {2} ^ {2} = \frac {1}{2} \left(\lambda_ {1} - \lambda_ {2}\right) k ^ {2}.
$$

其中 1 波是纵波,而 2 波是横波并在 xy 平面内偏振.

(2) 在这种情形下, 波矢量的分量 $k_{x}=k_{y}=k_{z}=k/\sqrt{3}$ . 色散方程的解是

$$
\rho \omega_ {1} ^ {2} = \frac {1}{3} k ^ {2} \left(\lambda_ {1} + 2 \lambda_ {2} + 4 \lambda_ {3}\right),
$$

$$
\rho \omega_ {2, 3} ^ {2} = \frac {1}{3} k ^ {2} \left(\lambda_ {1} - \lambda_ {2} + \lambda_ {3}\right).
$$

其中 1 波是纵波,2 波和 3 波是横波.

---
